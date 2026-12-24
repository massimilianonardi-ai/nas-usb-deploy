# NAS-USB deployment

Deployment and operator-controlled lifecycle of applications on the NAS-USB VM, using native Podman, OCI images and ordinary systemd services. Storage discovery, mount modes and physical disk lifecycle remain owned by [nas-usb](https://github.com/massimilianonardi-ai/nas-usb). The [nas-services](https://github.com/massimilianonardi-ai/nas-services) repository owns only image source, internal configuration and publication.

## Local checkout

On the NAS-USB VM, clone the repository once as the administrative user (not as root). The checkout can live in any suitable directory; for example:

```sh
cd "$HOME"
git clone https://github.com/massimilianonardi-ai/nas-usb-deploy.git
cd nas-usb-deploy
```

All commands below are run from the checkout root. Scripts use sudo only for privileged operations. Update the local scripts explicitly when needed:

```sh
cd "$HOME/nas-usb-deploy"
git pull --ff-only
```

If cloned elsewhere, use that checkout path. Review changes before executing an updated script. Pulling Git changes does not update OCI images, modify installed systemd units or restart services. Do not keep actual credentials, host-local configuration or backups in the checkout.

## Current commands

| Application | Installation | Updates |
| --- | --- | --- |
| NAS Services | [install](nas-services/install), [operational reference](nas-services/README.md) | Pending safe state migration |
| Jellyfin | [install](jellyfin/install), [operational reference](jellyfin/README.md) | Pending |
| Paperless-ngx | [install](paperless/install), [operational reference](paperless/README.md) | Pending |

## Installation on a clean VM

```sh
./nas-services/install
./jellyfin/install
./paperless/install
```

All installers use the same model: pull selected versioned images, create stopped containers, install permanent systemd units, start through systemd and enable boot after initial checks. They refuse existing state. Paperless uses dedicated Valkey and PostgreSQL containers; only paperless.service is operated/enabled. No special migration or transient startup command is needed. See [Clean deployment](clean-deployment.md) for rollback preparation.

## Normal operation on an installed VM

```sh
sudo systemctl start nas-services.service jellyfin.service paperless.service
sudo systemctl stop nas-services.service jellyfin.service paperless.service
sudo systemctl restart nas-services.service jellyfin.service paperless.service
```

The service units start and stop existing containers. No install script is involved during normal startup, shutdown or restart. All three application services are ordered after nas-usb.service when in the same transaction. Stop consumers before independently stopping NAS-USB.

## Read-only inventory of an existing VM

Review [tools/status](tools/status), then run it from an interactive terminal on NAS-USB:

```sh
./tools/status
```

The command accepts no arguments. It reports host identity, containers and image digests, selected mount and numeric identity information, named volumes, systemd lifecycle and NAS-USB mount state. It does not install, stop, start, recreate or update containers, write to the NAS or dump container environment variables, passwords or full service definitions. Inspect the output for site-specific paths and identifiers before sharing it. This is an operator diagnostic, not an automated functional test.

## Optional per-container write restriction

```sh
sudo ./tools/container-ro jellyfin
sudo ./tools/container-rw jellyfin
```

See [container-local policy](apparmor/README.md) for the namespace-only implementation candidate and required enrollment. The currently installed containers are not enrolled; do not use the former host-profile implementation.

## Repository boundary

Keep application-specific install/update commands, host unit templates and non-secret configuration examples here. Store actual credentials, host-local configuration, data, and backups outside Git. No additional host package installer, automatic image replacement, or NAS Services automated tests. No changes to the existing VM are required by the repository migration.

The next work is clean deployment validation, safe backup and state preservation, and operator-controlled upgrades. Paperless clean installation validation, the web entrypoint and shared-content model remain active workstreams within the [active handoff](https://github.com/massimilianonardi-ai/rumiai-dev/blob/main/handoff/nas-usb-file-services.md).
