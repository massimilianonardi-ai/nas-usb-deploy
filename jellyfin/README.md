# Jellyfin deployment

Jellyfin is deployed as a rootful upstream OCI container named jellyfin. Its config and cache are named volumes; media is a separate recursive, host-to-container propagated read-only bind. No custom build or host Jellyfin package is used.

## Fresh installation

From a clean VM with native Podman, systemd and the NAS-USB storage service configured, run as the intended non-root administrative user:

```sh
./jellyfin/install
```

No arguments. The installer refuses an existing container, named config/cache volumes or service. It prompts for the existing absolute host NAS directory (default /srv/nas), validates shared/slave propagation, and uses the caller's numeric UID/GID. It pins the reference VM's recorded upstream RepoDigest sha256:7da5184caa38c553f219f6772476540081f392a68049e2b68c923f6daf877f8e and checks the pulled image ID against 995797bf87597b4247190e0034827f7887b34e75a4f603374591eab4f44172cb. It refuses a mismatch rather than silently selecting latest; the digest pull and ID match were verified on the reference VM on 2026-12-21. This baseline is reference-architecture specific, not a general multi-platform installer.

It uses standard Podman isolation, bridge network, native TCP 8096 and UDP 7359, host timezone, separate named jellyfin-config:/config and jellyfin-cache:/cache volumes with U, and a ro,rbind,rslave media bind. No host user creation, media ownership change, extra privileges, automatic image update or custom OCI build. Both ports are published on host interfaces; restrict to the existing trusted network. After one confirmation it pulls and creates the stopped container, installs the permanent systemd unit, starts the service and enables boot after the initial stability check. If installation fails, inspect the retained container and unit; do not rerun fresh install over existing state. No data is automatically removed.

Complete initial account configuration in the web UI at http://NAS-host:8096. Configure scan/cleanup safety before adding removable-media libraries. Confirm healthy state and UI separately.

## Normal operation

Use the installed service for all normal lifecycle operations:

```sh
sudo systemctl status jellyfin.service
sudo systemctl start jellyfin.service
sudo systemctl stop jellyfin.service
sudo systemctl restart jellyfin.service
sudo journalctl -u jellyfin.service -b
sudo podman ps --filter name=jellyfin
```

The service starts the existing container with its stored configuration; it does not pull an image, create or replace a container, or modify volumes. The unit is ordered after nas-usb.service when both participate in a transaction and therefore stops before it during coordinated shutdown. It does not start NAS-USB implicitly or propagate an independent NAS-USB stop.

Before adding removable-media libraries, inspect Dashboard > Scheduled Tasks and remove automatic triggers for Clean up collections and playlists and Scan Library that can run with disks absent. Disable real-time library monitoring for intermittently mounted paths if it causes unsafe scans; run scans manually only with intended media mounted. See [Jellyfin tasks](https://jellyfin.org/docs/general/server/tasks/). The installer does not change application settings. Verify the web UI and container health separately.

## Pending

The previous clean installation passed initial acceptance on 2026-12-21; the simplified direct installation path still needs a clean-VM run. Controlled image update, consistent config backup/restore, effective nested mount read-only behavior, scan policy, reboot/shutdown validation and optional hardware transcoding remain open.
