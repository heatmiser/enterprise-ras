# Bare-Metal ERA Deployment Runbook

End-to-end operator guide for deploying an ERA architecture to physical hardware
and installing OpenShift Container Platform with the Agent-Based Installer (ABI),
using this net-configurator fork. Covers the full lifecycle: workbook, credentials,
configuration generation, optional DSX Air digital-twin validation, switch fabric,
bare-metal inspection, optional disk
cleaning, installation media, ISO serving, node boot, cluster access, and
retirement.

This is the sequenced entry point. Each phase links to the detailed reference
document; read those before deviating from the defaults. The optional NVIDIA
DSX Air pre-deployment validation path is sequenced in
[Phase 3A](#phase-3a--optional-recommended-dsx-air-digital-twin-validation).
For standalone simulation workflows, start from the [README](../README.md).

For component responsibilities, networking through initial installation, and the
Ironic/IPA/ABI lifecycle and evidence boundaries, read
[Ironic and Metal³ architecture](IRONIC_METAL3_ARCHITECTURE_AND_LIFECYCLE.md).

---

## How to read this runbook

### Conventions

- `<arch>` / `<site>` — ERA architecture (e.g. `2-8-5-200`, see
  `make list-archs`) and the site name from the workbook Settings tab. The
  active `architecture + site` pair is saved in `.era-context` by `make
  import` and reused by every later command.
- **`ARCH=`/`SITE=` are omitted from example commands.** They resolve from
  the saved context (priority: command line > `.era-context` > environment >
  `SITE` falls back to `default`). Pass them explicitly only for a one-off
  override of the selected context, or switch deployments with
  `make use ARCH=<arch> SITE=<site>`. Verify the active context with
  `make show-context` before any phase that touches hardware.
- Run IDs — UTC timestamps in `YYYYMMDDTHHMMSSZ` format. Every inspection,
  wipe, media build, and installation attempt gets a fresh, unique ID. Never
  reuse a run ID, and never delete or regenerate an existing evidence
  directory — preparations refuse existing paths by design; choose a new ID.
- All commands run from the `net-configurator/` checkout root with the project
  `.venv` activated, unless noted.

### The authorization model

Every operation that can touch hardware follows the same three-step contract:

1. **Prepare** — validates inputs, seals a plan, writes a review artifact
   (typically `review.txt`). Preparation never boots nodes, writes disks,
   contacts BMCs, or starts installer services.
2. **Review** — the operator reads the review artifact: exact run ID, node
   list, scope, provenance, timeouts, policy. Reviewing is not authorization.
3. **Authorize** — the operator either types the confirmation word
   (`wipe`, `boot`, `resume`, `continue`) at an interactive terminal prompt, or
   supplies the exact matching environment token for unattended automation
   (e.g. `FLEET_AUTHORIZE_RUN`, `FLEET_AUTHORIZE_BOOT_RUN`). The token must
   match the sealed run/attempt ID exactly; authorization for a different run
   is rejected.

Interactive authorization requires a real terminal and revalidates the sealed
preparation after confirmation. Failures stop cleanly, retain evidence and
runtime locks for reviewed recovery, and never auto-retry. See
[Appendix B](#appendix-b--failure-and-stop-behavior).

### OEM status (read before planning hardware)

The workbook Settings `ocp_oem` value selects the vendor boot/cleaning profile
for the whole fleet. **`dell` is the only implemented profile** (iDRAC
Redfish virtual media, `System.Embedded.1`, OpenManage 9.3.0). Unsupported or
unverified OEMs are rejected at preparation — there is no generic fallback.
HPE/iLO and other vendors require separately verified profile contracts.

> **Planned change:** OEM selection is moving from cluster-wide (single
> `ocp_oem` workbook value) to per-node selection. Operators should not build
> external automation that assumes a single homogeneous fleet OEM. Where OEM
> binds, this runbook marks it: [wipe preparation](#phase-6--optional-disk-cleaning)
> and [boot profile sealing](#phase-9--node-boot-monitoring-and-completion).

---

## Phase 0 — Controller prerequisites

Complete once per operator workstation / bastion.

1. **Linux controller.** Ansible does not support Windows; use a Linux host or
   WSL. Python 3.12+, Git, Make.

2. **Project environment.**

   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ansible --version    # must show ansible-core 2.20.4+
   ```

   Re-run `source .venv/bin/activate` at the start of each session.

3. **`rhvp.baremetal_ocp` collection.** Inspection, wipe, media build, serving,
   boot, and retirement drive this collection. It must be installed at
   `~/.ansible/collections/ansible_collections/rhvp/baremetal_ocp`, or set
   `RHV_BAREMETAL_OCP_COLLECTIONS_PATH` / `RHV_BAREMETAL_OCP_ROOT` to point at
   an alternate location. The collection supplies `inspect_cluster.yml`, the
   Ironic runtime, and the ABI lifecycle roles.

4. **Podman.** ABI ISO serving runs a rootless Podman Ironic/HTTPD runtime on
   the bastion. Verify `podman --version` works as the operator user.

5. **Network position.** The bastion must reach:
   - All BMC/iDRAC management addresses (Redfish HTTPS),
   - Switch management IPs,
   - The OOB network serving DHCP/ZTP,
   - And every selected inspection callback address **through the same source
     IP and interface** — inspection preparation verifies this and rejects
     mixed-source callbacks.

6. **Media variant tools (only for `full-ram` builds).** Host
   `/usr/bin/lsinitrd` (from `dracut-tools` or equivalent). The pinned
   coreos-installer image is handled automatically.

7. **Single-user host only.** Do not run this toolchain on a shared bastion
   with other tenants until the sshpass refactor ships — several validation
   paths pass passwords via CLI arguments, visible in `ps auxww`. See the
   README "Known Limitations".

---

## Phase 1 — Workbook

Reference: [EXCEL_CONFIGURATION_GUIDE.md](EXCEL_CONFIGURATION_GUIDE.md)

1. **Copy a template** for your architecture — do not edit the committed
   defaults:

   ```bash
   cp input/<arch>/default/<arch>.xlsx /tmp/my-deployment.xlsx
   ```

2. **Fill in the sheets.** Minimum for bare metal:
   - **Settings** — `site_name` (this determines the import destination, not
     the directory you copy from), `architecture`, exact three-part
     `ocp_version` (e.g. `4.22.22` — the workbook is the sole release source),
     `ocp_oem: dell`, management subnets, LDAP toggle, Air options.
   - **Nodes** — hostnames, MAC addresses, management IPs. MACs must match
     physical hardware; inspection reconciles against them.
   - **Loopbacks** — per-switch underlay/EVPN addressing.
   - **VLANs & Profiles**, **Wire Map** — every physical cable connection.
     Wire Map rows drive both the generated configs and the inspection
     reconciliation. Rows with `Display in Air = No` are still real-hardware
     cabling documentation.

3. **Optional Kubernetes manifests.** Place additional installation manifests
   (e.g. a worker MachineConfig with `spec.kernelArguments: [iommu=pt]`) in
   `input/<arch>/<site>/openshift/` — flat directory, regular `.yaml`/`.yml`
   files, each document needs `apiVersion`, `kind`, `metadata.name`. Duplicates,
   symlinks, subdirectories, and malformed inputs are rejected at media build.
   Existing prepared attempts keep their sealed build; changed manifests
   require a fresh build.

4. **Validate and import:**

   ```bash
   make validate-excel EXCEL=/tmp/my-deployment.xlsx
   make import EXCEL=/tmp/my-deployment.xlsx
   ```

   Import validates, copies the workbook to
   `input/<arch>/<site>/<arch>.xlsx`, and saves `.era-context`. Subsequent
   commands reuse it. If your workbook already lives at the canonical path,
   skip import and run `make use ARCH=<arch> SITE=<site>`.

---

## Phase 2 — Credential onboarding

Reference: [SECRETS_AND_VAULT.md](SECRETS_AND_VAULT.md)

This runbook follows the credential interfaces in `b2e11ab`, independently of
the deferred centralized-credential implementation. Configure these separate
inputs before their consumers run:

| Input | Location and consumer |
|---|---|
| Shared vault | `.era-secrets/air-secrets.yml` under net-configurator; `ocp_pull_secret` is required by inspection preflight and ABI serving, even when Air validation is skipped |
| Air credentials, when using simulation | `make air-setup` configures the shared Air vault; review its API key, service URL and SSH key path using the linked secrets guide |
| Installer inputs | After `make init-ocp-settings`, review `pull_secret_path` and the public-key `ssh_key_path` in `input/<arch>/<site>/ocp-settings.yml`; generation prefers shared-vault `ocp_pull_secret` over the pull-secret file |
| Non-secret physical node and EE policy | `<collection-root>/inventories/<site>/cluster-vars.yaml`: reviewed `ocp_nodes`, BMC endpoints/driver/TLS policy and digest-pinned `ocp_ee_image`; preparation reads this file, not a generated replacement |
| BMC credentials | Vault-encrypted `<collection-root>/inventories/<site>/secrets.yaml`, with `bmc_credentials.<node-name>.username/password` for the selected physical nodes |
| Switch/server deployment credentials | Generated `output/<arch>/<site>/inventory/group_vars/all/secrets.yml`; review and protect separately from the collection BMC vault |

`<collection-root>` is the reviewed collection selected by
`RHV_BAREMETAL_OCP_ROOT` / `RHV_BAREMETAL_OCP_COLLECTIONS_PATH`; see
[inspection preparation](INSPECTION_PREFLIGHT.md) for its default location and
input contract. Review non-secret policy without displaying credential values.
For the encrypted shared vault, use `ansible-vault create` or `ansible-vault edit`
as appropriate to supply `ocp_pull_secret`; `make air-setup` does not collect that
field. Do not create Air credentials solely to satisfy a physical-only workflow.

The lifecycle wrappers use `.era-secrets/vault-pass` when present and otherwise
request the Ansible vault password. Inspection, cleaning and automatic ABI boot
load the selected collection site's BMC vault; preflight and serving load the
shared pull secret. Successful decryption does **not** prove credential validity
or BMC reachability. Keep these local inputs out of commits; centralized
credential onboarding is outside this documentation branch.

---

## Phase 3 — Generate configuration

```bash
make generate                # ERA inventory, NVUE switch configs, topology, node instructions
make init-ocp-settings       # bootstrap input/<arch>/<site>/ocp-settings.yml from inventory
make generate-ocp            # OCP inventory + ABI manifests + NMState (real-hw NIC mode)
```

- `make generate` also saves `server_os` to `.era-context`.
- `init-ocp-settings` creates `ocp-settings.yml` with explicit `node_roles`
  and disk policy; without it, OCP roles are auto-inferred from hostnames.
  Review and edit it after bootstrap — it is a site input, not generated
  output.
- `generate-ocp` consumes the canonical workbook plus `ocp-settings.yml`;
  workbook and OCP settings versions must agree.

**Optional site policy files** (create before the corresponding preparation;
each is sealed into the plan at prepare time — later edits need a fresh
preparation):

| File | Controls |
|---|---|
| `input/<arch>/<site>/abi-media.yml` | ABI media mode: `full` (default), `full-ram`, `minimal`, `manual` |
| `input/<arch>/<site>/ironic-httpd.yml` | HTTPD media-serving tuning + optional sysctl |
| `input/<arch>/<site>/ironic-redfish.yml` | Adaptive Redfish retry policy for wipe runs |

Verify context and outputs before proceeding:

```bash
make show-context
ls output/<arch>/<site>/inventory/ output/<arch>/<site>/configs/
```

---

## Phase 3A — Optional, recommended DSX Air digital-twin validation

References: [AIR_DEPLOYMENT_GUIDE.md](AIR_DEPLOYMENT_GUIDE.md),
[RHCOS_DEPLOYMENT_GUIDE.md](RHCOS_DEPLOYMENT_GUIDE.md),
[SECRETS_AND_VAULT.md](SECRETS_AND_VAULT.md)

Run this phase **before physical ZTP or bare-metal inspection**, especially for
a new topology or changes to addressing, VLANs, bonds, routing, or the Wire Map.
It is optional for this runbook; follow any stricter site validation requirements.
If skipped, proceed to Phase 4 without treating simulation as completed evidence.

The implemented Stage 1 path exercises the workbook-defined fabric using
Cumulus VX switches and server VMs. RHCOS guests additionally exercise NMState
bond/VLAN and applicable GPU-network interface configuration. It does not
qualify physical switch ASIC behavior, GPU/RDMA performance, BMC operations,
physical cabling, or the bare-metal installation procedure.

**Full OpenShift installation in Air is a separate planned Stage 2.**
[OCP_PREPRODUCTION_VALIDATION.md](OCP_PREPRODUCTION_VALIDATION.md) describes that
design; this checkout has no `validate-air-ocp` Make target. Stage 1 success
must not be recorded as an OpenShift installation test.

### 3A.1 — Review context and Air prerequisites

Use the canonical workbook imported in Phase 1. Review its Air topology/image
settings and Wire Map simulation visibility; retain physical MACs and physical-only
rows. Do not replace physical identities with generated VM MACs in the workbook.
Air generation and deployment update files under the selected site's output tree;
retain any existing output and validation evidence before running them. Use a
fresh, reviewed simulation rather than replacing an unrelated or still-needed one.

Complete the Air setup described in Phase 2 and review the credential precedence
in the secrets guide: this baseline supports environment overrides as well as
the shared Air vault. Register the selected public SSH key in the selected Air
account **before deployment**, and retain its private key on the controller.

make show-context

make air-auth-test

make air-budget

make air-list

Review the selected account, available resources and existing simulations. An
authentication check does not prove SSH-key registration. For RHCOS, install the
image preparation tools (`guestfish` and `zstd`) and review the image/release
selection before proceeding.

### 3A.2 — Deploy and validate the simulated fabric

For the RHCOS/NMState path, substitute a reviewed OCP major/minor and Air image
name compatible with the declared workbook release:

make validate-air-fabric SERVER_OS=rhcos OCP_VERSION=\<major.minor\> RHCOS_IMAGE_NAME=\<reviewed-air-image\>

This target generates the site configuration and simulation topology, generates
network-only OCP configuration with `NIC_MODE=kvm`, prepares the RHCOS image if
needed, creates the Air simulation, applies switch configuration through the
no-ZTP path, waits for RHCOS/NMState readiness, and runs the ping matrix.
It neither builds ABI installation media nor installs OpenShift. Explicitly select
`SERVER_OS=rhcos`; an Ubuntu simulation is a narrower fabric/netplan check and
does not establish RHCOS/NMState validation.

After the pipeline completes, validate generated-versus-running switch
configuration and operational fabric state:

make validate-all

Review configuration differences, BGP/EVPN health, expected reachability and
expected cross-VRF isolation. Investigate failures or missing results before
claiming success. Expected ping counts depend on the selected topology; the
80-path example in the RHCOS guide is not a universal acceptance threshold.

### 3A.3 — Retain evidence and return to physical deployment

Retain the workbook/source revision, architecture/site, simulation identity,
image selection, command results and validation reports in a private, uniquely
named evidence directory outside generated output. Copy the controller's
`/tmp/ping-matrix-report.txt` before another run overwrites it; retain applicable
reports under `output/<arch>/<site>/reports/` as well. Review logs for secrets
before sharing. If the phase fails, retain partial evidence and resolve or
explicitly disposition the failure before proceeding to hardware.

When the simulation is no longer needed, optionally run `make air-destroy`
**while its context and deployment pointers still identify the reviewed Air
simulation**. Confirm that identity first; do not delete another simulation or
remove evidence as cleanup.

Before physical ZTP, reselect and verify the intended physical architecture/site,
then regenerate its workbook-derived inventory and physical OCP NIC mappings:

make use ARCH=\<arch\> SITE=\<site\>

make show-context

make generate

make generate-ocp NIC_MODE=real-hw OCP_NETWORK_ONLY=0

Review physical management endpoints, CPU NIC identities/MACs and intended node
selection. Do not reuse Air jump-host addressing, VM MACs, or `NIC_MODE=kvm`
outputs for inspection or installation. Preserve existing sealed preparations;
changed generated inputs require fresh preparations under the later phases.
Continue to Phase 4 only after this review.

---

## Phase 4 — Switch fabric (physical ZTP)

References: [OOB_SERVER_SETUP.md](OOB_SERVER_SETUP.md),
[ZTP_MODES.md](ZTP_MODES.md), [MULTI_INTERFACE_ZTP.md](MULTI_INTERFACE_ZTP.md)

> **Prerequisite:** the OOB server (management host) must be running and
> reachable **before any switch is powered on**. ZTP depends on it for DHCP
> and config delivery. Do not power on switches until it is ready.

1. **Deploy the fabric:**

   ```bash
   make switch-ztp-deploy       # OOB setup + LDAP (if enabled) + generate + ZTP server setup
   ```

   Or stepwise: `make oob-setup`, then `make ztp-setup` (configures dnsmasq +
   nginx — do not use with a running `isc-dhcp-server`).

2. **Wait for ZTP.** 5–10 minutes per switch (boot → DHCP → download → apply
   → reboot). Allow 15–20 minutes for the full fabric. Do not re-run
   deployment commands mid-ZTP. Progress on a switch: `cat
   /var/log/autoprovision`; manual retrigger: `sudo ztp -r`.

3. **Validate.** `make validate-all` currently validates **through the Air
   jump host** — on a pure physical deployment it degrades to a near-no-op
   except the local topology phase. Verify a physical fabric from a controller
   with switch management reachability, or check `nv config diff`, BGP
   sessions, and EVPN state on the switches directly. See the README
   "On-prem / physical note" under Validation.

---

## Phase 5 — Bare-metal inspection

Reference: [INSPECTION_PREFLIGHT.md](INSPECTION_PREFLIGHT.md)

Inspection boots each selected node into an IPA ramdisk via Ironic virtual
media, collects hardware/network inventory, and reconciles it against the
workbook Wire Map. It is a **Gate-6 physical action** requiring its own
authorization.

### Optional single-node dry run

For a first-ever site or new hardware model, validate one node before the
fleet:

```bash
make generate-inspection-nmstate INSPECTION_CANDIDATE=<node>
make prepare-inspection-preflight INSPECTION_CANDIDATE=<node>
make inspect-controlled-candidate \
  INSPECTION_CANDIDATE=<node> INSPECTION_AUTHORIZE_PHYSICAL_BOOT=<node>
```

The authorization value must exactly equal the candidate name. Reports land in
`output/<arch>/<site>/reports/inspection/test/` — existing reports block
reuse of those test names; preserve them explicitly.

### Fleet inspection

1. **Prepare** (no hardware contact):

   ```bash
   export FLEET_RUN_ID="$(date -u +%Y%m%dT%H%M%SZ)"

   make prepare-fleet-inspection \
     FLEET_RUN_ID="$FLEET_RUN_ID" \
     FLEET_NODES=<k8s-node-1>,<k8s-node-2>,<gpu-node-1> \
     FLEET_CONCURRENCY=2
   ```

   `FLEET_NODES` is an explicit comma-separated list — there is no automatic
   whole-cluster selection. Review the generated bundle under
   `output/<arch>/<site>/ocp/inspection/fleet/<run-id>/`:
   `plan.yml` (nodes, BMC endpoints, MACs, timeouts), `nmstate/`,
   `early-network/`, `callback-routes.yaml`, `preflight-vars.yaml`,
   `prepared.yaml`. Preparation also **selects** the run in `.era-context` for
   later phases.

2. **Authorize and execute:**

   ```bash
   make inspect-fleet \
     FLEET_RUN_ID="$FLEET_RUN_ID" \
     FLEET_AUTHORIZE_RUN="$FLEET_RUN_ID" \
     FLEET_AUTHORIZE_NODES=<k8s-node-1>,<k8s-node-2>,<gpu-node-1>
   ```

3. **Review evidence** at `output/<arch>/<site>/reports/inspection/<run-id>/`:
   run-level `index.yaml`, `summary.yaml`, `runtime.yaml`; per-node
   `inventory.yaml`, raw inventory/port JSON, optional `storage.yaml`. A
   completed lifecycle does not imply reconciliation passed — read the
   summaries. Wire Map mismatches fail validation but preserve evidence.

Key facts:

- CPU alias/MAC identity is strict. GPU and host-OOB rows are matched by
  reviewed MAC to the unique observed PCI-backed NIC. Initial ABI network
  configuration is CPU-only; GPU rail configuration is Day 2.
- RAID checks only run for nodes with a reviewed `storagePolicy` in the
  collection `ocp_nodes` entries.
- For Day 2 or maintenance runs, use
  `FLEET_INSPECTION_PURPOSE=node-lifecycle` and `FLEET_CONCURRENCY=1`.
- A successful fleet inspection produces the ABI eligibility (or
  physical-readiness) receipt that later phases consume. Do not delete it.

---

## Phase 6 — Optional disk cleaning

Reference: [INSPECTION_PREFLIGHT.md](INSPECTION_PREFLIGHT.md) (cleaning
sections)

Optional but required if nodes carry prior data. Scope is **all native
eligible disks and partitions on the selected hosts, including data disks** —
installation-disk hints do not narrow it. UEFI boot-entry cleanup precedes
disk metadata cleaning by default (`FLEET_WIPE_CLEAN_UEFI_NVRAM=0` omits it).
This does not reset BIOS settings.

> **OEM binding:** `prepare-fleet-wipe` reads the workbook `ocp_oem` and
> requires agreement with `ocp-settings.yml` `oem`; the vendor profile
> (hardware type, boot, management, power) is sealed into the plan and
> `review.txt`. **Dell only today; per-node OEM selection is planned.**

1. **Prepare** with the successful inspection run selected (from context or
   `FLEET_RUN_ID`):

   ```bash
   export FLEET_WIPE_RUN_ID="$(date -u +%Y%m%dT%H%M%SZ)"

   make prepare-fleet-wipe FLEET_WIPE_CONCURRENCY=<1..node-count>
   ```

   Review `review.txt` in `output/<arch>/<site>/ocp/wipe/fleet/<wipe-run-id>/`
   — it lists the all-disk scope, historical disks, concurrency, and clean
   steps. Concurrency is sealed at preparation and cannot be raised at
   execution.

2. **Authorize and execute** — interactive (type `wipe` at the prompt):

   ```bash
   make wipe-fleet-disks
   ```

   or unattended:

   ```bash
   make wipe-fleet-disks \
     FLEET_AUTHORIZE_WIPE_RUN="$FLEET_WIPE_RUN_ID" \
     FLEET_AUTHORIZE_WIPE_NODES=<node-list-matching-review>
   ```

3. **Evidence** lands under `output/<arch>/<site>/reports/wipe/<wipe-run-id>/`
   (`outcome.yaml` per node, `summary.yaml`, `receipt.yaml`, complete private
   Ironic/HTTPD logs under `service-logs/`). Completion requires every node
   back in `manageable` with verified Off/media detachment.

An unresolved or failed clean blocks later installation preparation through
the cleaning ledger. After verified terminal failure, record an explicit
disposition with `make record-fleet-wipe-disposition`. The retired
`wipe-fleet-install-disks` command fails rather than narrowing scope.

---

## Phase 7 — Installation media build

Reference: [ABI_MEDIA_MODES.md](ABI_MEDIA_MODES.md)

Builds the ABI ISO from the successful, eligible inspection run selected in
`.era-context`:

```bash
make generate-ocp-iso
```

- Requires the inspection run's ABI eligibility receipt, exact initial fleet
  membership, and matching initial manifests.
- The pinned installer EE (bound through the inspection preparation from the
  collection site's `cluster-vars.yaml`) provides
  `openshift-install`; release provenance is sealed into the build receipt
  (`media-build.yaml`). Optional `OCP_EE_IMAGE` / `OPENSHIFT_INSTALL` Make
  overrides exist for development.
- Output: `output/<arch>/<site>/ocp-iso/<inspection-run-id>/` — **preserve the
  entire directory including private installer state and authentication
  assets**; serving and repeat installs depend on it.
- Variant modes (`full-ram`, `minimal`, `manual`) require a named build:

  ```bash
  make generate-ocp-iso ABI_MEDIA_BUILD_ID=<unique-build-name>
  ```

  Named builds live under `ocp-iso/<inspection-run>/builds/<build-name>/` and
  must be passed to installation preparation with the same
  `ABI_MEDIA_BUILD_ID`.

---

## Phase 8 — Installation preparation and ISO serving

Reference: [ABI_INSTALLATION.md](ABI_INSTALLATION.md)

With the inspection run selected and media built:

```bash
make prepare-ocp-install          # first install using the built ISO
make serve-ocp-iso                # start the Ironic/HTTPD serving runtime
```

- **Review** `output/<arch>/<site>/ocp/install/fleet/<inspection-run-id>/review.txt`
  before serving. Preparation verifies inspection eligibility, endpoint
  mapping, installer/release provenance, membership, routes, and BMC
  addresses; it records ISO and private asset hashes.
- Serving copies only `agent.x86_64.iso` into a dedicated media directory —
  the credential-bearing installer directory is never mounted into
  Ironic/HTTPD. The runtime opens firewall rules for the reviewed BMC IPv4
  addresses only.
- Serving **leaves the runtime running** for the boot phase, guarded by
  `/tmp/rhvp-fleet-inspection-runtime.lock`. Repeating serving while the
  runtime is owned is rejected. Do not delete the lock or force broad
  Podman/firewall cleanup — use the retirement path if the runtime must be
  cleaned up deliberately.
- Each invocation records an `attempt-*` directory under
  `reports/installation/<inspection-run-id>/serving/`.

**Repeat installation** with the existing ISO and same inspection lineage:

```bash
make prepare-ocp-reinstall        # fresh attempt ID under the same inspection run
```

Then `serve-ocp-iso` and `prepare-ocp-boot` select the new attempt
automatically. Original preparation, ISO, and evidence are never overwritten.

---

## Phase 9 — Node boot, monitoring, and completion

Reference: [ABI_INSTALLATION.md](ABI_INSTALLATION.md)

1. **Prepare the boot plan** (no hardware contact):

   ```bash
   make prepare-ocp-boot
   ```

   Review the boot review artifact: exact attempt, physical hosts, expected
   Kubernetes nodes, ISO, and release.

2. **Authorize and boot.** Interactive (type `boot`):

   ```bash
   make boot-ocp-nodes
   ```

   or unattended:

   ```bash
   make boot-ocp-nodes FLEET_AUTHORIZE_BOOT_RUN=<installation-attempt-id>
   ```

   > **OEM binding:** the workbook `ocp_oem` selects the boot profile, sealed
   > independently of the serving plan. **Dell only today; per-node OEM
   > selection is planned.** Dell profile: one-time virtual-media override
   > (UEFI/CD/Once), `reset_type: none`, separate Redfish power-on; the
   > persistent BIOS boot order is unchanged and media is ejected at
   > completion cleanup without powering off installed nodes.

3. **Monitoring.** The pinned installer EE runs native
   `agent wait-for bootstrap-complete` (default 60 min) and
   `agent wait-for install-complete` (default 90 min), then a bounded API gate
   requires every expected node Ready (default 900 s). If a wait fails or
   observation is interrupted after nodes booted:

   ```bash
   make resume-ocp-install FLEET_AUTHORIZE_BOOT_RUN=<installation-attempt-id>
   ```

   For `mode: manual` media, `boot-ocp-nodes` instead waits for interactive
   Enter after you insert media and boot nodes; return to an interrupted gate
   with `make continue-ocp-install FLEET_AUTHORIZE_BOOT_RUN=<attempt>`. There
   is no unattended confirmation flag for manual mode.

4. **Completion.** `SUCCEEDED` requires native installation completion,
   full-fleet readiness, **and** verified cleanup (override disabled, media
   ejected, owned services/secrets/volumes/firewall rules removed). Complete
   private installer/bootstrap logs and API snapshots are retained beside
   `runtime.yaml` under
   `reports/installation/<inspection-run-id>/attempts/<attempt-id>/` — these
   may contain credentials or sensitive cluster information; **do not publish
   the report tree.**

`BOOTED` means media and the one-time override were verified before power-on
and the system was observed On — it does not by itself prove ISO startup or
installation completion.

---

## Phase 10 — Cluster access

Reference: [ABI_INSTALLATION.md](ABI_INSTALLATION.md) (access section)

Source the helper once per shell:

```bash
source ~/enterprise-ras/net-configurator/scripts/oc-ee.sh
```

Then from any directory:

```bash
oc_ee get nodes -o wide
oc_ee get clusterversion
```

The function reads `.era-context` and the selected installation reference on
every invocation, using the completed attempt's private working kubeconfig and
the digest-pinned installer EE. It validates the kubeconfig structure,
endpoint, inline credentials/CA, and TLS settings against the sealed source.
Only the kubeconfig is mounted read-only; installer state and the kubeadmin
password are not. The selected installation must record successful
bootstrap, installation, fleet readiness, and cleanup. Add the source line to
your `~/.bashrc` yourself — installation does not edit shell startup files.

Verify any worker MachineConfig customizations (e.g. `iommu=pt`) landed:
check the MachineConfig, MachineConfigPool convergence, and effective kernel
arguments on each targeted node — MachineConfig kernel arguments configure
the installed OS, not the discovery ISO.

---

## Phase 11 — Replacement and retirement

Reference: [ABI_INSTALLATION.md](ABI_INSTALLATION.md) (retirement section)

A healthy cluster may be replaced at the same or a different release; a failed
installation uses the same retirement process. Preserve actual historical
outcomes — never mark an installation failed to permit replacement.

```bash
make prepare-ocp-retirement ABI_RETIREMENT_ATTEMPT=<attempt> \
  ABI_RETIREMENT_REASON=<reason> ABI_RETIREMENT_TARGET_RELEASE=<pullspec-with-digest>
# review .../retirement/review.txt
make retire-ocp-runtime ABI_RETIREMENT_ATTEMPT=<attempt> \
  FLEET_AUTHORIZE_RETIREMENT_RUN=<attempt>
```

Require `retirement/receipt.yaml` to report `RETIRED`,
`cleanup_verified: true`, `node_mutations: false`. Retirement removes only
owned services, volume, secrets, and firewall rules; nodes keep their current
power/media state; the original ISO and auth remain. Then separately
prepare/review/authorize a fresh fleet wipe and a fresh installation
(`prepare-ocp-reinstall` reuses the existing validated ISO for same-version
reinstalls).

---

## Appendix A — Phase-gate quick reference

| # | Command | Review artifact | Authorization | Evidence root |
|---|---|---|---|---|
| 1 | `make import EXCEL=...` | validation output | — | `input/<arch>/<site>/` |
| 2 | Review shared pull-secret and collection site inputs; `make air-setup` if using Air | non-secret policy and credential availability | — | separate shared, deployment and collection-site stores; see Phase 2 |
| 3 | `make generate` / `generate-ocp` | — | — | `output/<arch>/<site>/` |
| 3A (optional) | `make validate-air-fabric SERVER_OS=rhcos ...` → `make validate-all` → regenerate physical outputs | Air context, images, fabric/ping results, physical-context review | operator-selected simulation scope; no physical boot authorization | retained private Air evidence; copy `/tmp/ping-matrix-report.txt` |
| 4 | `make switch-ztp-deploy` | deployment confirmation | interactive confirm | switches + ZTP server |
| 5 | `make prepare-fleet-inspection` → `inspect-fleet` | `plan.yml`, bundle files, `review.txt` | `FLEET_AUTHORIZE_RUN` + `FLEET_AUTHORIZE_NODES` (or typed confirm) | `reports/inspection/<run-id>/` |
| 6 | `make prepare-fleet-wipe` → `wipe-fleet-disks` | `review.txt` (all-disk scope) | `FLEET_AUTHORIZE_WIPE_RUN` + `FLEET_AUTHORIZE_WIPE_NODES` (or type `wipe`) | `reports/wipe/<wipe-run-id>/` |
| 7 | `make generate-ocp-iso` | `media-build.yaml` | — (build only) | `ocp-iso/<inspection-run>/` |
| 8 | `make prepare-ocp-install` → `serve-ocp-iso` | `review.txt` | — (serving runtime) | `reports/installation/<run>/serving/` |
| 9 | `make prepare-ocp-boot` → `boot-ocp-nodes` | boot review | `FLEET_AUTHORIZE_BOOT_RUN` (or type `boot`) | `reports/installation/<run>/attempts/<attempt>/` |
| 10 | `source scripts/oc-ee.sh` | selected-installation checks | — | private kubeconfig |
| 11 | `prepare-ocp-retirement` → `retire-ocp-runtime` | `retirement/review.txt` | `FLEET_AUTHORIZE_RETIREMENT_RUN` | `retirement/receipt.yaml` |

## Appendix B — Failure and stop behavior

- **No automatic retries.** Failed or uncertain operations stop; queued
  admissions stop while admitted workers continue safe observation. Never
  resubmit an uncertain mutation.
- **Append-only evidence.** Existing preparation/evidence directories are
  refused, never overwritten. After a failed preparation, fix the cause and
  choose a fresh run ID.
- **Runtime locks and claims.** Serving uses
  `/tmp/rhvp-fleet-inspection-runtime.lock`; boot/installation runs use
  one-time claims. Do not delete locks, do not run broad Podman/firewall
  cleanup to force a retry — use `retire-ocp-runtime` for reviewed cleanup.
- **Interrupted observation.** Use `resume-ocp-install` with the same attempt
  authorization; it never repeats node boot. Partial boot or interrupted
  shared teardown requires reviewed recovery, not replay.
- **Unresolved cleaning blocks installation.** The cleaning ledger gates
  `prepare-ocp-install` until cleaning completes or records an explicit
  disposition.
- **Private evidence.** Complete service logs, installer logs, and API
  snapshots under `reports/` may contain credentials — retain privately, do
  not publish.

## Appendix C — Day-2 pointers

- GPU rail NNCP configuration and the GPU operator remain Day-2 work after
  the cluster is up (see [OCP_PREPRODUCTION_VALIDATION.md](OCP_PREPRODUCTION_VALIDATION.md)).
- Day-2 node inspection/maintenance: `make prepare-fleet-inspection
  FLEET_INSPECTION_PURPOSE=node-lifecycle FLEET_NODES=<node>
  FLEET_CONCURRENCY=1`, then the usual review + authorization.
- Worker `iommu=pt` delivery via MachineConfig: see the README
  "Additional installation manifests" section; verify MachineConfigPool
  convergence and effective kernel arguments post-install.

## Appendix D — Troubleshooting index

| Symptom | Start with |
|---|---|
| Excel validation/import errors | README "Import and Generate Errors"; [EXCEL_CONFIGURATION_GUIDE.md](EXCEL_CONFIGURATION_GUIDE.md) |
| Switches not provisioning (ZTP) | README "ZTP Issues"; [ZTP_VALIDATION.md](ZTP_VALIDATION.md); [OOB_SERVER_SETUP.md](OOB_SERVER_SETUP.md) |
| Inspection reconciliation failures | [INSPECTION_PREFLIGHT.md](INSPECTION_PREFLIGHT.md) (Wire Map semantics) |
| Wipe failure / unresolved cleaning | [INSPECTION_PREFLIGHT.md](INSPECTION_PREFLIGHT.md) (cleaning sections); `record-fleet-wipe-disposition` |
| Media build / variant failures | [ABI_MEDIA_MODES.md](ABI_MEDIA_MODES.md) |
| Serving runtime conflicts, locks | [ABI_INSTALLATION.md](ABI_INSTALLATION.md) (serving behavior) |
| Boot/monitoring failures | [ABI_INSTALLATION.md](ABI_INSTALLATION.md) (boot section); `resume-ocp-install` |
| Cluster access problems | [ABI_INSTALLATION.md](ABI_INSTALLATION.md) (access section) |
| Context confusion (wrong arch/site) | `make show-context`, `make use`, `make list-sites` |
