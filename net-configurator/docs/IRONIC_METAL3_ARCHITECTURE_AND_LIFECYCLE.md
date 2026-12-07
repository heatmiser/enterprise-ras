# Ironic, Metal³, and the initial OpenShift bare-metal installation

This reference explains the components behind the project's physical inspection,
optional disk cleaning, and Agent-based Installer (ABI) workflows. Read it beside
the [bare-metal installation runbook](BAREMETAL_INSTALL_RUNBOOK.md), which owns the
operational sequence and authorization gates. This document explains why those
steps exist, which component acts, and what the resulting evidence establishes.

Networking coverage ends at successful initial OpenShift installation and node
readiness. It includes early boot networking, inspection networking, ABI host
networking, and the transition to installed RHCOS. Configuration after the initial
installation is outside scope.

## Contents

- [Source baseline and evidence](#source-baseline-and-evidence)
- [Component vocabulary](#component-vocabulary)
- [Project architecture and execution locations](#project-architecture-and-execution-locations)
- [Three distinct execution paths](#three-distinct-execution-paths)
- [Runtime services, images, and media](#runtime-services-images-and-media)
- [Networking from firmware to installed RHCOS](#networking-from-firmware-to-installed-rhcos)
- [Mapping components to runbook phases](#mapping-components-to-runbook-phases)
- [Physical inspection in detail](#physical-inspection-in-detail)
- [Optional native cleaning in detail](#optional-native-cleaning-in-detail)
- [ABI build, serving, boot, and installation](#abi-build-serving-boot-and-installation)
- [State, evidence, ownership, and recovery](#state-evidence-ownership-and-recovery)
- [Troubleshooting by failing boundary](#troubleshooting-by-failing-boundary)
- [Qualification and implementation boundaries](#qualification-and-implementation-boundaries)
- [Implementation source map](#implementation-source-map)

## Source baseline and evidence

The implementation descriptions were reviewed on 2026-12-07 against these local
source revisions:

| Repository | Reviewed revision | Role in this reference |
| --- | --- | --- |
| `enterprise-ras` | `b2e11ab11bfea652b6db53122afdb11b044eb77b` | net-configurator adapters, generation, operator targets, and site context; deferred centralized-credential work is excluded |
| `rhvp.baremetal_ocp` | `e7f0e8628f277551bf3b89103a829192f998b83c` | Collection primitives, fleet lifecycles, installation driver, and retirement |
| `ee-builds` | `16cf0679db2b4f2eb96a00fc2d120af3f725d2a8` | Reviewed OCP tooling EE and base-image definitions; not proof of the build source for any already-consumed image digest |

This overview, the companion runbook additions, and the README navigation
additions extend the documentation beyond that enterprise-ras implementation
baseline. Collection and EE-definition links below pin the reviewed sources.
Local net-configurator links follow this checkout and must be reviewed when its
implementation changes. The ee-builds baseline is a local source snapshot, not a
claim about its latest remote revision, publication status, or general readiness.

Four kinds of statements appear here:

| Evidence class | Meaning |
| --- | --- |
| Implemented | Supported by the reviewed source; does not establish a successful physical run |
| Historically exercised | Recorded as physically exercised in the collection's pinned documentation; not a new live verification |
| Reference composition | Code exists for a separate composition; not the integrated fleet contract |
| Upstream behavior | Explanation from official component documentation; exact availability depends on the selected release images |

The reviewed repositories are not proof of the code, images, or services currently
running on a bastion. A prepared operation records its own image digests, source
bindings, membership, and artifact identities. Use those records to diagnose an
actual attempt. Upstream `latest` and `main` references explain mechanisms and may
describe features newer than the release-matched runtime.

## Component vocabulary

| Component or term | What it is | Project responsibility or boundary |
| --- | --- | --- |
| Ironic | Bare-metal lifecycle service, originally developed within OpenStack and usable independently | Hardware inspection and cleaning backend; also supplies the project's ABI media-publishing runtime |
| Ironic API | REST interface for node records, ports, inventory, requested state transitions, and driver capabilities | Called by collection roles; its operation acceptance is separate from physical completion |
| Ironic conductor | Worker responsible for executing node lifecycle operations through hardware interfaces | Coordinates BMC actions and IPA work during inspection and cleaning |
| Ironic hardware type | Driver family such as `idrac` or `redfish` | Constrains the compatible boot, power, management, inspect, and deploy interfaces |
| Ironic hardware interface | Implementation for one function, such as Redfish power or virtual-media boot | A hardware type and its selected interfaces form an explicit profile; vendor support is not interchangeable |
| IPA | Ironic Python Agent running in a temporary live environment on the physical host | Collects in-band inventory and performs native in-band cleaning; it is not the OpenShift installation agent |
| Inspection hook | Ironic-side processing of reported inspection data | Parses LLDP and associates physical attachment data with Ironic Port records |
| Metal³ | Project integrating bare-metal management with Kubernetes APIs | Provides the architectural context for BMO and Ironic; using an Ironic image does not imply deployment of every Metal³ component |
| BMO | Bare Metal Operator, a Kubernetes controller | Reconciles `BareMetalHost` resources through Ironic in the optional discovery composition |
| `BareMetalHost` / BMH | `metal3.io` custom resource describing a physical host and its lifecycle intent/status | Separate from an Ironic node record and from the installed cluster's Kubernetes `Node` |
| `NMStateConfig` | Assisted-installation custom resource containing host network configuration and interface identity | Created by the separate discovery composition; not the file-based network input used by integrated inspection |
| BMC / iDRAC | Out-of-band service processor; iDRAC is Dell's implementation | Controls power, boot settings, and virtual media independently of host OS networking |
| Redfish | HTTP-based hardware-management API | Used through Ironic for inspection/cleaning and directly by the integrated automatic ABI boot driver |
| Virtual media | BMC-presented remote media, commonly exposed to the host as a virtual CD/DVD | Carries inspection/cleaning boot media or the ABI ISO, depending on the operation |
| RHCOS | Red Hat Enterprise Linux CoreOS | Provides both temporary live environments and the installed OpenShift node OS; these have distinct configuration lifetimes |
| Ignition | Early provisioning mechanism for CoreOS systems | Delivers live/installed configuration as constructed by the selected media and installer tooling |
| NMState | Declarative host-network configuration model and tooling | Describes interface identity, bonds, addressing, routes, and DNS; it does not configure the external switch fabric |
| ABI | OpenShift Agent-based Installer | Builds the installation ISO and coordinates installation with agent/Assisted components |
| Assisted Service | Installation coordination service used by the agent installation runtime | Receives host inventory/validation and coordinates cluster installation; distinct from Ironic |
| Rendezvous host | Selected initial control-plane host carrying ABI discovery and bootstrap responsibilities | An installation host, not the bastion and not an additional permanent machine |
| HTTPD | HTTP media server in the Ironic runtime pod | Serves boot artifacts; HTTP success alone says nothing about installation success |
| EE | Containerized execution environment containing the automation/tooling dependencies | Supplies selected `oc`/`openshift-install` tooling; separate from the Ironic and host-agent containers |
| NVIDIA DSX Air | Cloud-hosted infrastructure simulation platform for creating data-center digital twins | Optional pre-deployment fabric/guest validation; does not establish physical BMC or bare-metal lifecycle qualification |

Upstream orientation: [Ironic in Metal³](https://book.metal3.io/ironic/introduction.html),
[BMO](https://book.metal3.io/bmo/introduction), and
[IPA](https://docs.openstack.org/ironic/latest/admin/drivers/ipa.html).
The terminology above is scoped to this project's use; upstream capability is
broader than the project's implemented and qualified paths.
The [NVIDIA DSX Air guide](https://docs.nvidia.com/dsx-air) defines the simulation
product; DSX Air is its product name here, not an acronym expansion.

## Project architecture and execution locations

```mermaid
flowchart TB
    W["Canonical workbook and site policy"] --> N["net-configurator: generation and sealed preparation"]
    O["Operator: selection, review, authorization"] --> N
    N --> P["Plans, manifests, identities, hashes, receipts"]
    P --> A["Provisioning host: local Ansible controller and collection"]
    A -->|"Invoke tools; Ansible stays on host"| E["Short-lived pinned OCP tooling EE containers"]
    E -->|"Release and artifact results"| A
    A --> I["Same host: Ironic API and conductor service"]
    A --> H["Same host: HTTPD and owned media storage"]
    I -->|"Inspection and cleaning control"| B["BMC / Redfish"]
    A -->|"Automatic ABI boot: direct Redfish"| B
    B -->|"Present virtual media and control power"| T["Physical host"]
    T -->|"IPA inventory and cleaning protocol"| I
    H -->|"Boot media and optional external rootfs"| T
    T --> R["ABI agent and rendezvous installation services"]
    R --> K["Installed RHCOS and initial OpenShift cluster"]
```

The diagram shows the integrated local-execution arrangement: Ansible and the
provisioning services run on the provisioning execution host. An operator can
access that host from a workstation, but this does not split Ansible control
from the provisioning runtime. The consumer wrappers invoke local playbooks;
the fleet coordinator and installation-monitor action plugins explicitly require
local execution. Paths, Podman storage/cache, routes, firewall rules, BMC access,
and cluster API access must be valid in that execution context. A developer's
checkout container does not provide that environment merely by containing code.

| Execution location | Work performed there | State to inspect there |
| --- | --- | --- |
| Operator workstation or checkout | Workbook selection, review, command invocation, possibly local preparation | `.era-context`, selected run/attempt references, generated review and preparation |
| Ansible controller on provisioning host | Local adapter/collection orchestration, worker scheduling, installer supervision and evidence collection | Task results, process/worker state, controller-side reports and owned tooling containers |
| Provisioning bastion/bootstrap execution host | Podman services, media files, routes and scoped firewall access | Recorded container IDs, shared volume, service logs, runtime owner/lock |
| Tooling EE | Release inspection, media construction, installer observation as invoked by the workflow | Pinned image identity, native tool versions, retained installer outputs |
| BMC | Redfish requests, media slots, one-time boot and power state | Exact system/media URIs and readback; separate from host NIC state |
| Physical host during IPA boot | Early networking, live rootfs, IPA inventory and cleaning | Console, rootfs fetches, IPA callbacks, inventory, clean-step progress |
| Physical host during ABI boot | Installation agent; rendezvous services on the selected host | Agent registration/validation, native installation logs, reboot progress |
| Installed RHCOS nodes | Persistent host networking and initial cluster participation | Installed connection profiles, node identity, Ready state and installer completion |

`fleet_inspection_coordinator`, `fleet_native_disk_clean_coordinator`, and
`abi_install_monitor` are controller-side action plugins. They run scheduling or
supervision on the Ansible controller rather than moving those functions to a
remote managed host. In contrast, `abi_media_verify` is an Ansible module: its
Podman and host-tool calls run where the task executes. The integrated consumer
also imports the shared media verifier directly from its local Python builder.
Installing dependencies on both a workstation and a remote bastion does not make
a split-controller topology supported by these local-execution contracts.

`bootstrap` in an Ansible inventory is an execution-host label. It must not be
confused with ABI bootstrap duties on the rendezvous host. ABI does not require
an additional temporary bootstrap machine of the kind used by other installation
methods. See the
[OpenShift 4.22 ABI preparation guide](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_an_on-premise_cluster_with_the_agent-based_installer/preparing-to-install-with-agent-based-installer).

The ownership split is deliberate: net-configurator resolves workbook/site
intent and presents the operator workflow; the collection implements bounded
reusable operations. Neither should silently change the other's recorded inputs
to repair an old attempt.

### Site inputs and credential ownership

The site policy files below live under `input/<arch>/<site>/` unless another
location is stated. They define different parts of the operation. In this
baseline, the collection site's physical-node policy and BMC vault remain
separate from net-configurator's shared Air/pull-secret vault and generated
deployment credentials; centralized credential onboarding is deferred.

| Input or store | Owns | Consumers and boundary |
| --- | --- | --- |
| Canonical `input/<arch>/<site>/<arch>.xlsx` | Imported topology, physical identity, site networking, OpenShift release intent and declared OEM | Import/generation and preparation; workbook/settings agreement is checked before supported operations |
| `ocp-settings.yml` | Explicit node roles, cluster/OEM settings, disk policy and reviewed overrides | OCP generation and fleet preparation; it must agree with canonical workbook values where both declare intent |
| `<collection-root>/inventories/<site>/cluster-vars.yaml` | Digest-pinned `ocp_ee_image`, physical `ocp_nodes`, BMC endpoint/driver/TLS policy and system identity | Inspection preparation reads this separately maintained collection-site input; it is not generated from a `baremetal-settings.yml` file in this baseline |
| `abi-media.yml` | `full`, `full-ram`, `minimal`, or `manual` consumer selection and permitted rootfs-serving URL policy | ABI builder and preparation; `manual` selects operator boot ownership while using full ISO content |
| `ironic-httpd.yml` | Optional HTTPD media-serving profile and separately opted-in host sysctl policy | Reviewed inspection, cleaning and serving preparations; runtime teardown does not undo persistent policy |
| `ironic-redfish.yml` | Adaptive Redfish transport retry policy for native cleaning | Wipe preparation/execution; not authorization to replay a destructive clean request |
| Net-configurator `.era-secrets/air-secrets.yml` | Shared Air configuration and `ocp_pull_secret` | Python generation loads the shared vault; native inspection preflight and ABI serving load its pull secret through Ansible |
| `<collection-root>/inventories/<site>/secrets.yaml` | Site BMC credential mapping | Inspection, cleaning and automatic ABI boot wrappers pass the selected site vault to Ansible; selected-node adapters use `no_log` |
| Generated inventory `group_vars/all/secrets.yml` | Switch/server deployment passwords | Separate from BMC credentials and installer-generated cluster auth; protect generated deployment output |

See [secrets and vault management](SECRETS_AND_VAULT.md) and the runbook's
[credential onboarding](BAREMETAL_INSTALL_RUNBOOK.md#phase-2--credential-onboarding).
`make air-setup` configures Air credentials; it does not provision the BMC vault
or collect the OpenShift pull secret. Physical generation prefers shared-vault
`ocp_pull_secret` over `ocp-settings.yml` `pull_secret_path`, and reads the public
key selected by `ssh_key_path`. Preflight and serving require the shared-vault
pull secret even if generation used a file fallback. The wrappers select a saved
`.era-secrets/vault-pass` when present, otherwise Ansible prompts. These are the
reviewed baseline interfaces, not the deferred configurable secrets-root/provider
implementation. Successful decryption is not a credential-validity test.

Three credential families have separate ownership and lifetimes:

- **Site inputs:** BMC credentials authorize hardware calls; registry credentials
  authorize image access and IPA customization. Shared-vault loading and the
  selected collection-site vault supply values to their respective consumers. Sensitive tasks use
  `no_log`; that output control does not make every generated artifact non-secret.
- **Runtime Ironic API credentials:** supplied or generated by `ironic_deploy`,
  then represented by the runtime's Podman secrets and client facts. These are
  distinct from the BMC credential mapping. The customized IPA pull-secret input
  is also a separate runtime secret; it is not an Ironic API password.
- **Installer-generated credentials:** kubeconfig and other cluster auth assets
  belong to the private installation workspace and completion handoff. They are
  neither site BMC credentials nor media-server authentication. Only reviewed
  boot artifacts enter HTTP publication.

## Three distinct execution paths

### Integrated fleet workflow

This is the primary path described by the runbook:

1. Generate and seal explicit physical inspection inputs.
2. Execute Ironic/IPA inspection and reconcile observed identities.
3. Optionally execute separately authorized native cleaning through Ironic/IPA.
4. Build ABI media from eligible inspection lineage.
5. Prepare an installation attempt and start the owned Ironic/HTTPD publisher.
6. Authorize automatic direct-Redfish boot, or complete the manual boot handoff.
7. Observe ABI installation and exact fleet readiness; verify owned cleanup.

BMO and Kubernetes BMH resources are not prerequisites for these integrated
inspection, cleaning, and automatic ABI boot operations. During ABI serving,
Ironic's publishing capability is reused without making Ironic's provision state
the cluster-installation success criterion.

### Optional BMO discovery composition

The collection's `playbooks/discovery.yml` starts BMO and invokes
`baremetal_host_enroll`. The role creates a BMC credentials Secret,
`agent-install.openshift.io/v1beta1` `NMStateConfig`, and a `BareMetalHost` with
BMC address, boot MAC, cleaning mode, and optional root-device hints.

```mermaid
flowchart LR
    D["Discovery playbook"] --> BMO["BMO container"]
    D --> CR["Kubernetes API: BMH, Secret, NMStateConfig"]
    BMO -->|"Watch and reconcile BMH"| CR
    BMO --> I["Existing Ironic API"]
    I --> B["BMC and physical host"]
    CR -.-> C["Required CRDs and installation controllers"]
```

This composition needs a working Kubernetes API/kubeconfig and the relevant CRDs
and controllers. Its supplied tasks do not install a complete Assisted Service /
InfraEnv stack. The rendered BMH does not set `spec.networkData`; the
`NMStateConfig` uses an InfraEnv-selection label. Consequently, creating these
resources alone does not establish that NMState was consumed, applied before
every boot, or persisted into an installed OS. Those effects depend on the
surrounding controller composition and must be verified separately.

Some comments in the discovery playbook describe a broader intended integration.
The executable resource definitions establish the narrower contract described
here. Do not substitute this reference composition for the integrated fleet
inspection networking path.

Cluster API Provider Metal3 is a separate cluster-lifecycle integration; the
integrated workflow does not install it. Likewise, cluster-managed bare-metal
services associated with another OpenShift provisioning architecture are not
automatically deployed by these standalone Podman roles.

### Older standalone provisioning composition

`playbooks/provision_cluster.yml` is a reference composition with
`rhvp.ocp_landing_zone`, direct Ironic REST calls, optional introspection, and
Ironic `ramdisk` deployment of an ABI ISO. It includes transitions toward
`active` and separate installer completion waits.

It is not the sealed fleet workflow. In particular, its first-observed-disk
handling is not the integrated fleet's reviewed disk-identity contract. Its
variable interfaces and sequencing must not be copied into fleet preparations
as an alternate way around eligibility, ownership, or authorization checks.

## Runtime services, images, and media

### Release and image provenance

The configured OpenShift release and tooling EE supply the component/media
selection context. `ironic_image_resolve` uses `oc adm release info` to resolve
named release components to image references; its default component list is
`ironic` and `baremetal-operator`. Inspection media preparation also requires
the downloader, image customizer, and IPA image inputs selected by its caller.
Resolving a BMO image does not mean a workflow starts BMO.

The selected installer reports RHCOS stream artifact URLs and checksums through
`openshift-install coreos print-stream-json`. The media preparation role checks
the downloaded kernel, initramfs, rootfs, and ISO against those values. Do not
derive live-media filenames solely from an OpenShift minor number or substitute
an arbitrary upstream IPA image for the release-bound input.

Image digests identify container content; artifact SHA256 values identify file
content; plan/source bindings identify the reviewed operation. All are needed:
a correct ISO digest does not establish correct node selection or BMC identity.

### Tooling execution environment architecture and host boundaries

Three execution layers remain distinct throughout the integrated workflow:

| Layer | Runs | Dependency boundary |
| --- | --- | --- |
| Provisioning host runtime | Python adapters, Ansible, action-plugin coordinators, Podman and required host tools | The controller and its local task execution context must have the actual paths, permissions, routes and dependencies |
| OCP tooling EE containers | Selected `oc`, `openshift-install` and media utilities, invoked for bounded tasks | The EE is used as a tooling image; these integrated wrappers do not launch their playbooks through `ansible-navigator` or an AAP job |
| Provisioning service/host-agent containers | Ironic, HTTPD, customizer, optional BMO, and agents in their respective environments | Separate images and lifecycles; the tooling EE does not itself become the Ironic service or the physical host's IPA runtime |

The reviewed `ee-builds/dcm-ocp-ee-4.22/execution-environment.yml` is an
Ansible Builder v3 definition layered on `dcm-base-ee`. It extracts checksum-checked
release client/installer archives into `/usr/local/bin`, provides an
`openshift-clients` metadata stub for dependency resolution, and records the
selected OCP version in an image label. The reviewed base definition supplies
utilities including `xorriso`. The stub and label do not independently establish
the native binary versions; preflight records actual installer output and its
release payload identity.

This definition explains the intended image contents. Establishing which build
produced an already-consumed digest requires that image's build/publication
evidence. A minor-version image name, source definition or `ocp.version` label
alone cannot substitute for that provenance. The selected site's immutable
`ocp_ee_image` and its prepared lineage determine the tools used for an operation;
this document does not select a replacement image or qualify EE publication.

The invocation model varies by stage; digest pinning does not imply a universal
pull policy or identical container options:

| Lifecycle stage | Actual tooling invocation | Pull, host-tool and provenance boundary |
| --- | --- | --- |
| Inspection preflight | `inspection_preflight_prepare` uses short-lived Podman containers to query `openshift-install version` and `coreos print-stream-json` | Can explicitly `podman pull` and inspect the configured EE when a resolved override is absent; validates the resulting immutable digest and release/version/architecture |
| Release component resolution | `ironic_image_resolve` runs `oc adm release info` as the command in the selected EE, mounting registry configuration | This role invocation has no explicit `--pull=never` or binary `--entrypoint` override; its generic host-`oc` fallback is separate from the integrated pinned-EE selection |
| ABI ISO creation | Consumer `build-abi-media.py` runs `openshift-install` in a short-lived `--userns=keep-id` container with an explicit entrypoint and private working paths | The build invocation has no explicit `--pull=never`; the reusable collection build role has its own command-style invocation and must not be assumed to use identical arguments |
| Variant verification | Shared `abi_media.py` runs named, short-lived utility containers with explicit entrypoints, `--pull=never`, `--network=none` and dropped capabilities | Requires cached pinned images; executes the explicit host `lsinitrd` separately and records its resolved path/hash for minimal/full-ram verification |
| ABI serving | Serving validates `installer_ee` and passes it to the component resolver | The tooling invocation resolves the release-matched Ironic image; Ironic/HTTPD services use that separate image |
| Installation supervision and fleet readiness | `abi_install_monitor` runs named installer-wait and `oc` containers using the serving plan's EE, explicit entrypoints, host networking, `--pull=never`, `--userns=keep-id` and dropped capabilities | Requires the EE in the invoking user's Podman storage; records waiter removal and completion evidence before permitted runtime cleanup |
| Initial completed-cluster access | `oc_ee` uses `oc-ee.py` to invoke `oc` from the recorded `installer_ee`, mounting only the selected kubeconfig read-only | Uses host networking and `--userns=keep-id`; this helper has no explicit `--pull=never` |

Host `podman` remains necessary to invoke containers. Minimal/full-ram media
verification also needs an executable host `lsinitrd` (default
`/usr/bin/lsinitrd`); having it only inside the EE does not satisfy that contract.
The verifier can run from the consumer builder or its Ansible module, so "host"
means the actual builder/module execution environment. These requirements do not
establish a host `lsinitrd` dependency for every full-media operation. The
full-ram verifier also uses its separately pinned CoreOS Installer utility image.

The provenance chain connects site `ocp_ee_image` to inspection preflight, eligible
inspection, media build and the serving/boot plan. Later operations check their
recorded bindings rather than adopting an unrelated current image tag. Registry
authentication, image caching, source identity and native tool compatibility are
different prerequisites; pinning a digest does not establish network reachability
or that the image is already cached under the correct Podman user.

For initial cluster access, `oc_ee` resolves the selected attempt from project
context and requires a matching `SUCCEEDED` boot outcome, bootstrap/installation
completion, exact fleet readiness, completed cleanup and no retained runtime.
It verifies the sealed original kubeconfig hash and validates the working
kubeconfig's self-contained TLS/credential structure and matching API URL. Native
installer waits may update the working credential bytes, so the helper does not
require those bytes to equal the original sealed file. It then invokes the
recorded tooling EE rather than selecting an arbitrary workstation `oc`.
See [initial cluster access in the runbook](BAREMETAL_INSTALL_RUNBOOK.md#phase-10--cluster-access).

### Bastion runtime inventory

| Resource | Purpose and relevant boundary |
| --- | --- |
| `metal3-ironic` pod | Host-network runtime grouping for the default ephemeral service layout |
| `metal3-ironic-ironic` | Runs `/bin/runironic`: API and conductor functions using the selected Ironic image |
| `metal3-ironic-httpd` | Runs `/bin/runhttpd` from that same image; serves files rather than orchestrating cluster installation |
| `metal3-ironic-shared` | Default named volume mounted at `/shared`; shared media/publisher state, not a durable substitute for external evidence |
| `rhvp-preprovisioning-customizer` | Static per-node IPA initramfs customization service used in inspection/cleaning media preparation |
| `metal3-ironic-*` Podman secrets | API credential inputs; customized IPA also has a separate pull-secret input |
| `metal3-bmo` | Optional discovery-path controller; absent from the integrated lifecycle |

These are default names, not sufficient ownership proof. Runtime records bind
concrete resource identities. The Ironic container is configured with
`IRONIC_USE_MARIADB=false`, selecting the image's local file-backed SQLite
database rather than an external MariaDB service. Persistence depends on the
database file's backing storage and which resources are removed; SQLite itself
does not make data ephemeral or imply loss on every process/container restart.
Ironic's internal database is runtime state, not the project evidence ledger.
Preserve externally recorded inventory and outcomes before teardown. See the
[Ironic image database configuration](https://github.com/openshift/ironic-image/blob/master/README.md#mariadb-configuration)
for the upstream switch; the deployed image remains release-bound.

`ironic_deploy` supports ephemeral Podman and Quadlet modes. The reviewed fleet
inspection/cleaning and ABI lifecycle use their specified ephemeral contracts;
Quadlet support in a reusable role does not establish fleet recovery support for
a persistent alternate layout. Physical LLDP hook validation and the optional
retained cleaning extension constrain their deployments to ephemeral mode. The
current fleet cleaning executor uses the stock-interface path described below;
it does not enable that retained custom extension.

HTTP tuning is opt-in. Persistent HTTPD configuration and optional host sysctl
policy have different lifetimes from runtime-only firewall rules and containers.
Normal teardown/retirement does not imply reversal of persistent host policy.
See the pinned
[HTTPD tuning reference](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/ironic-httpd-tuning.md).

### Two different live-media families

| Media | Host process and job | Required distinction |
| --- | --- | --- |
| Customized IPA preprovisioning media | RHCOS live environment running IPA for inspection or native cleaning | Not the ABI installation ISO; inspection need not build ABI media first |
| ABI full ISO | OpenShift agent installation environment with embedded rootfs | Installation data includes sensitive configuration; virtual-media lifetime still follows the workflow contract |
| ABI full-ram variant | Full media with verified `coreos.liveiso.fromram=1` behavior requested | Intended to copy embedded rootfs into RAM; static verification alone does not prove actual runtime independence from media |
| ABI minimal ISO plus external rootfs | Installation boot media referring to the matching served rootfs | BMC ISO access and host rootfs access are separate network paths; publish and retain both verified artifacts |

Manual is a boot method, not another ISO format. The implemented manual contract
uses full media and operator ownership of insertion/boot/ejection. The automatic
driver's recorded media ownership must not be applied to operator-owned media.
See [ABI media modes](ABI_MEDIA_MODES.md) and the pinned
[collection media contract](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/abi-media-modes.md).

Media customization can embed registry authentication material. Treat customized
initramfs, ABI ISO, installer state, and complete service logs as private until
their content is reviewed. Mount only the named boot artifacts into the serving
directory; never publish the whole installer workspace or its `auth/` directory.

## Networking from firmware to installed RHCOS

### Four configuration lifetimes

The inspection documentation sometimes calls its minimal NMState input
"Stage-1". The generator also calls the initial ABI host configuration "Stage 1".
These are different artifacts. This reference uses **inspection NMState** and
**Stage-1 ABI NMState** to avoid treating them as interchangeable.

| Layer | Consumer and timing | Configuration input | Lifetime and success test |
| --- | --- | --- | --- |
| Early kernel/initramfs networking | dracut/live boot before full live userspace | Generated kernel arguments and MAC-to-name mapping | Boot-local; required rootfs is retrieved over the intended network |
| Inspection NMState | Customized live environment hosting IPA | Per-node callback-only NMState | Inspection/cleaning live environment; IPA reaches Ironic and reports usable inventory or clean progress |
| Stage-1 ABI NMState | OpenShift agent live environment | Per-host `agent-config.yaml` `networkConfig` and interface identity | Establishes installation host networking; agents validate/register and reach installation dependencies |
| Installed-system networking | Installed RHCOS through first boot and cluster formation | Installer-transferred host connection configuration plus installed-system provisioning | Persists across installation reboot; exact expected nodes join and satisfy initial completion checks |

### Early kernel and initramfs networking

Virtual media solves delivery of the initial boot image. It does not ensure
the host can fetch an external live rootfs or contact an API. The BMC may fetch
the ISO successfully on its OOB interface while the host CPU NICs have no usable
address, bond, or route.

The inspection preparation binds ordered physical CPU NIC names to reviewed
MAC addresses and derives per-node early boot arguments from the callback
network input:

| Argument | Purpose |
| --- | --- |
| `ifname=` | Bind the intended early interface name to its physical MAC |
| `bond=` | Assemble the CPU bond before dependent traffic is required |
| `ip=` | Supply the static early-boot address, prefix/netmask, gateway and interface selection as rendered by the helper |
| `rd.neednet=1` | Require networking during the initramfs stage |
| `coreos.live.rootfs_url=` | Identify the live rootfs served by HTTPD; this is a media location, not a NIC configuration |

Review the complete rendered command line, including resolver arguments when
present. The rootfs reference and networking are complementary: neither replaces
the other. The collection's input validation and generation determine the exact
supported syntax; do not construct a second independent command line by hand.

For inspected nodes, `driver_info.kernel_append_params` includes `%default%` so
Ironic expands its release/rootfs defaults before adding node-specific networking.
Without that preservation, a per-node override can replace needed global defaults.
Node addresses must not be placed in global kernel parameters shared by a fleet.

The critical ordering is: name physical NICs, form the bond, establish IP/routing,
retrieve the rootfs, then run the customized live userspace. A configuration
applied only after the rootfs starts cannot solve a failure to fetch that rootfs.

### Inspection NMState and IPA callback connectivity

The per-node inspection configuration describes the minimal CPU-network path
back to the bastion/Ironic runtime. The supported inspection topology uses
`bond0`, reviewed member MACs, static IPv4 addressing, gateway and DNS inputs.
Its early-network companion must identify the same ordered bond members.

The static customizer builds a node-specific initramfs endpoint from these
inputs. The resulting live configuration enables IPA's inspection/cleaning
communication after early boot. It does not install OpenShift or establish a
persistent configuration on the eventual installed disk.

The input excludes host OOB interfaces, final ABI topology, OpenShift VIPs and
other networking unnecessary for IPA. Observing a physical NIC in inventory or
LLDP does not mean the workflow assigned that NIC an operational IP address.
Likewise, Ironic's `noop` network interface in the cleaning profile means the
network is externally prepared; it does not mean network connectivity is absent.

### Stage-1 ABI NMState

After physical inspection passes, the ABI build consumes reviewed initial host
identity, network configuration, role, and root-device policy. Host
`interfaces` entries in `agent-config.yaml` identify NICs; `networkConfig`
describes desired bonds, addresses, routes and DNS in NMState syntax.

For the reviewed generator's real-hardware CPU profile, the initial ABI bond is
`ns-bond0`. Inspection uses `bond0`. They serve different boots, so the naming
difference is intentional; correctness depends on physical member identity and
the configuration for that boot. KVM/Air naming and non-CPU role profiles have
their own generation branches. Never copy a simulated interface name into a
physical preparation merely because an address matches.

The switch fabric supplies the required L2/VLAN/LACP and routed connectivity.
The generated host profile does not require a VLAN subinterface for every
fabric VLAN: an access/native VLAN can carry the host bond's untagged traffic.
Check host and switch intent together before adding tags to address a failure.

ABI needs host-to-rendezvous connectivity, consistent host identity, DNS/time,
release-image access, and the installation network services required by the
selected platform. Host machine-network addresses, API/ingress VIPs, pod network,
and service network are different concepts. The machine network carries host
connectivity; the cluster network plugin establishes pod networking during
cluster formation. The external Ironic API is not the Kubernetes API.

The upstream
[ABI network configuration reference](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_an_on-premise_cluster_with_the_agent-based_installer/preparing-to-install-with-agent-based-installer)
describes `networkConfig`, rendezvous addressing, and release-specific network
requirements. Its examples are syntax references, not replacements for the
project's generated and reconciled physical inputs.

### Transition to installed-system networking

The ABI environment writes the selected RHCOS installation and transfers the
host network configuration needed by the installed system. NetworkManager
connection profiles are the operational representation of the initial host
network. CoreOS installer tooling supports copying those profiles from a live
environment; the selected Assisted Installer implementation controls the exact
invocation and transfer details. See
[CoreOS network-copy options](https://coreos.github.io/coreos-installer/cmd/install/)
and the upstream
[Assisted Installer operations source](https://github.com/openshift/assisted-installer/blob/master/src/ops/ops.go).
Those moving upstream sources do not establish the exact invocation in a pinned
release; retain the attempt's native logs when verifying that detail.

The persistent handoff is not a promise that every live kernel argument is
copied unchanged into the installed bootloader. Distinguish live networking,
installed NetworkManager profiles, installed Ignition configuration, and
installed kernel arguments. A MachineConfig kernel argument supplied with an
installation build affects installed OS configuration; it does not fix an
earlier IPA or ABI live-kernel network failure.

After reboot, verify the intended physical NIC/bond identity, node IP, route,
DNS and cluster API connectivity. Agent discovery before reboot proves only
the live environment worked. Initial installation completion requires native
installer success and the exact planned Kubernetes fleet Ready. The machine
configuration and cluster network components participate in initial convergence;
this document stops at that installation boundary.

### Directional connectivity matrix

```mermaid
flowchart LR
    A["Automation on execution host"] -->|"Control: HTTP API TCP 6385"| I["Ironic"]
    I -->|"Control: Redfish HTTPS"| B["BMC OOB address"]
    A -->|"Control: direct ABI Redfish HTTPS"| B
    B -->|"Data: ISO HTTP TCP 6180"| H["HTTPD"]
    P["Host CPU network: live IPA"] -->|"Data: rootfs TCP 6180"| H
    P -->|"Inventory and callback TCP 6385"| I
    G["Host CPU network: ABI agent"] -->|"Minimal rootfs TCP 6180"| H
    G -->|"Installation coordination TCP 8090"| R["Rendezvous Assisted Service"]
    G -->|"DNS, time, registry and initial cluster services"| X["Site and installation dependencies"]
```

| Source → destination | Protocol/port | Purpose, owner, and diagnostic boundary |
| --- | --- | --- |
| Operator workstation → provisioning execution host | SSH when used by the operator; site-selected endpoint | Access to the host where the integrated wrappers run locally; not a supported split-controller deployment by itself |
| Collection client → Ironic | HTTP TCP/6385 in this runtime | Authenticated API operations; local access does not prove host callback reachability |
| Ironic conductor → BMC | Redfish HTTPS, normally TCP/443 | Inspection/cleaning power and media control; scoped BMC credentials and CA policy |
| ABI boot driver → BMC | Redfish HTTPS, normally TCP/443 | Separate direct automatic boot and recorded-slot readback |
| BMC → HTTPD | HTTP TCP/6180 | Fetch ISO through the BMC network path; source is the BMC, not the host bond IP |
| Live IPA host → HTTPD | HTTP TCP/6180 | Fetch external rootfs/media required by the preprovisioning boot |
| Live IPA host → Ironic | HTTP TCP/6385 | Agent inspection/callback communication; endpoint must be reachable from the reviewed host address |
| Conductor → IPA | Agent-advertised endpoint; upstream IPA commonly uses TCP/9999 | Native agent communication when the selected operation requires it; not an instruction to expose 9999 on the bastion |
| Ironic/media preparation → customizer | Local provisioning-host TCP/8084 in this composition | Retrieve customized initramfs; not a public BMC/host service opening |
| ABI live host → HTTPD | TCP/6180 for minimal-mode external rootfs | Host networking must work independently of BMC media retrieval |
| ABI hosts → rendezvous | TCP/8090 for OpenShift 4.22 Assisted Service API | Installation registration/instructions; additional to normal OpenShift network requirements |
| Hosts/tooling → site DNS | UDP/TCP/53 as configured | Resolve cluster, registry and site names; use reviewed resolver addresses |
| Hosts → time service | Normally UDP/123, per site configuration | Clock synchronization for installation and certificate-dependent services |
| Tooling/live/installed hosts → registry or mirror | HTTPS, normally TCP/443 or configured mirror port | Release/container access; credentials and mirror trust are separate from network reachability |
| Installing/installed hosts and observer → cluster endpoints | Includes TCP/6443 and required machine-config/bootstrap services such as TCP/22623 | Platform/release network contract; this table is not the complete OpenShift firewall specification |

The inspection firewall contract permits selected BMC `/32` and host callback
`/32` sources to HTTPD, and selected callback `/32` sources to Ironic. Runtime
rules are operation-owned and source-restricted. Minimal ABI serving separately
requires host rootfs access. Inspect the sealed operation's rules rather than
opening both ports globally or assuming one phase's rules apply to another.

The reviewed ephemeral API URLs use HTTP on TCP/6385. API authentication and
source-restricted firewall rules control access; they do not encrypt transport
or provide TLS confidentiality. Redfish HTTPS to the BMC is a separate connection
with its own CA policy. Changing either transport is a runtime design change,
not a documentation-only repair.

Upstream IPA protocol details are described in
[IPA](https://docs.openstack.org/ironic/latest/admin/drivers/ipa.html);
the current [Redfish driver reference](https://docs.openstack.org/ironic/latest/admin/drivers/redfish.html)
explains hardware-management interfaces. The
[OpenShift 4.22 guide](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/installing_an_on-premise_cluster_with_the_agent-based_installer/preparing-to-install-with-agent-based-installer)
identifies rendezvous TCP/8090 and the broader installation prerequisites.

## Mapping components to runbook phases

These are lifecycle entry points, not authorization to execute commands. Resolve
the selected architecture/site/run/attempt through the runbook before any action.

| Runbook phase | Entry point and inputs | Components and hardware effects | Output and handoff criterion |
| --- | --- | --- | --- |
| 0–2: prerequisites, workbook, credentials | Controller preparation, canonical workbook import, credential onboarding | Tooling and separate vault/input setup; no Ironic node lifecycle | Usable execution environment, reviewed node/network intent and separate credentials |
| 3: generate | `generate`, `generate-ocp`; selected workbook/site policy | net-configurator renders switch/host/ABI inputs; no physical boot | Consistent physical identity and configuration inputs; generation is not inspection |
| 3A: optional DSX Air | `validate-air-fabric`, `validate-all`; reviewed simulation inputs | Simulated fabric/guests; does not qualify physical BMC/IPA lifecycle | Retained simulation evidence and restoration of physical generation context |
| 4: physical fabric | Reviewed switch/ZTP operation | Switch networking enables later host and provisioning paths | Required connectivity established; no inference of host inspection success |
| 5: inspection | `prepare-fleet-inspection`, `inspect-fleet`; explicit node set and separate authority | Customizer, Ironic, HTTPD, BMC, IPA; physical media/power operations | Inventory, reconciliation, cleanup and initial-install eligibility when all required checks pass |
| 6: optional cleaning | `prepare-fleet-wipe`, `wipe-fleet-disks`; inspected selection and sealed all-disk scope | Ironic native manual cleaning and IPA; destructive disk/optional NVRAM work | Terminal native outcome, safe cleanup, cleaning receipt/ledger disposition |
| 7: media build | `generate-ocp-iso`; eligible inspection, reviewed manifests and release | Tooling EE and ABI media builder; no physical boot | ISO and any matching rootfs, hashes, provenance, private installer state |
| 8: prepare and serve | `prepare-ocp-install` or `prepare-ocp-reinstall`, then `serve-ocp-iso` | Collection Ironic/HTTPD publisher; starts services but does not boot/enroll installation nodes | Verified publication, frozen serving handoff, owner/lock bound to attempt |
| 9a: boot preparation | `prepare-ocp-boot`; exact serving handoff and OEM/manual profile | Adapter seals physical intent; no hardware calls | Review of exact attempt, nodes, media and boot method |
| 9b: boot and monitor | `boot-ocp-nodes`; exact authority | Direct Dell Redfish or operator manual boot, ABI agents, rendezvous, installed nodes | Native completion plus exact fleet Ready, media ownership checks and service cleanup |
| 10: initial access | Recorded installer auth and selected cluster context | Client tools access installed API | Access to the intended cluster; credentials remain private |
| 11: replacement/retirement | Fresh attempt preparation, reviewed reset/retirement as appropriate | Separate node-side and runtime-side operations | Preserved prior outcome and verified owned cleanup; no implicit disk wipe or install success |

## Physical inspection in detail

### Preparation and boot

Preparation selects an explicit fleet, not every host visible in an output
directory. It binds node names, BMC addresses, CPU NIC/MAC identities, expected
physical attachments, root-device policy, release/media, limits, and per-node
callback networking. BMC credentials remain separate from the non-secret plan.

The fleet playbook validates exact run/node authority, reserves a fresh evidence
root, and prepares the runtime. The current fleet implementation isolates worker
execution and bounds concurrency. One-node `inspect_cluster.yml` remains a
focused diagnostic entry point with a different report shape; it is not the
fleet scheduler or its eligibility contract.

```mermaid
sequenceDiagram
    participant O as Authorized fleet execution
    participant I as Ironic API and conductor
    participant B as BMC
    participant H as HTTPD and customizer
    participant P as Host running IPA
    participant E as Evidence and reconciliation
    O->>I: Enroll exact node and inspect from manageable
    I->>H: Prepare release-matched node boot media
    I->>B: Attach virtual media and initiate boot
    B->>H: Fetch virtual-media image
    Note over P: Early NIC naming, bond and address precede rootfs
    P->>H: Retrieve live rootfs
    P->>I: Report in-band inventory and LLDP data
    I->>I: Inspection hooks persist inventory and Port data
    O->>I: Read inventory and ports after terminal inspect outcome
    O->>E: Reconcile identities and retain outcomes
    O->>I: Request owned media detach and power-off cleanup
    I->>B: Apply hardware cleanup
    O->>E: Record terminal cleanup and eligibility decision
```

For successful inspection, the relevant transition is from `manageable` through
inspection back to `manageable`, with valid inventory and no reported error.
An accepted request or a temporary `inspecting` state is not the final result.
Upstream
[agent inspection](https://docs.openstack.org/ironic/latest/admin/inspection/index.html)
uses a booted ramdisk to obtain in-band information. This integrated agent
inspection must not be confused with the older separate `ironic-inspector`
service simply because a configuration option retains an inspector-related name.

### Inventory versus reconciliation

| Observation | What the project checks | What it does not establish by itself |
| --- | --- | --- |
| BMC/Redfish hardware data | Reachability and supported management/storage observations | OS-visible device names and actual live-host callback connectivity |
| IPA disks | OS-visible disk identity and compatibility with reviewed root-device policy | That the first enumerated disk is safe to install or that all storage policies passed |
| IPA physical interfaces | Physical MAC and PCI-backed identity | That generated aliases happen to match kernel names without reconciliation |
| LLDP and Ironic Ports | Observed switch/port attachment and persisted `local_link_connection` | Switch configuration correctness, end-to-end forwarding, or application performance |
| Aggregate run outcome | Execution, inventory, Wire Map, host policy and cleanup requirements | Initial-install eligibility unless the actual eligibility contract is satisfied |

The physical LLDP hook addresses attribution to real physical interfaces rather
than assigning a bond's observation indiscriminately to its members. The fleet
adapter compares CPU aliases/MACs strictly and resolves other expected physical
links through unique observed MAC/PCI identity. Some discovered interfaces are
validated only as hardware attachments; this does not configure them for use.

Root-device hints express desired installation identity, not an enumeration
index. The integrated matcher deliberately supports a narrower exact-identity
contract than every possible upstream IPA matcher expression. The reviewed fleet
documentation describes literal by-path matching and rejects ambiguous matches.
Storage-policy checks are conditional on reviewed per-node policy; discovery of
a controller is not proof of RAID health or policy compliance.

### Inspection completion and cleanup

Persist reports before teardown. The lifecycle detaches owned media, verifies
boot-override conditions, requests power-off through the supported Ironic path,
and observes the BMC terminal state. Removing virtual media alone leaves a
RAM-resident IPA environment able to continue running and retrying callbacks.

The runtime is removed only under the applicable lifecycle/ownership checks.
Fleet recovery has its own settled-worker and terminal-node requirements; it
does not forcibly cancel an active inspection to make teardown convenient.
Synthetic execution can validate orchestration but always remains ineligible
for physical ABI installation. Initial-install inspection eligibility also must
not be inferred from a separate maintenance-purpose readiness result.

## Optional native cleaning in detail

The active fleet executor enrolls stock `idrac` or `redfish` hardware types with
`deploy_interface: direct` and `network_interface: noop`, using the sealed native
profile and validating its interfaces against the running API. The collection
also retains an opt-in `ironic_deploy_native_disk_clean` extension registering
`rhvp-native-clean-redfish` and `rhvp-native-disk-clean`. That option defaults to
false and is not enabled by the reviewed integrated workflows. Those custom
identities belong to the retired installation-volume composition and retained
validation/result code, not the current all-native-eligible-disk executor.
Do not enable the extension to make current stock-interface evidence conform to
an older validator. The pinned source map below links both the active
[profile definition](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/filter/fleet_native_disk_clean_plan.py)
and [retained result validator](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/filter/fleet_native_disk_clean_result.py).

Cleaning is a separate destructive operation with its own preparation and
authorization. The current baseline uses standard Ironic **manual cleaning**:
`deploy.clean_uefi_nvram` followed by `deploy.erase_devices_metadata`, unless
the prepared policy omits the first step. Manual here describes explicit
submission of clean steps, not hand execution on the node. Ironic also supports
automated cleaning around provision-state transitions; the fleet executor sets
`automated_clean: false` and submits the reviewed manual operation.

The scope is **all native eligible disks and partitions on the selected hosts**,
including data disks. Inspection disk identities are review information; they
do not filter cleaning to the intended OpenShift installation volume. Native IPA
device safeguards still apply. UEFI NVRAM cleaning addresses boot entries, not a
BIOS configuration reset. Metadata erasure is not a claim of secure sanitization
or full data overwrite. See upstream
[cleaning modes and steps](https://docs.openstack.org/ironic/latest/admin/cleaning.html).

```mermaid
sequenceDiagram
    participant O as Reviewed cleaning execution
    participant I as Ironic conductor
    participant B as BMC
    participant P as IPA on selected host
    participant E as Cleaning evidence and ledger
    O->>I: Validate native driver interfaces and enroll exact node
    O->>I: Submit one manual-clean request with sealed ordered steps
    I->>B: Execute required out-of-band work and boot IPA as needed
    P->>I: Native agent lookup and progress
    I->>P: Dispatch native in-band metadata-cleaning work
    P->>I: Return clean-step outcome
    I->>I: Complete native state transition
    O->>E: Persist terminal native outcome
    O->>I: Apply permitted terminal media and power cleanup
    O->>E: Record cleanup and aggregate receipt
```

The conductor/IPA split matters: out-of-band steps use hardware management;
in-band steps execute in the booted host. Native Ironic/IPA owns agent lookup,
TLS, hardware-manager dispatch, eligible-device handling and cleaning
continuation. Project extensions bind profiles, progress/deadlines and reviewed
scope; they do not replace native cleaning with a private disk-erasure protocol.

An HTTP 202 response proves request acceptance. Native success additionally
requires return to `manageable`, no remaining clean step, no error and no
maintenance condition. Cleanup then verifies Off/media conditions. An uncertain
submission or still-running step is unresolved; the wrapper must not silently
resubmit or power off a potentially active operation.

The cleaning ledger blocks installation preparation after unresolved or failed
cleaning until the supported terminal disposition requirements are satisfied.
Recording a disposition does not turn failed erasure into successful erasure.
Transport-level retries inside a bounded operation are separate from replaying
the operation; a fresh prepared run is needed when the reviewed scope changes.

## ABI build, serving, boot, and installation

### From inspected identity to installation media

`generate-ocp-iso` consumes successful eligible initial-install inspection,
exact initial membership, reviewed root-device and interface identities, and
release/tooling provenance. Working copies isolate the installer from original
evidence. The builder creates the ABI ISO and optional external rootfs, records
hashes/sizes and retains private installer assets. Optional reviewed installation
manifests are bound into this build; their presence is not API admission proof.

ABI software installs OpenShift/RHCOS to the selected disks. The integrated
installation path does not ask the generic Ironic `direct` deploy interface to
write the OpenShift OS image. The cleaning profile's use of `direct`, the older
reference composition's `ramdisk` deploy, and direct Redfish ABI boot are three
different concepts.

### Serving is a separate handoff

`prepare-ocp-install` binds the inspected fleet, built media and fresh attempt.
`prepare-ocp-reinstall` prepares a fresh repeat attempt with an existing reviewed
build. Neither performs node boot. `serve-ocp-iso` starts the owned Ironic/HTTPD
runtime, publishes only the sealed boot artifacts, verifies their HTTP content
and writes a serving receipt. It does not enroll installation nodes, power them,
or submit cleaning.

The Ironic publisher can use a driver-specific publishing context without
creating a persistent installation-node lifecycle. The native publisher and
HTTPD are useful even when the next physical boot is direct Redfish. A successful
streaming download from the bastion verifies published bytes/length from that
vantage point; it does not establish BMC-to-bastion access or host rootfs access.

### Boot ownership and installation coordination

```mermaid
sequenceDiagram
    participant O as Authorized ABI driver
    participant H as Ironic publisher and HTTPD
    participant B as Dell BMC
    participant A as ABI live agents
    participant R as Rendezvous Assisted services
    participant K as Installed cluster
    O->>H: Adopt verified serving owner and sealed artifact identities
    O->>B: Direct Redfish insert into reviewed empty media slot
    O->>B: Set one-time UEFI media boot and power on
    B->>H: Fetch ISO
    A->>H: Fetch external rootfs if minimal mode
    A->>R: Register host identity, inventory and validation
    R->>A: Coordinate disk installation and bootstrap
    A->>K: Reboot into installed RHCOS and join initial cluster
    O->>K: Observe native completion and exact fleet Ready
    O->>B: Eject exact owned media URI and verify empty
    O->>H: Archive complete logs and remove owned runtime
```

`prepare-ocp-boot` binds the serving handoff and supported boot profile.
`boot-ocp-nodes` revalidates exact authority. In automatic mode,
`abi_install_driver/tasks/boot.yml` performs direct Dell Redfish requests,
requires the supported profile and expected initial power state, records the
selected media slot, and uses one-time boot. Those operations do not traverse an
Ironic node's `manageable → available → active` provisioning sequence.

In manual mode, an explicit attestation records the operator's media/boot handoff.
The automation does not verify BMC boot acceptance or claim ownership of the
operator's media. The same installation/fleet observations remain required.
Manual attestation is evidence of operator confirmation, not proof that a host
actually booted the correct ISO.

All ABI hosts run the OpenShift installation agent; the rendezvous host also
coordinates discovery/bootstrap. Agent inventory and validation here are distinct
from the earlier IPA inspection. An already eligible hardware inspection does
not bypass ABI's installation checks. The upstream
[agent services map](https://github.com/openshift/installer/blob/main/docs/user/agent/agent-services.md)
identifies the agent, Assisted Service/database, registration, host-configuration,
and installation-start services; exact service composition follows the selected
OpenShift release.

The rendezvous host performs bootstrap duties while other hosts advance, so
Kubernetes node creation/Ready timestamps need not follow inventory ordering.
Use installer status and exact fleet observations rather than node age to infer
progress. The pinned lifecycle documentation records one seven-node sequence;
its observed timings are not timeout defaults or universal ordering guarantees.

### Completion means installation plus cleanup

The driver requires native bootstrap/installation completion and the exact
planned Kubernetes fleet Ready before successful completion cleanup. In automatic
mode it ejects the recorded owned media slots and verifies empty readback.
It archives complete private Ironic/HTTPD output with a byte-count/hash manifest
before removing owned services, volume, secrets, runtime firewall rules and lock.
Failure to capture the required complete logs blocks successful teardown.

In manual mode the operator retains media responsibility; the record explicitly
preserves unverified/operator-owned media status. Shared service cleanup still
uses its ownership contract. Successful service removal does not authorize
ejecting unrelated media or powering off newly installed cluster nodes.

Failed/interrupted attempts can retain runtime for diagnosis and supported
recovery. A successful automatic installation with verified completion cleanup
does not need an additional retirement step.

## State, evidence, ownership, and recovery

### Independent state models

| State model | Typical values or observations | Interpretation boundary |
| --- | --- | --- |
| Ironic provision state | `enroll`, `manageable`, `inspecting`, `cleaning`, `clean wait`, failure states; `active` in the reference provisioning path | Backend operation progress, not cluster installation status |
| Physical power/media | BMC `PowerState`, boot override, exact media URI and inserted/image fields | Hardware readback, separate from requested state or OS health |
| Project preparation | Run/attempt IDs, plan fingerprints, source/media bindings | Recorded reviewed intent; not execution authority by itself |
| Runtime ownership | Concrete container IDs, volume/secret identities, lock and claims | Which operation may adopt or remove resources |
| ABI progress | Agent validation, bootstrap complete, installation complete | Installer observation, separate from exact node readiness |
| Initial fleet readiness | Expected node identities and Ready observations | Fleet acceptance gate, separate from service/media cleanup |
| Cleanup/retirement | Complete, retained, incomplete, retired as defined by each receipt | Specific postconditions, not retroactive success of inspection/cleaning/install |

```mermaid
flowchart TD
    P["Sealed plan: reviewed intent"] --> S["Serving receipt: frozen handoff"]
    S --> B["Boot runtime record: updated outcome"]
    B --> N["Native installer completion"]
    N --> F["Exact planned fleet Ready"]
    F --> C["Owned media and runtime cleanup"]
    B -->|"Failure or interruption"| R["Retained runtime and evidence"]
    R --> O["Authorized observation or bounded recovery"]
    R --> T["Separate runtime retirement"]
    T --> E["Cleanup receipt; original installation outcome preserved"]
```

The upstream [Ironic state machine](https://docs.openstack.org/ironic/latest/user/states.html)
explains lifecycle transitions and waiting states. In this project, never collapse
the table above into a single "provisioned" flag. Ironic `active`, a mounted ISO,
an accepted power request, a running agent and an installed Ready node represent
different milestones.

### Evidence locations and interpretation

Paths below are relative to `output/<arch>/<site>/` unless stated otherwise.
Resolve selected context and recorded references; do not select a run by newest
directory modification time.

| Evidence | Location or owner | Use |
| --- | --- | --- |
| Fleet preparation | `ocp/inspection/fleet/<run>/` | Plan, NMState, early-network identities, callback routes, prepared bindings |
| Inspection results | `reports/inspection/<run>/` | Run index/summary/runtime, per-node inventory/raw Ports, reconciliation and eligibility where produced |
| Cleaning preparation/results | `ocp/wipe/fleet/<wipe-run>/`, `reports/wipe/<wipe-run>/` | Reviewed all-disk scope, native outcomes, terminal cleanup and aggregate receipt |
| Media build | `ocp-iso/<inspection-run>/` and recorded build references | Original/working installer inputs, artifact provenance and private auth; retain the whole build workspace |
| Installation preparation | `ocp/install/fleet/<inspection-run>/`, with `attempts/<attempt>/` for repeats | Plan, review and selected-attempt reference |
| Installation reports | `reports/installation/<inspection-run>/`, with `attempts/<attempt>/` for repeats | Serving handoff, boot record, status snapshots, installer and fleet evidence |
| Serving handoff | `serving/attempt-*/runtime.yaml` beneath selected installation report | Frozen evidence of verified publication and owner transfer |
| Boot outcome | `boot/runtime.yaml` beneath selected installation report | Post-boot result, cleanup status and retained-runtime state |
| Completion evidence | `boot/fleet-ready.json`, node snapshot, native completion logs and installer observations when produced | Exact fleet and native installation result |
| Complete service output | Operation-specific `service-logs/` archives; ABI uses `boot/service-logs/capture-*/` | Private full logs and integrity manifest, distinct from bounded/redacted diagnostic snapshots |

The serving receipt can correctly retain `status: SERVING` and
`runtime_retained: true` after a successful installation removed the services.
It records the earlier handoff. Read the later boot outcome and cleanup evidence
for post-installation state. A missing runtime lock alone is not cleanup proof.

Inventory/Port reports are selected to exclude credentials but reveal hardware
identity and site topology. Raw logs can contain more sensitive information.
Installer `auth/` contains cluster credentials. A non-secret plan or a sanitized
snapshot does not make the surrounding evidence tree safe to publish wholesale.

### Recovery operations have different authority

| Operation | What it may establish/do | What it must not imply |
| --- | --- | --- |
| `resume-ocp-install` | Observe the selected existing attempt and perform permitted completion cleanup | Repeating node boot or choosing new nodes/media |
| `continue-ocp-install` | Return to an interrupted manual-media handoff | Automatic proof of insertion, boot, or operator media ejection |
| Fleet inspection recovery | Verify worker settlement/ownership, clean up terminal nodes and shared runtime | Replay inspection, manufacture missing inventory, or create eligibility from cleanup |
| Node reset | Separately reviewed node-side power/media operation | Disk cleaning or runtime retirement |
| `prepare-ocp-retirement` / `retire-ocp-runtime` | Archive and remove exactly owned bastion resources, retaining original outcomes | Node power change, media ejection, Ironic node draining, disk wipe, or install success |
| Fresh repeat installation preparation | New attempt identity and reviewed handoff using an eligible existing build | Overwriting previous attempts or bypassing unresolved cleaning/runtime ownership |

Do not delete locks, claims, preparation files, or old evidence to force a new
attempt. A request to retire services does not authorize changing node state.
Use the pinned
[retirement contract](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/abi-runtime-retirement.md)
and [fleet recovery contract](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/fleet-inspection-design.md).

## Troubleshooting by failing boundary

Capture selected run/attempt identity, first failing timestamp, source revisions,
sealed image/artifact hashes and current ownership before attempting recovery.
Preserve complete private evidence before any cleanup that would remove it.

| Symptom | Inspect first | Interpretation and next diagnostic boundary |
| --- | --- | --- |
| Ironic API unavailable | Recorded Podman service state, Ironic log, listener/bind address, API credentials | API/runtime failure; no basis yet to blame host NICs or IPA |
| BMC authentication or TLS failure | Exact BMC/system identity, credential mapping and CA policy, redacted Redfish result | Distinguish credential, trust, and transport errors; do not broaden trust policy as a generic repair |
| No suitable virtual-media device | Exact driver/boot profile, discovered BMC media collection/members and slot state | Supported slot/profile and existing media ownership matter; boot authority is not permission to eject foreign media |
| ISO published locally, no BMC fetch | Published URL, BMC-side routing/firewall path, HTTPD requests | Bastion self-download proves bytes, not BMC path reachability |
| BMC fetched ISO, no host rootfs request | Host console/boot selection, effective kargs, CPU NIC identity, bond/link/address/route | Separate firmware boot from early kernel networking; absence of request does not identify one specific cause |
| Rootfs downloads, no IPA inventory | IPA/service console, callback URL, host-to-6385 path, auth/protocol errors | Rootfs success proves only an earlier data path; check agent startup and communication separately |
| Inventory present, Wire Map mismatch | Raw inventory/Ports, MAC/PCI correlation, parsed LLDP and hook diagnostics | Collection success and physical reconciliation are different outcomes |
| Root-device hint fails | Observed disk identities and exact matcher policy, storage observations | Never select the first disk as an automatic fallback |
| Cleaning accepted but stalled | Native provision/target state, clean step, maintenance/last error, IPA/Ironic logs | HTTP acceptance is not terminal success; uncertain operations must not be replayed blindly |
| IPA retries after inspection ends | BMC power/media readback and cleanup artifact, retained runtime | Ejection alone does not stop a RAM-resident host; assess terminal cleanup |
| ABI host fails to register | ABI live host networking, host identity, rendezvous address/TCP8090, agent logs | IPA inspection success does not prove ABI networking or registration |
| ABI validation or image access fails | Native validation result, DNS/time, registry reachability/auth/trust and selected release | Reachable rendezvous is only one prerequisite; do not disable validation to force installation |
| Host disappears after disk install/reboot | Console, boot order, installed NetworkManager profiles, route/DNS and API path | Live success does not establish persistent network transfer or correct disk boot |
| Some nodes Ready, installation incomplete | Native bootstrap/install observations and exact fleet-ready result | Node presence/age or a subset Ready is not the complete acceptance gate |
| Serving receipt says runtime retained after success | Later `boot/runtime.yaml`, media readback, service archive and resource cleanup | Frozen handoff may be correct; verify final outcome before attempting retirement |
| New attempt blocked by retained ownership | Original runtime/boot/cleaning receipts, concrete resource IDs and claims | Resolve the recorded owner through supported recovery/retirement; do not remove locks to bypass it |

This table is diagnostic guidance, not an alternate execution runbook. A local
static check, successful HTTP HEAD, accepted Redfish request, or isolated unit
test covers its own boundary. None alone qualifies the full physical lifecycle.

## Qualification and implementation boundaries

The pinned collection documentation records a seven-node physical fleet
inspection with reconciliation/eligibility and a seven-node minimal-media ABI
installation with verified completion cleanup. These are historical exercised
configurations, not evidence that every site, OEM, media mode, storage policy or
current running deployment is qualified.

The implemented automatic ABI boot driver accepts the Dell one-time virtual-media
profile. Native cleaning separately defines Dell and generic Redfish profiles
and validates the selected native interfaces against the running Ironic API.
That broader cleaning schema is not generic Redfish automatic ABI boot support,
nor physical qualification of all vendors. OEM selection in the current consumer
is fleet/cluster-scoped; per-node OEM selection requires additional work.

The existing optional Air validation covers simulated fabric/guest behavior.
It does not exercise real iDRAC firmware, physical media slots, actual PCI/disk
inventory, or the complete physical inspection/cleaning/boot path. Full OpenShift
installation in Air remains a separately planned capability in this checkout.

The current RTX PRO `2-8-5-200` architecture and intended HGX B300 dual-plane
`2-8-9-800` architecture share these lifecycle concepts. These are the checkout's
canonical architecture identifiers for input paths and context; this reference
does not define `2-5-8-200` as an alias. Their NIC identities, boot hardware, installation network paths,
root-device policies and OEM contracts require their own reviewed inputs and
qualification. An architecture migration must preserve the separation between
observed hardware evidence and desired network/install intent. This reference
does not declare the newer architecture qualified or provide post-installation
network configuration.

## Implementation source map

### Consumer: net-configurator

| Source | Responsibility |
| --- | --- |
| [Makefile](../Makefile) | Public entry points and context-driven operation selection |
| [Inventory/manifests generator](../scripts/generate-ocp-inventory.py) | Physical identity, inspection networking and initial ABI host configuration |
| [Fleet inspection preparation](../scripts/prepare-fleet-inspection.py) | Reviewable selected fleet, generated network inputs and sealed inspection handoff |
| [Physical inspection validation](../scripts/validate-physical-inspection.py) | Inspection evidence/eligibility binding |
| [Fleet wipe preparation](../scripts/prepare-fleet-wipe.py) | Native all-disk cleaning scope and sealed OEM/step policy |
| [Cleaning ledger](../scripts/fleet-cleaning-state.py) | Blocks/dispositions connecting cleaning outcomes to installation preparation |
| [ABI build adapter](../scripts/build-abi-media.py) | Eligible inspection inputs, build isolation, media and installer provenance |
| [Installation preparation](../scripts/prepare-abi-install.py) | Attempt identity, publication/boot handoff and review |
| [ABI handoff validation](../scripts/validate-abi-handoff.py) | Recorded handoff verification |
| [Runtime retirement preparation](../scripts/prepare-abi-retirement.py) | Exact retained owner and sealed retirement intent |
| [Air setup](../scripts/air-setup.py), [shared Air loader](../scripts/airlib/env.py), [inspection preflight](../playbooks/prepare-inspection-preflight.yml), and [ABI credential adapter](../playbooks/_abi-install-credentials.yml) | Baseline shared-vault loading, release preflight and selected-node BMC credential adaptation; centralized onboarding is deferred |
| [ABI media policy](../scripts/abi-media-settings.py), [HTTPD policy](../scripts/ironic-httpd-settings.py), and [Redfish policy](../scripts/ironic-redfish-settings.py) | Validate site policy and bind the appropriate operation; manual selection retains full ISO content |
| [Cluster access shell helper](../scripts/oc-ee.sh) and [implementation](../scripts/oc-ee.py) | Select the completed installation and its private kubeconfig, validate identity and invoke the recorded EE |
| [Inspection preflight](INSPECTION_PREFLIGHT.md) | Detailed operator prerequisites, physical reconciliation and cleaning references |
| [ABI installation](ABI_INSTALLATION.md) | Consumer preparation, serving, boot, repeat/resume and evidence details |

### Collection: pinned reusable implementation

All links in this table refer to collection revision
`e7f0e8628f277551bf3b89103a829192f998b83c`.

| Source | Responsibility |
| --- | --- |
| [Collection README](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/README.md) | Current role catalog and integrated/reference path distinctions |
| [Image resolver](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ironic_image_resolve) | Release component resolution through selected tooling |
| [Preprovisioning media](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ironic_preprovisioning_media) | Download/checksum, customizer, registry secret and early networking |
| [Ironic deployment](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ironic_deploy) | Ironic/HTTPD runtime, hooks, extensions, tuning and firewall inputs |
| [Fleet inspection playbook](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/playbooks/inspect_fleet.yml) | Physical inspection authorization and isolated-worker orchestration |
| [Fleet inspection design](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/fleet-inspection-design.md) | Inventory/reconciliation, eligibility, historical qualification and recovery contract |
| [Native cleaning driver](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/fleet_native_disk_clean_driver) | Native interface validation, enrollment, clean submission/observation and cleanup |
| [Cleaning design](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/fleet-install-disk-reset-design.md) | Destructive scope, profiles, steps, outcome and terminal cleanup |
| [ABI media builder](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ocp_agent_iso_build) | Manifest staging and verified media variants |
| [ABI serving runtime](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/playbooks/_abi_iso_runtime.yml) | Artifact verification, publisher and frozen serving handoff |
| [ABI installation driver](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/abi_install_driver) | Adoption, direct Redfish/manual boot, installer observation, fleet readiness and owned cleanup |
| [Installation lifecycle](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/docs/abi-installation-lifecycle.md) | Completion contract, frozen versus updated records, historical formation observations |
| [Runtime retirement](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/abi_runtime_retirement) | Independent owner-verified runtime removal and archived evidence |
| [Discovery reference](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/playbooks/discovery.yml) and [resource enrollment](https://github.com/heatmiser/rhvp.baremetal_ocp/tree/e7f0e8628f277551bf3b89103a829192f998b83c/roles/baremetal_host_enroll) | Optional BMO/BMH/NMStateConfig composition; external controller prerequisites remain |
| [Standalone provisioning reference](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/playbooks/provision_cluster.yml) | Older direct-Ironic composition; separate from integrated fleet guarantees |
| [Inspection coordinator action plugin](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/action/fleet_inspection_coordinator.py) | Controller-local isolated-worker scheduling and physical execution gate |
| [Cleaning coordinator action plugin](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/action/fleet_native_disk_clean_coordinator.py) and [shared scheduler](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/module_utils/fleet_native_disk_clean_scheduler.py) | Controller-local bounded independent worker lifecycles |
| [Installer monitor action plugin](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/action/abi_install_monitor.py) and [supervisor utilities](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/module_utils/abi_install_monitor.py) | Local EE waiters, fleet checks, owned waiter cleanup and safe progress reporting |
| [Media verification module](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/modules/abi_media_verify.py) and [shared verifier](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/module_utils/abi_media.py) | Module execution-host tooling and directly reusable verifier; cached utility containers and host `lsinitrd` provenance |
| [Native profile definition](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/plugins/filter/fleet_native_disk_clean_plan.py), [deployment defaults](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ironic_deploy/defaults/main.yml), and [retained extension preparation](https://github.com/heatmiser/rhvp.baremetal_ocp/blob/e7f0e8628f277551bf3b89103a829192f998b83c/roles/ironic_deploy/tasks/prepare_native_disk_clean.yml) | Current stock interfaces distinguished from the disabled opt-in custom cleaning extension |

### EE definitions: pinned source snapshot

These links refer to ee-builds revision
`16cf0679db2b4f2eb96a00fc2d120af3f725d2a8`. They describe build inputs; an
installation's actual consumed EE is identified by its recorded image digest.

| Source | Responsibility |
| --- | --- |
| [OCP 4.22 EE definition](https://github.com/heatmiser/ee-builds/blob/16cf0679db2b4f2eb96a00fc2d120af3f725d2a8/dcm-ocp-ee-4.22/execution-environment.yml) | Layer release-specific native client/installer tools onto the base EE using checksum-checked archives |
| [Base EE definition](https://github.com/heatmiser/ee-builds/blob/16cf0679db2b4f2eb96a00fc2d120af3f725d2a8/dcm-base-ee/execution-environment.yml) | Common dependencies and utilities, including media tooling |
| [OCP build/release helper](https://github.com/heatmiser/ee-builds/blob/16cf0679db2b4f2eb96a00fc2d120af3f725d2a8/.github/scripts/ocp_ee.py) | Selected-release staging, native tool checks and image build/publication implementation; source alone does not prove a particular digest's build lineage |

Use source and operation-specific receipts together. Code describes supported
behavior at a revision; retained physical evidence establishes what happened for
one selected run and installation attempt.
