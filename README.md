# NAS-USB deployment

Deployment and operator-controlled lifecycle of applications on the NAS-USB VM, using native Podman, OCI images and ordinary systemd services. Storage discovery, mount modes and physical disk lifecycle remain owned by [nas-usb](https://github.com/massimilianonardi-ai/nas-usb). The [nas-services](https://github.com/massimilianonardi-ai/nas-services) repository owns only image source, internal configuration and publication.

## Current commands

| Application | Installation | Updates |
| --- | --- | --- |
| NAS Services | [install](nas-services/install), [operational reference](nas-services/README.md) | Pending safe state migration |
| Jellyfin | Existing upstream OCI instance; deployment scripts pending inventory | Pending |
| Paperless-ngx | Not installed; stack and storage design pending | Pending |

For a **new** NAS Services instance, review the script then run:

```sh
curl -fsSL https://raw.githubusercontent.com/massimilianonardi-ai/nas-usb-deploy/main/nas-services/install | sh
```

The installer refuses existing containers and service files. Do not run it to update or adopt a working instance. The existing optional systemd unit is imported unchanged and starts the existing container; it is not an image-recreation mechanism.

## Read-only inventory of an existing VM

Review [tools/status](tools/status), then run it from an interactive terminal on NAS-USB:

```sh
curl -fsSL https://raw.githubusercontent.com/massimilianonardi-ai/nas-usb-deploy/main/tools/status | sh
```

The command accepts no arguments. It reports host identity, containers and image digests, selected mount and numeric identity information, named volumes, systemd lifecycle and NAS-USB mount state. It does not install, stop, start, recreate or update containers, write to the NAS or dump container environment variables, passwords or full service definitions. Inspect the output for site-specific paths and identifiers before sharing it. This is an operator diagnostic, not an automated functional test.

## Repository boundary

Keep application-specific install/update commands, host unit templates and non-secret configuration examples here. Store actual credentials, host-local configuration, data, and backups outside Git. No additional host package installer, automatic image replacement, or NAS Services automated tests. No changes to the existing VM are required by the repository migration.

The next work is read-only inventory, safe backup and state preservation, adoption of the existing Jellyfin container, and operator-controlled upgrades. Paperless-ngx, the web entrypoint and shared-content model remain separate design workstreams within the [active handoff](https://github.com/massimilianonardi-ai/rumiai-dev/blob/main/handoff/nas-usb-file-services.md).
