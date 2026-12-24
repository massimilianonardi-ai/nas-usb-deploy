# Clean deployment after VM snapshot rollback

Rollback is performed by the operator in Proxmox, not by this installer. Stop consumers before NAS-USB, verify clean unmount and complete VM shutdown before restoring a powered-off clean snapshot. Preserve any trial data/credentials that matter outside the snapshot. USB disk contents are not reverted.

## Install everything

On the clean Ubuntu 26.04 VM, as the normal sudo-enabled user:

```sh
sudo apt-get update
sudo apt-get install -y git
cd "$HOME"
git clone https://github.com/massimilianonardi-ai/nas-usb-deploy.git
cd nas-usb-deploy
./install
```

If a checkout already exists, use git pull --ff-only instead of cloning. The installer installs Podman, crun, AppArmor, hdparm, lsfd, SSH, rsync and curl through Ubuntu APT, then NAS-USB 0.5.9 (selected commit), configures /srv/nas, 15-minute standby, cleanup-empty pci-bind at start and cleanup-empty standby-all pci-unbind at stop. The optional PCI argument overrides the verified reference VM address: `./install 0000:01:00.0`. Verify that it is the dedicated USB controller, not an unrelated controller. A pre-existing storage-only installation can be stopped and upgraded; existing application state is refused, not erased. The prior NAS-USB configuration is copied to nas-usb.conf.before-clean-install if a backup does not already exist. A newly cloned storage checkout selects the pinned revision even if the remote main advances; an incompatible existing checkout is refused. No application update or migration.

It calls the normal NAS Services, Jellyfin, Paperless (PostgreSQL) and Immich installers sequentially. Respond to their existing interactive prompts, choose /srv/nas for the NAS binds, and set the NAS Services account/password. GHCR may require read:packages login. No hardcoded credentials. If a step fails, the installer stops and preserves all created state; inspect and continue with the appropriate individual installer only when its clean prerequisites hold. Do not run ./install again over partially installed apps. No automatic deletes.

Before running, verify VM RAM, CPU and free disk space. Immich alone recommends 8 GB RAM and four cores; the other services need additional headroom. No automatic VM resizing. If the Ubuntu snapshot has a small LVM root, extend it deliberately if needed.

## Finish configuration and snapshot

Open Cockpit 9090 HTTPS, Webmin 10000 HTTPS, Jellyfin 8096, Paperless 8000 and Immich 2283 from trusted clients; set application accounts, Samba shares and libraries deliberately. Paperless and Immich keep managed data/database on VM-local volumes, not on USB originals. Disable unsafe removable-media scans/cleanup before adding real libraries. Verify actual service access and storage state using normal commands. Then shut down cleanly and create the definitive powered-off VM snapshot in Proxmox. Snapshot is not a backup of USB media or a substitute for independent backup of future application data. No additional automated tests, reverse proxy, custom AppArmor, update orchestration or path parameterization.
