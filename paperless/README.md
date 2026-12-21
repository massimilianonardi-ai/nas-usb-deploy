# Paperless-ngx deployment

One logical application, three upstream OCI containers: Paperless-ngx, Valkey and PostgreSQL. No Compose, host database installation, custom build or special lifecycle script. PostgreSQL replaces SQLite in new installations, using the PostgreSQL 18 major version selected by the upstream Paperless v3.6.2 deployment.

## Install

On the NAS VM, from the local checkout as the intended non-root administrator:

```sh
./paperless/install
```

One confirmation; no arguments. Refuses existing Paperless containers, units, volumes, network or secrets. Pulls Paperless-ngx 3.6.2 by its published multi-architecture digest, Valkey 9.2.2-alpine3.25 and PostgreSQL 18.7-bookworm by exact version tags (not immutable digests); none is automatically updated. Creates three stopped containers, installs ordinary permanent systemd units, starts paperless.service, checks PostgreSQL readiness, broker PONG and HTTP readiness without automatic restarts, then enables that unit for boot. Readiness observation is bounded to 36 five-second retries plus command execution; it does not establish OCR or durable storage acceptance. The broker and database units are required dependencies, not separately enabled. First account setup occurs in the web UI; no password is supplied or stored by the script. Restrict TCP 8000 to trusted clients before setup and create the first administrator promptly. HTTP is unencrypted; do not use over untrusted networks. TLS/reverse proxy is separate work.

## Storage and configuration

| Volume | Container directory | Contents |
| --- | --- | --- |
| paperless-data | /usr/src/paperless/data | Search index and app state |
| paperless-db-data | /var/lib/postgresql | PostgreSQL 18 cluster (PGDATA /var/lib/postgresql/18/docker) |
| paperless-media | /usr/src/paperless/media | Originals, archive versions, thumbnails |
| paperless-consume | /usr/src/paperless/consume | Import inbox; files may be consumed/removed |
| paperless-export | /usr/src/paperless/export | Export staging, not an independent backup |
| paperless-broker-data | /data (Valkey) | Broker persistence, AOF enabled |

The installer uses Podman named volumes on the VM's local storage; check actual free space. No /srv/nas or removable media mount, no direct shared Jellyfin library, no external writes to managed originals. Import copies, not sole originals. VM rollback can lose all these volumes. Before real documents, design and test independent backup/restore including the signing secret, database password, consistent PostgreSQL backup and application data. Secret paperless-secret-key is generated from /dev/urandom, stored in the host Podman secret store, mounted as a file, and never written to Git or printed. Host root controls the store; it is not an external encrypted vault. Preserve it securely for restoration. The separate random paperless-db-password is mounted in both relevant containers and read through POSTGRES_PASSWORD_FILE and PAPERLESS_DBPASS_FILE. The PostgreSQL image uses its own postgres OS account (UID/GID 999) and default initialization, with a dedicated database and PostgreSQL bootstrap role named paperless (a superuser within this dedicated database cluster, not a host user). No other applications share this cluster.

The app uses caller UID/GID via USERMAP_UID/GID, host timezone and Italian+English OCR (both languages are included upstream), no added capabilities or disabled confinement. All three containers use dedicated application bridge paperless-net, with no published database or broker ports. Database and broker communicate with Paperless using container DNS names. Host root and containers explicitly joined to that network remain trusted. No optional Tika/Gotenberg or external AI service is configured; Office support and broader integrations remain optional follow-up.

## Normal operation

```sh
sudo systemctl start paperless.service
sudo systemctl stop paperless.service
sudo systemctl restart paperless.service
systemctl status paperless.service paperless-broker.service paperless-db.service --no-pager
sudo journalctl -u paperless.service -u paperless-broker.service -u paperless-db.service -b --no-pager
```

Paperless requires and starts the broker and database, and both dependencies are PartOf paperless.service for coordinated stop/restart. All three use attached Podman start, ordered service shutdown, and restart on failure. Paperless v3.6.2 has an internal database-readiness wait before migrations. If a dependency failure stops Paperless, inspect all three units before restarting the public service. No image pulls, recreation or installer during ordinary lifecycle. Paperless is ordered after NAS-USB if both start in the same transaction, but does not require USB disks.

Open http://nas-usb:8000 (or the VM's IP). Create the administrator, upload a disposable PDF/image, confirm OCR, original download, search and persistence across a normal stop/start. Verify database/broker shutdown and subsequent restart. The previous SQLite installer and initial access were verified on the reference VM; the new PostgreSQL installer and dependency lifecycle have not yet been run.

If setup fails, inspect the retained state and journal. No automatic deletion; do not rerun fresh installation over partially created resources. Updates, backup/restore and durable document storage acceptance remain open.

## Existing SQLite installation

The previous installation remains functional with its original containers, volumes and installed units. Pulling this repository does not switch it to PostgreSQL. This installer intentionally refuses an existing instance. Do not copy the new units over the old units or simply change PAPERLESS_DBENGINE: that would point to a different database without migrating the existing records. No automatic migration or removal is implemented.

For a migration, first preserve the complete existing state and create an upstream document export to independently protected storage. Restore into a fresh PostgreSQL instance using the same Paperless version and the upstream document importer, then verify users, documents, settings and original downloads before any deliberate retirement of the SQLite instance. Do not reuse the source volumes for an unvalidated migration. For a disposable test instance, a deliberate rollback to a clean VM baseline is an alternative only if loss of trial state is explicitly acceptable.

## Upstream references (checked 2026-12-21)

- [Paperless v3.6.2](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.2)
- [Published OCI image](https://github.com/paperless-ngx/paperless-ngx/pkgs/container/paperless-ngx/1785855871?tag=latest)
- [PostgreSQL compose model at v3.6.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.6.2/docker/compose/docker-compose.postgres.yml)
- [PostgreSQL official image and PGDATA layout](https://hub.docker.com/_/postgres)
- [PostgreSQL 18.7-bookworm image tag](https://hub.docker.com/_/postgres/tags?name=18.7-bookworm)
- [Paperless document export/import](https://docs.paperless-ngx.com/administration/)
- [Environment defaults at v3.6.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.6.2/docker/compose/docker-compose.env)
- [Setup and secrets](https://docs.paperless-ngx.com/setup/)
- [Valkey tags](https://hub.docker.com/r/valkey/valkey/tags)
