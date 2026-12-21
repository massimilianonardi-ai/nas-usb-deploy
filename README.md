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
| Jellyfin | [install](jellyfin/install), [adopt existing instance](jellyfin/adopt), [operational reference](jellyfin/README.md) | Pending |
| Paperless-ngx | Not installed; stack and storage design pending | Pending |

For a **new** NAS Services instance, review the script then run:

```sh
./nas-services/install
```

The installer refuses existing containers and service files. Do not run it to update or adopt a working instance. The optional systemd unit starts the existing container and orders NAS Services after NAS-USB. It is not an image-recreation mechanism.

## Install Jellyfin on a clean VM

```sh
./jellyfin/install
```

The installer pins the reference image and verifies the local image ID, creates a new container and dedicated config/cache volumes, then delegates systemd startup to the existing adopt command. It refuses existing container, volumes or service. For a VM rollback and clean deployment, follow [Clean deployment](clean-deployment.md).

## Adopt the existing Jellyfin container

Read [Jellyfin deployment](jellyfin/README.md), especially the removable-media scan precautions, then run:

```sh
./jellyfin/adopt
```

This installs or reuses the host lifecycle unit, stops the existing container if running, and starts it under systemd. It enables boot only after an initial stability check. Expect a brief interruption; it does not reinstall or update Jellyfin.

## Read-only inventory of an existing VM

Review [tools/status](tools/status), then run it from an interactive terminal on NAS-USB:

```sh
./tools/status
```

The command accepts no arguments. It reports host identity, containers and image digests, selected mount and numeric identity information, named volumes, systemd lifecycle and NAS-USB mount state. It does not install, stop, start, recreate or update containers, write to the NAS or dump container environment variables, passwords or full service definitions. Inspect the output for site-specific paths and identifiers before sharing it. This is an operator diagnostic, not an automated functional test.

## Repository boundary

Keep application-specific install/update commands, host unit templates and non-secret configuration examples here. Store actual credentials, host-local configuration, data, and backups outside Git. No additional host package installer, automatic image replacement, or NAS Services automated tests. No changes to the existing VM are required by the repository migration.

The next work is clean deployment validation, safe backup and state preservation, and operator-controlled upgrades. Paperless-ngx, the web entrypoint and shared-content model remain separate design workstreams within the [active handoff](https://github.com/massimilianonardi-ai/rumiai-dev/blob/main/handoff/nas-usb-file-services.md).
