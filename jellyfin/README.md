# Jellyfin deployment

The current VM already has a working rootful upstream OCI container named jellyfin. Its config and cache are named volumes; media is a separate recursive, host-to-container propagated read-only bind. No custom build or host Jellyfin package is used.

## Fresh installation

From a clean VM with native Podman, systemd and the NAS-USB storage service configured, run as the intended non-root administrative user:

```sh
./jellyfin/install
```

No arguments. The installer refuses an existing container, named config/cache volumes or service. It prompts for the existing absolute host NAS directory (default /srv/nas), validates shared/slave propagation, and uses the caller's numeric UID/GID. It pins the reference VM's recorded upstream RepoDigest sha256:7da5184caa38c553f219f6772476540081f392a68049e2b68c923f6daf877f8e and checks the pulled image ID against 995797bf87597b4247190e0034827f7887b34e75a4f603374591eab4f44172cb. It refuses a mismatch rather than silently selecting latest; the digest pull and ID match still require clean-VM validation. This baseline is reference-architecture specific, not a general multi-platform installer.

It uses standard Podman isolation, bridge network, native TCP 8096 and UDP 7359, host timezone, separate named jellyfin-config:/config and jellyfin-cache:/cache volumes with U, and a ro,rbind,rslave media bind. No host user creation, media ownership change, extra privileges, automatic image update or custom OCI build. Both ports are published on host interfaces; restrict to the existing trusted network. After confirmation it pulls and creates the stopped container, then invokes adopt with its own confirmation to install/start the service and enable boot after the initial stability check. If adoption is cancelled or fails, inspect the retained container/unit and complete adoption separately; do not rerun fresh install over it. No data is automatically removed.

Complete initial account configuration in the web UI at http://NAS-host:8096. Configure scan/cleanup safety before adding removable-media libraries. Confirm healthy state and UI separately.

## Adopt an existing instance

Before restarting or enabling boot, inspect Dashboard > Scheduled Tasks and remove automatic triggers for Clean up collections and playlists and Scan Library that can run with disks absent. Disable real-time library monitoring for intermittently mounted paths if it causes unsafe scans; run scans manually only when the intended media is mounted. See [Jellyfin tasks](https://jellyfin.org/docs/general/server/tasks/). The script does not change application settings or verify these conditions automatically.

From the local checkout root:

```sh
./jellyfin/adopt
```

No arguments. Requires interactive sudo, an existing container named jellyfin, no competing restart policy and no foreign service or overrides. The existing unit may be reused only when it is a regular file identical to the checkout, registered at the expected path, inactive or failed, disabled and without drop-ins. Review the unit and confirm the prompt.

The previous attempt to attach to a running container failed on the reference VM (Podman 5.7.0 / crun start, missing exec.fifo, exit 125). Adoption now performs an orderly stop if running, confirms stopped state, then starts the same container under systemd. Expect a short service interruption. No image pull, recreation or volume operation is performed. It checks active/running state, unchanged main PID, zero automatic restarts and container running state after a ten-second observation; only then enables boot. This is an initial stability check, not an application readiness or reboot test. If startup verification fails, the script attempts to stop and disable the unit and preserves the container, volumes and unit for diagnosis.

For recovery from the earlier failed adoption, ensure the unit is stopped and disabled (sudo systemctl disable --now jellyfin.service), then run the updated adopt command. No unit removal or replacement is required. If a new attempt fails, inspect the journal and unit state before manually starting the container outside systemd; do not run two lifecycle owners.

The unit is ordered after nas-usb.service when both participate in a transaction, and therefore stops before it during a coordinated shutdown. It does not start NAS-USB implicitly, guarantee media availability or propagate an independent NAS-USB stop to Jellyfin. Integrated shutdown and runtime mount behavior still require manual validation.

Verify:

```sh
systemctl status jellyfin.service --no-pager
sudo podman ps --filter name=jellyfin
```

Open the existing Jellyfin UI on port 8096. To deliberately stop/start later use systemctl, not podman, once the service owns the lifecycle. Do not remove the container or volumes. No reboot is required for adoption.

## Pending

Fresh installation must be exercised after VM rollback. Controlled image update, consistent config backup/restore, effective nested mount read-only behavior, scan policy, reboot/shutdown validation and optional hardware transcoding remain open.
