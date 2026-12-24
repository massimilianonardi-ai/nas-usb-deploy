# Optional per-container NAS write restriction

Run these commands as root on the Podman host, from the checkout:

```sh
sudo ./tools/container-ro jellyfin
sudo ./tools/container-rw jellyfin
sudo ./tools/container-ro jellyfin /srv/nas/Movie
sudo ./tools/container-rw jellyfin /srv/nas/Movie
```

Both take a container name or ID, optionally followed by an absolute literal path within the container; default /srv/nas. Paths are limited to /srv/nas and descendants using ASCII letters, numbers, underscores, dots, hyphens and slash separators; no empty, dot or dot-dot components, trailing slash, spaces or glob expressions. Both commands are idempotent and share one implementation. They work with a prepared rootful Podman container (running or stopped) whose dedicated profile is loaded in enforce mode. No NAS mount changes, restart, signals or container-side privilege changes. They affect only the explicit pathname restriction, including future mounts at that pathname. The rw command removes the exact managed deny rule, not other policy rules, mount RO flags, or POSIX permissions. An ancestor deny still applies; a descendant deny remains when an ancestor rule is removed. Restrictions follow the path, not the disk UUID. Previously opened descriptors and mappings are outside this version's acceptance scope. This is not a guarantee against access through unrelated aliases of the same files.

## One-time enrollment (administrator)

A dedicated profile must already be prepared and assigned before using the commands. For a container named jellyfin, its name must be nas-jellyfin, and its sole profile source must be /etc/apparmor.d/nas-jellyfin, owned by root and not writable by group/others. Use the actual reviewed base security policy for that container, with the dedicated profile name and any self-profile references adjusted correctly. Do not reuse the global containers-default profile, and do not replace the base security policy with an unrestricted sample. The Ubuntu Podman 5.7.0 default is generated and its exact distribution source has not yet been verified; the production base profile is not supplied in this change.

Inside the dedicated profile body, add these exact two marker lines (two leading spaces):

```text
  # BEGIN NAS-USB managed RO
  # END NAS-USB managed RO
```

Leave the block empty initially. Load the reviewed profile with apparmor_parser -r -K /etc/apparmor.d/nas-jellyfin, and assign it to the container when creating it via --security-opt apparmor=nas-jellyfin. Existing containers using a shared or unconfined profile are deliberately refused. Their migration/recreation and installer integration are separate steps; no automatic migration or security downgrade.

## Behavior and errors

The commands resolve the canonical name through Podman, verify that only the target container is assigned the dedicated profile, verify enforce mode and the root-owned profile source, then serialize updates under a host flock. They add/remove only the managed literal deny rule (write and link) in that profile's marker block. A staged source is compiled with the native parser, then replaces the single loaded profile and is persisted by rename. If persistence fails, the previous source is reloaded; an unsuccessful rollback is explicitly reported. Unexpected interruption between kernel replacement and rename can leave the live policy different from disk; rerun the desired command to reconcile. The tools do not coordinate with independent external changes to profiles or container creation; administer these separately.

Success is exit 0 with a report of the managed rule change, not a proof of effective permissions. Error statuses: 1 invalid invocation name, 2 arguments, 3 privileges, 4 container operand, 5 path scope, 6 literal path, 7 dependency, 8 lock, 9 resolution, 10 canonical name, 11 profile inspection, 12 enrollment, 13 enumeration, 14 container inspection, 15 shared profile, 16 enforce check, 17 policy source, 18/19 file stat, 20 owner, 21 file mode, 22 profile parsing, 23 profile identity, 24 staging, 25 managed block, 26 compilation, 27 replacement, 28 persistence (rollback successful), 29 rollback failure; signals 130. Unhandled host I/O errors may propagate a nonzero shell status.

## Validation

The local fixture tests/container-policy compiles generated policy using the actual AppArmor parser and exercises command logic using isolated files and simulated Podman inspection/kernel replacement. It does not validate live kernel enforcement or existing-container migration. The separate PoC remains available for physical verification on the NAS VM. No changes to NAS-USB or existing installers.
