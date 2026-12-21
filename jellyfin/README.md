# Jellyfin deployment

The current VM already has a working rootful upstream OCI container named jellyfin. Its config and cache are named volumes; media is a separate recursive, host-to-container propagated read-only bind. No custom build or host Jellyfin package is used.

## Adopt an existing instance

Before enabling boot, inspect Dashboard > Scheduled Tasks and remove automatic triggers for Clean up collections and playlists and Scan Library that can run with disks absent. Disable real-time library monitoring for intermittently mounted paths if it causes unsafe scans; run scans manually only when the intended media is mounted. See [Jellyfin tasks](https://jellyfin.org/docs/general/server/tasks/). The script does not change application settings or verify these conditions automatically.

From the local checkout root:

```sh
./jellyfin/adopt
```

No arguments. Requires interactive sudo, an already running container named jellyfin, no existing jellyfin.service and no competing container restart policy. Review the local unit and confirm the prompt. The command copies only the local unit to /etc/systemd/system without overwriting an existing file, reloads systemd and enables/starts the unit. Podman start --attach attaches to an already running container (see [Podman start](https://docs.podman.io/en/v5.7.0/markdown/podman-start.1.html)); no deliberate stop, image pull, container replacement or volume operation is performed. Systemd owns restart-on-failure thereafter. A failed operation may leave the unit installed; inspect it rather than rerunning or deleting the container.

The unit is ordered after nas-usb.service when both participate in a transaction, and therefore stops before it during a coordinated shutdown. It does not start NAS-USB implicitly, guarantee media availability or propagate an independent NAS-USB stop to Jellyfin. Integrated shutdown and runtime mount behavior still require manual validation.

Verify:

```sh
systemctl status jellyfin.service --no-pager
sudo podman ps --filter name=jellyfin
```

Open the existing Jellyfin UI on port 8096. To deliberately stop/start later use systemctl, not podman, once the service owns the lifecycle. Do not remove the container or volumes. No reboot is required for adoption.

## Pending

Fresh installation and controlled image update commands, consistent config backup/restore, effective nested mount read-only behavior, scan policy, reboot/shutdown validation and optional hardware transcoding remain open.
