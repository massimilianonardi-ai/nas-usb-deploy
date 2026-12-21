# NAS Services deployment

Use native Ubuntu Podman on the dedicated NAS VM. The setup publishes the native service ports for direct client access and is intended as the operational deployment path, not a loopback-only diagnostic tool. The current OCI and storage integration still require physical acceptance. Do not remove existing native services. The operator selects an existing host directory for the NAS data bind; use a disposable directory until storage readiness and identity handling are validated for real NAS data.

### Interactive setup

On a clean Ubuntu VM with Podman installed, first obtain the [local checkout](../README.md#local-checkout), then run the [install](install) script from the checkout root. No new OCI build is needed.

```sh
./nas-services/install
```

Review the local script and its sibling nas-services.service before running it; invoking sh nas-services/install is equivalent. Streaming the script from the network is not a supported deployment path. It requires an interactive terminal and sudo access, accepts no arguments, and uses the exact published Build 6 digest. It asks for the existing absolute host NAS directory (default /srv/nas), checks the source mount propagation, and asks whether to install the optional systemd unit (default no), pulls the private OCI (prompts for registry login if necessary), creates the container with native ports published on all host interfaces and the selected directory recursively bound to /srv/nas with rw,rbind,rslave, inherits the host timezone with --tz=local and starts through host systemd. It then asks for the administrator username, creates the account with sudo membership and immediately invokes passwd interactively inside the container. No password is stored in the script or passed as a command argument. The only optional installed NAS Services-specific host file is the systemd unit, read from the same local directory as the installer; the unit starts the existing container and enables boot startup. If not selected, no permanent unit is installed.

The script refuses existing containers or service files and exits on a failed operation with a numbered diagnostic. It does not roll back partial creation or delete any state; inspect and recover manually before retrying. It does not install Podman, create host users, change AppArmor globally, mount physical disks, change host mount propagation, create or change ownership or permissions of host directories, or set Samba passwords. The selected host directory must exist and its containing mount must be shared or slave. The script rejects the host root and paths containing a colon. An invalid source stops setup before container creation. The script remains external to the image and does not trigger an OCI rebuild. It derives from the former nas-services/setup script; installation behavior is preserved apart from reading the local systemd unit instead of downloading it. The checkout must contain the unit if automatic startup is selected. The OCI source and build workflow live in [nas-services](https://github.com/massimilianonardi-ai/nas-services).

### Manual alternative

Authenticate to private GHCR using an authorized account and a classic PAT restricted to read:packages. Enter the token at the prompt.

```sh
sudo podman login --username massimilianonardi-ai ghcr.io
```

Set the exact image reference from the successful workflow summary and replace DIGEST with its actual value. Create the container once using standard Podman commands:

```sh
image=ghcr.io/massimilianonardi-ai/nas-services@sha256:DIGEST
sudo podman pull "$image"

# Choose an existing absolute host directory; inspect its mount first.
nas_dir=/srv/nas
sudo findmnt -o TARGET,PROPAGATION -T "$nas_dir"

sudo podman create \
    --name nas-services \
    --hostname nas-services \
    --pull=never \
    --systemd=always \
    --stop-timeout=120 \
    --cap-add=SYS_ADMIN \
    --security-opt apparmor=unconfined \
    --network=bridge \
    --tz=local \
    --volume "$nas_dir:/srv/nas:rw,rbind,rslave" \
    -p 9090:9090 \
    -p 10000:10000 \
    -p 445:445 \
    "$image"
```

There is no host software installer, image filesystem extraction or additional installed host policy. The operator approved disabling AppArmor only for this container. AppArmor on the host and other containers remains unchanged. Podman retains its default seccomp policy and other default namespace/device restrictions. No privileged mode, SYS_TIME, AUDIT_CONTROL, direct disk-device passthrough or host systemd socket is requested. Only the selected host directory is bound to /srv/nas. The rbind option includes existing nested mounts; rslave allows host-to-container recursive mount propagation without reverse propagation, subject to the source mount configuration. The bind is read-write, subject to the host filesystem's actual mount flags and permissions. Never make a read-only disk writable or relax inaccessible bare mount directories to fix client access. Mount propagation is not a guarantee of fail-closed missing-media behavior; validate that separately. Rootful SYS_ADMIN and absence of AppArmor confinement materially reduce isolation from the host; use only for trusted workloads on the dedicated VM. The host ports match the native container ports (9090, 10000 and 445) and are published on all host interfaces. These ports must be free on the host. Access is direct from clients with network connectivity to the VM; no SSH tunnel is required. Restrict access to trusted LAN/VLAN clients using the existing network and firewall policy; do not expose these administrative and SMB ports to the Internet. The setup does not modify firewall rules or configure Internet port forwarding.

### Start without installing any host files

Start the existing container through the host systemd manager, not directly from a login shell. This avoids inheriting the operator's loginuid, which prevented Cockpit PAM session creation in the previous trial.

```sh
sudo systemd-run \
    --unit=nas-services-start \
    --property=Type=oneshot \
    --property=KillMode=process \
    --wait --collect \
    /usr/bin/podman start nas-services
```

This creates a transient unit, not an installed service. The container stays running after the start command exits. Use the same command after stopping the container. This method does not configure automatic startup at VM boot.

### Optional automatic startup

For persistent host lifecycle management only, the repository provides [nas-services.service](nas-services.service). It is not embedded in the OCI and no host-side software installer is used. If wanted, install the unit from the local checkout as /etc/systemd/system/nas-services.service (without overwriting an existing unit). If the container is running from the transient start above, first stop it with sudo podman stop nas-services. Then:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now nas-services.service
```

The service starts the existing container with its stored bind mount configuration; it does not create or recreate it. The selected source must remain available and propagation-compatible when the service starts. The unit is ordered after nas-usb.service when both participate in a transaction, and therefore stops before it during coordinated shutdown. No additional host mount unit, implicit NAS-USB startup or independent stop propagation is installed. Existing previously installed units are not changed by git pull. The container writable layer retains accounts, configuration, certificates and jobs across stop/start and VM reboot, but not container removal or image replacement. No state migration or upgrade mechanism is implemented. Quadlet and explicit production state volumes remain future work.

## Initial access

If you used the interactive setup, your administrator already exists. For the manual alternative, create a unique administrative account inside the container after startup. Enter the password interactively.

```sh
sudo podman exec -it nas-services useradd -m -s /bin/bash -G sudo nastest
sudo podman exec -it nas-services passwd nastest
```

From a trusted client on the LAN, connect directly using the NAS host DNS name or IP address (replace NAS-host):

```text
Cockpit: https://NAS-host:9090
Webmin:  https://NAS-host:10000
SMB:     smb://NAS-host/share
```

Verify the instance certificate before web login with the container account. Enable Administrative access in Cockpit before using File Sharing. Webmin is retained for File Manager, not general host administration. SMB uses the native TCP port 445. Create shares explicitly and provision Samba credentials for the relevant container users; the setup does not create shares or SMB passwords. Until the storage integration is validated, use synthetic files only. A firewall or VLAN policy can restrict reachability without changing the container port mapping.

## Operation

Without the optional host service:

```sh
sudo podman ps
sudo podman exec nas-services systemctl --failed
sudo podman stop nas-services
```

Restart using the transient systemd-run start command above. With the optional installed service:

```sh
sudo systemctl status nas-services.service
sudo journalctl -u nas-services.service -b
sudo systemctl restart nas-services.service
sudo systemctl stop nas-services.service
sudo systemctl start nas-services.service
```

These are manual operator diagnostics, not automated tests. Stop or disable the service without removing the container to preserve state. To deliberately destroy the trial after preserving any desired data, stop it (disable and stop the optional service if installed) and run sudo podman rm nas-services. If the optional service was installed, remove only /etc/systemd/system/nas-services.service and run sudo systemctl daemon-reload. Removing the container deletes its writable layer, including accounts, settings, certificates, jobs and synthetic files. Never store real NAS data there.

## Pending physical acceptance

The previous candidate passed operator-assisted systemd startup, web authentication, user sessions, hostname/time queries and basic plugin UI checks with the tested runtime policy. On 2026-12-21 the operator reported successful deployment with the optional systemd service and both web interfaces working on the VM. The username prompt was subsequently moved next to password setup; this interaction change has not yet been rerun on the VM. The earlier unconfined probe verified boot and HTTPS only; full GUI validation used a custom mount-permissive profile. Actual authenticated SMB I/O, Scheduler execution, Webmin File Manager, persistence across stop/start and boot, volume/identity mapping, fail-closed missing-media behavior, mount propagation and shutdown coordination must be verified before attaching real NAS storage and declaring production acceptance. LAN service publication and the configurable NAS directory bind are explicitly requested, but are not evidence that these checks have passed. The new bind has not yet been validated on the VM. Existing containers must not be deleted or recreated without preserving their configuration; install remains for a new instance. No NAS-USB product changes are part of this deployment.
