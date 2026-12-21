# Clean deployment after VM snapshot rollback

This is an operator procedure, not an automated VM rollback. Use a powered-off snapshot whose contents are known; never restore a running-memory snapshot with external USB storage. Rollback reverts the VM disk state, not the contents of passed-through physical disks. Preserve anything needed outside the reverted VM (configuration, credentials through a secure method, application data and backups), or explicitly accept losing the trial state. Never write secrets to Git. The user controls the Proxmox snapshot and rollback.

## Before rollback

- Stop the installed application services (NAS Services, Jellyfin and Paperless if present) before stopping NAS-USB. Verify that there are no remaining mounts under /srv/nas and inspect the NAS-USB journal for cleanup errors. Do not force/lazy unmount or power off with busy disks. Complete normal VM shutdown before restoring the selected snapshot; do not power-cycle the hub while the VM is running.
- The previous clean application installation was verified on the reference VM. The simplified direct systemd installation paths need a new clean-baseline run when practical. Keep a recoverable snapshot/backup if the current setup needs to be retained.

## After rollback

Inspect the actual snapshot baseline first; do not reinstall working NAS-USB or overwrite existing containers. Check Ubuntu, native Podman, Git and NAS-USB. If NAS-USB is absent, follow the [NAS-USB v0.4.0 instructions](https://github.com/massimilianonardi-ai/nas-usb/tree/c0734202e3a150e557fac78877dc16a68d2465a7) and restore the correct guest controller/configuration after verification, not a guessed PCI address. Verify its service and /srv/nas mount root before installing applications. No new storage policy is introduced by this repository.

If no checkout exists:

```sh
cd "$HOME"
git clone https://github.com/massimilianonardi-ai/nas-usb-deploy.git
cd nas-usb-deploy
```

Otherwise use the existing checkout and git pull --ff-only. Review and run ./tools/status before proceeding. On a clean application baseline (no existing containers, corresponding units, or dedicated application volumes, Paperless network and secrets):

```sh
./nas-services/install && ./jellyfin/install && ./paperless/install
```

Choose the intended existing NAS directory (normally /srv/nas), confirm each installation once, and create the NAS Services administrator interactively. All installers install and enable their ordinary permanent systemd service; Paperless pulls private broker and PostgreSQL dependencies. Do not run these commands against an existing application. If a command fails, stop and inspect before continuing. GHCR NAS Services may require authorized read:packages login; never paste credentials into logs. Complete Jellyfin setup in the UI and disable unsafe removable-media scan/cleanup triggers before adding real libraries. Create the Paperless administrator in its UI; use disposable documents only until independent backup/restore is validated.

## Acceptance

```sh
./tools/status
systemctl status nas-usb.service nas-services.service jellyfin.service paperless.service paperless-broker.service paperless-db.service --no-pager
sudo podman ps
```

Check Cockpit and Webmin, SMB access, Jellyfin UI and healthy status, Paperless login, database/broker and disposable-document OCR/search. Use disposable files/media first. Confirm no writes to absent-volume fallback directories, effective RO/RW and propagation of nested and newly mounted disks, and orderly stop/start before VM reboot/shutdown validation. All three application units order after NAS-USB only when participating in the same transaction; manually stop consumers before independent NAS-USB stop. No forced shutdown. Controlled updates, durable application state migration and backup/restore remain separate work; a clean trial deployment is not evidence that these work.
