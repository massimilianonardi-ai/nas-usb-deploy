# NAS Services deployment

Use native Ubuntu Podman on the dedicated NAS VM. The setup publishes the native service ports for direct client access and is intended as the operational deployment path, not a loopback-only diagnostic tool. The current OCI and storage integration still require physical acceptance. Do not remove existing native services. The operator selects an existing host directory for the NAS data bind; use a disposable directory until storage readiness and identity handling are validated for real NAS data.

### Interactive setup

On a clean Ubuntu VM with Podman installed, first obtain the [local checkout](../README.md#local-checkout), then run the [install](install) script from the checkout root. No new OCI build is needed.

```sh
./nas-services/install
```

Review the local script and its sibling nas-services.service before running it; invoking sh nas-services/install is equivalent. Streaming the script from the network is not a supported deployment path. It requires an interactive terminal and sudo access, accepts no arguments, and uses the exact published Build 6 digest. It asks for the existing absolute host NAS directory (default /srv/nas), checks the source mount propagation, asks for confirmation to install and enable the standard systemd unit, pulls the private OCI (prompts for registry login if necessary), creates the container with native ports published on all host interfaces and the selected directory recursively bound to /srv/nas with rw,rbind,rslave, inherits the host timezone with --tz=local, installs its permanent unit from the checkout, starts the stopped container through systemd and checks initial process stability. It then asks for the administrator username, creates the account with sudo membership and immediately invokes passwd interactively inside the container. No password is stored in the script or passed as a command argument. The only NAS Services-specific host file installed is the systemd unit, read from the same local directory as the installer. After administrator setup the service is enabled for boot. No transient unit or second container start is needed.

The script refuses existing containers or service files and exits on a failed operation with a numbered diagnostic. It does not roll back partial creation or delete any state; inspect and recover manually before retrying. It does not install Podman, create host users, change AppArmor globally, mount physical disks, change host mount propagation, create or change ownership or permissions of host directories, or set Samba passwords. The selected host directory must exist and its containing mount must be shared or slave. The script rejects the host root and paths containing a colon. An invalid source stops setup before container creation. The script remains external to the image and does not trigger an OCI rebuild. The checkout must contain the service unit. The installer is only for a clean application baseline. The OCI source and build workflow live in [nas-services](https://github.com/massimilianonardi-ai/nas-services).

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

### Install the normal systemd unit (manual alternative)

After creating the stopped container, install the local [nas-services.service](nas-services.service) file as /etc/systemd/system/nas-services.service without overwriting an existing unit. Start via host systemd rather than a login shell, so Cockpit does not inherit the SSH loginuid.

```sh
sudo systemctl daemon-reload
sudo systemctl start nas-services.service
```

Complete initial account setup below and enable boot using sudo systemctl enable nas-services.service. The service starts the existing container, not a new one. It is ordered after nas-usb.service when both participate in a transaction; it does not start NAS-USB implicitly or propagate an independent NAS-USB stop. The container writable layer retains accounts, configuration, certificates and jobs across stop/start and VM reboot, but not container removal or image replacement. No state migration or upgrade mechanism is implemented.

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

Use the installed systemd service for all normal lifecycle operations:

```sh
sudo systemctl status nas-services.service
sudo journalctl -u nas-services.service -b
sudo systemctl restart nas-services.service
sudo systemctl stop nas-services.service
sudo systemctl start nas-services.service
```

Use sudo podman ps and sudo podman exec nas-services systemctl --failed for diagnostics. Stop or disable the unit without removing the container to preserve state. Do not remove the container or its writable layer until configuration and data have been preserved and replacement is explicitly intended.

## Pending physical acceptance

The previous clean deployment passed initial installation and account creation on the reference VM on 2026-12-21. The simplified direct permanent-service installation path still needs a clean-VM run. Actual authenticated SMB I/O, Scheduler execution, Webmin File Manager, persistence across stop/start and boot, volume/identity mapping, fail-closed missing-media behavior, mount propagation and shutdown coordination remain to be verified before production acceptance. No NAS-USB product changes are part of this deployment.
