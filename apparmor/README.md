# Container-local AppArmor policy

**Implementation candidate; actual enrollment on the reference VM is not yet validated.** This replaces the earlier host-root-profile implementation, which did not satisfy the requested isolation.

```sh
sudo ./tools/container-ro jellyfin
sudo ./tools/container-rw jellyfin
sudo ./tools/container-ro jellyfin /srv/nas/Movie
sudo ./tools/container-rw jellyfin /srv/nas/Movie
```

The commands run on the host, operate only on a running, enrolled rootful Podman container, and change its own AppArmor child policy namespace. For container jellyfin the namespace is nas-jellyfin, local profile nas-access. The host parser is always called with -n nas-jellyfin and -K (no cache). The profile source is /etc/apparmor.d/nas-access **inside the container**, not a host policy file, bind mount or volume. The host kernel enforces that policy; no host root-namespace profile, host AppArmor configuration, host lock file, mount, container capabilities or other container is changed. The lock is on the existing namespace directory. No restart, signal or change of filesystem mode.

The default path is /srv/nas; optional absolute literal descendant, ASCII letters/digits/dot/underscore/hyphen/slashes, no spaces, dot/dot-dot segments, trailing slash or policy syntax. RO adds a deny rule for that path and subtree; RW removes the exact managed rule, preserving other rules and base policy. Parent restrictions still apply. Existing open descriptors/mappings are excluded from this scope.

## Required one-time enrollment (not implemented)

Before either command can succeed, an administrator must prepare a child AppArmor namespace with a reviewed **full base profile preserving the original confinement**, not a permissive overlay, and attach it to the container as the actual enforcing profile. For jellyfin the expected qualified name is :nas-jellyfin:nas-access. The same profile source must exist in the container's own writable layer at /etc/apparmor.d/nas-access, root-owned mode 0600; /etc and /etc/apparmor.d must be root-owned non-writable by others, not symlinks. No host-mounted policy files. Source is self-contained (flatten includes), with exactly one local profile named nas-access and an initially empty block in its body:

```text
  # BEGIN NAS-USB managed RO
  # END NAS-USB managed RO
```

The administrator pins the SHA-256 of the baseline file (exact content with one final newline and the empty marker block) in the immutable-at-creation Podman label io.rumiai.nas.apparmor-base-sha256. The command reconstructs that baseline and checks the hash before compiling anything read from the container as host administrator. It accepts only the generated literal deny rules in the managed block. Never use an unreviewed container-supplied policy as privileged parser input.

The intended runtime assignment is --security-opt apparmor=:nas-jellyfin:nas-access. Upstream Podman 5.7.0 checks the exact profile name against the loaded-profile list; AppArmor documents fully qualified child names in that list. A stack is a different object, not an ordinary loaded profile entry. Actual assignment, signal behavior, preservation of the installed Ubuntu-generated base policy, and reload after host restart have not yet been validated. Do not remove the original default confinement or migrate Jellyfin until that enrollment has been proven. The tools refuse the currently installed shared-profile Jellyfin rather than attempt enrollment or fall back to the host root namespace.

## Failure behavior

Check target ID, namespace, assigned and live enforcing label, unique namespace assignment, internal source ownership and mount scope, trusted baseline hash and candidate parser names. Compile without loading, recheck target, replace only namespaced profile, then atomically persist inside container. On persistence failure, reload the previous namespace policy; rollback failure is reported separately. An interrupted update can leave disk and kernel out of sync. Successful calls report the exact requested rule operation, not a universal proof of access denial. External administrators must not concurrently create/remove/reassign the same namespace. The commands do not grant MAC_ADMIN or writable host securityfs to containers.

Errors are nonzero and include the failing operation; explicit codes 1–39 are in the shared command. The source-level namespace behavior is not physical validation. The tests exercise argument/profile/namespace guards and generation with simulated Podman and kernel boundary; actual namespace assignment and read/write enforcement remain open. No changes to NAS-USB, installers, existing containers or the host root policy.

Sources: https://www.apparmor.net/man/master/apparmor_parser/ ; https://www.apparmor.net/man/5.0/aa-exec/ ; https://raw.githubusercontent.com/containers/podman/v5.7.0/vendor/go.podman.io/common/pkg/apparmor/apparmor_linux.go .
