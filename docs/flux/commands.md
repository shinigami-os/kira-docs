# Command Reference

## Commands

| Command | Action |
|---|---|
| `flux install [-y] [-f] [-v] [--flatpak] <package>...` | Install one or more packages. A `kira-`-prefixed name is built from a kotodama recipe, anything else is resolved against Alpine's package index. Dependencies across all of them are resolved together into one list, always shown before installing. `-y` answers yes to every question, the one about the packages' own scripts included; `-f` forces a reinstall even if the package is already installed at the current version; `-v` prints every step instead of the progress line. `--flatpak` installs from Flathub instead, skipping both other sources entirely. |
| `flux remove [-a] <package>` | Remove a package and every file it installed. `-a` / `--autoremove` also sweeps any dependencies left orphaned by the removal. |
| `flux autoremove` | Remove every installed package that was pulled in only as a dependency and is no longer needed by anything. |
| `flux search <term>` | Search kotodama recipes, Alpine's main and community index, and Flathub apps (installed with `flux install --flatpak <app id>`). |
| `flux info <package>` | Show a package's metadata, dependencies, and install status, from its kotodama recipe. For an installed Alpine package, shows what the package database knows (version, install date, source) without recipe-level detail. |
| `flux check [--files]` | Sync the local kotodama recipe repo and the Alpine package index, then report which installed packages (either source) have a newer version available, and which dependencies of `kira-*` packages are missing. Read-only: it never installs anything. `--files` also lists installed files you have modified since they were installed. |
| `flux upgrade` | Install whatever `flux check` found, in one batch. |
| `flux undo [-y]` | Put the packages back as they were before the last command that changed them. Run it again to go one step further back, up to three. Your own edits in `/etc` stay. What a package's scripts did and the `flux sys` commands are not undone. |
| `flux history [<number>]` | List what was installed, upgraded, removed and undone, and when. With a number, the packages that command changed. |
| `flux hold [<package>...]` / `flux unhold <package>...` | Leave a package exactly as it is, no install, upgrade or removal, until it is unheld. `flux hold` alone lists the held ones. |
| `flux why <package>` | Show the chain of packages that keeps a package installed, ending at what you installed by name. |
| `flux build [--cross] <package>` | Force a local build of a kotodama recipe, optionally against the configured cross sysroot. Alpine packages are never built locally. |
| `flux list [-a]` | List installed packages, sorted alphabetically, with their version and source. `-a` includes auto-installed dependencies. |
| `flux cache clean [--unused\|--all] [-y]` | Free space in the package cache `/var/cache/flux`. `--unused` (the default) keeps, for each installed package, its installed version and its current recipe version; `--all` removes every cached package and the build directory too. The Alpine index is always kept. |
| `flux version` | Print the installed flux version. |
| `flux sys check` | Report whether a newer flux, kira-base, or kernel release is available. Never changes anything. |
| `flux sys upgrade [flux\|base\|kernel] [-f]` | Update flux itself, the kira-base core image (musl, BusyBox, runit, eudev, curl), or the Shinigami kernel. With no target, all three in turn. `-f` redoes it even if already current. |
| `flux sys rollback base` | Bring back the kira-base that the last update replaced. The same command returns to the new one. Needs a reboot. |
| `flux sys clean kernel [--keep N] [-y]` | Remove old kernels beyond the newest N (default 2). The running kernel is never removed. |
| `flux checksum-backfill` | Record checksums for packages installed before modified-file tracking existed. |

Commands that change the system (`install`, `remove`, `autoremove`, `check`, `upgrade`, `undo`, `hold`, `unhold`, `build`) need root: run them with `sudo`.

## Exit codes

flux's exit codes are stable and will not be renumbered, which makes it safe to script against them directly.

| Code | Constant | Meaning |
|---|---|---|
| 0 | `FLUX_ERR_NONE` | Success |
| 1 | `FLUX_ERR_GENERAL` | General or unrecoverable error |
| 2 | `FLUX_ERR_USAGE` | Usage error: bad command or missing argument |
| 3 | `FLUX_ERR_NOT_FOUND` | Package not found |
| 4 | `FLUX_ERR_DEPENDENCY` | Dependency resolution failure |
| 5 | `FLUX_ERR_BUILD` | Build failure |
| 6 | `FLUX_ERR_CACHE` | Cache error: read, write, corruption, or a required cache that hasn't been synced yet |
| 7 | `FLUX_ERR_NETWORK` | Network error |
| 8 | `FLUX_ERR_PERMISSION` | Permission error, usually meaning the command needs root |
| 9 | `FLUX_ERR_CONTAINER` | Reserved, currently unused |
| 10 | `FLUX_ERR_SOURCE` | Invalid or unavailable source |
| 11 | `FLUX_ERR_KOTODAMA` | Malformed or unreadable recipe file |
| 130 | `FLUX_ERR_STOPPED` | Stopped with `Ctrl+C` |

## Examples

Install a package, skipping the confirmation prompt. `ripgrep` has no `kira-` prefix, so it's resolved against Alpine:

```sh
flux install -y ripgrep
```

Install several packages together, kotodama and Alpine names freely mixed. Dependencies are resolved and shown as one combined list before anything happens:

```sh
flux install kira-the-line ripgrep fd
```

If the Alpine index has never been synced yet, `flux install` on an Alpine-only name fails fast instead of fetching on its own:

```sh
sudo flux check    # syncs the Alpine index and the recipe repo
sudo flux install jq
```

Check what a package actually is before installing it:

```sh
flux info kira-the-line
```

See everything currently installed, including dependencies pulled in automatically, with each one's source:

```sh
flux list -a
```

Clean up anything that used to be a dependency and no longer is:

```sh
flux autoremove
```

Force a kotodama recipe to build from source instead of using the cache, useful when testing a recipe change:

```sh
flux build kira-the-line
```

## Where to go next

- [flux Overview](/flux/overview), for the design behind these commands.
- [Updating Kira](/flux/updating), for `check`, `upgrade` and `flux sys` in detail.
- [Writing a kotodama Recipe](/flux/kotodama-recipes), for `flux build` from a contributor's perspective.
