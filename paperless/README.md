# Paperless-ngx deployment

One logical application, two upstream OCI containers. No Compose, extra host database, custom build or special lifecycle script. The application uses SQLite, which upstream supports for a small deployment; PostgreSQL is upstream's recommended choice for higher throughput and multiple users, and may be evaluated before production use.

## Install

On the NAS VM, from the local checkout as the intended non-root administrator:

```sh
./paperless/install
```

One confirmation; no arguments. Refuses existing Paperless containers, units, volumes, network or signing secret. Pulls Paperless-ngx 3.6.2 by its published multi-architecture digest and Valkey 9.2.2-alpine3.25 by its exact version tag (not an immutable digest); neither is automatically updated. Creates two stopped containers, installs ordinary permanent systemd units, starts paperless.service, checks broker PONG and HTTP readiness without automatic restarts, then enables that unit for boot. Readiness observation is bounded to 36 five-second retries plus command execution; it does not establish OCR or durable storage acceptance. The broker unit is a required dependency, not separately enabled. First account setup occurs in the web UI; no password is supplied or stored by the script. Restrict TCP 8000 to trusted clients before setup and create the first administrator promptly. HTTP is unencrypted; do not use over untrusted networks. TLS/reverse proxy is separate work.

## Storage and configuration

| Volume | Container directory | Contents |
| --- | --- | --- |
| paperless-data | /usr/src/paperless/data | SQLite database, index and app state |
| paperless-media | /usr/src/paperless/media | Originals, archive versions, thumbnails |
| paperless-consume | /usr/src/paperless/consume | Import inbox; files may be consumed/removed |
| paperless-export | /usr/src/paperless/export | Export staging, not an independent backup |
| paperless-broker-data | /data (Valkey) | Broker persistence, AOF enabled |

The installer uses Podman named volumes on the VM's local storage; check actual free space. No /srv/nas or removable media mount, no direct shared Jellyfin library, no external writes to managed originals. Import copies, not sole originals. VM rollback can lose all these volumes. Before real documents, design and test independent backup/restore including the signing secret and application data. Secret paperless-secret-key is generated from /dev/urandom, stored in the host Podman secret store, mounted as a file, and never written to Git or printed. Host root controls the store; it is not an external encrypted vault. Preserve it securely for restoration.

The app uses caller UID/GID via USERMAP_UID/GID, host timezone and Italian+English OCR (both languages are included upstream), no added capabilities or disabled confinement. Broker uses private application bridge paperless-net, with no published broker port. Host root and containers explicitly joined to that network remain trusted. No optional Tika/Gotenberg or external AI service is configured; Office support and broader integrations remain optional follow-up.

## Normal operation

```sh
sudo systemctl start paperless.service
sudo systemctl stop paperless.service
sudo systemctl restart paperless.service
systemctl status paperless.service paperless-broker.service --no-pager
sudo journalctl -u paperless.service -u paperless-broker.service -b --no-pager
```

Paperless requires and starts the broker, and the broker is PartOf paperless.service for coordinated stop/restart. Both use attached Podman start, ordered service shutdown, and restart on failure. If a broker failure stops Paperless, inspect both units before restarting the public service. No image pulls, recreation or installer during ordinary lifecycle. Paperless is ordered after NAS-USB if both start in the same transaction, but does not require USB disks.

Open http://nas-usb:8000 (or the VM's IP). Create the administrator, upload a disposable PDF/image, confirm OCR, original download, search and persistence across a normal stop/start. Verify broker shutdown and subsequent restart. The new installer and dependency lifecycle have not yet been run on the reference VM.

If setup fails, inspect the retained state and journal. No automatic deletion; do not rerun fresh installation over partially created resources. Updates, backup/restore and durable document storage acceptance remain open.

## Upstream references (checked 2026-12-21)

- [Paperless v3.6.2](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.2)
- [Published OCI image](https://github.com/paperless-ngx/paperless-ngx/pkgs/container/paperless-ngx/1785855871?tag=latest)
- [SQLite compose model at v3.6.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.6.2/docker/compose/docker-compose.sqlite.yml)
- [Environment defaults at v3.6.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.6.2/docker/compose/docker-compose.env)
- [Setup and secrets](https://docs.paperless-ngx.com/setup/)
- [Valkey tags](https://hub.docker.com/r/valkey/valkey/tags)
