# First Boot

## What happens

- **A server** boots straight to a ZSH shell, logged in as the user you created during installation.
- **The Line or Sleex** boots to a graphical login screen (greetd). Log in and it hands off to the desktop you chose during installation. There is no separate login manager to configure yourself, it works out of the box.

## Update the system

The very first thing worth doing on any fresh install is bringing flux's package sources up to date:

```sh
sudo flux check
flux sys check
```

The first syncs the local kotodama recipe repository and the Alpine package index and reports package updates, the second checks whether a newer flux, kira-base, or kernel release is available. Neither installs anything on its own, they only tell you what is available. See [Updating Kira](/flux/updating) for the full picture.

## Look around

A few things worth trying right away:

```sh
fetch
```

Prints a system information summary: distribution info, shell, uptime, and the Kira color palette. It is not run automatically on login, so run it whenever you want it.

```sh
flux list
```

Lists every package currently installed. Add `-a` to include packages that were pulled in automatically as dependencies rather than installed by name.

```sh
flux search <term>
```

Searches Kira's recipes, Alpine's packages and Flathub. An app found only on Flathub (VS Code, for example) installs with `sudo flux install --flatpak <app id>`.

## Install what you need

Kira's base install is intentionally minimal. Whatever you need beyond the default tools, install with flux:

```sh
sudo flux install <package>
```

If you write code, look at the `kira-devkit-*` packages, they bundle a whole language toolchain in one install. See [Shell and Developer Tools](/shell-and-tools) for details.

## Log in from another computer

SSH is installed but off on a new system. Turn it on in Settings › Network (The Line), or from a terminal:

```sh
sudo rm /etc/sv/sshd/down
sudo sv up sshd
```

It stays on after a restart. The desktops also come with a firewall that lets in SSH and little else: to open a port for something of your own, add a rule in `/etc/kira-firewall.d` (its `README` has an example), or stop it with `sudo sv down firewall`.

## Inspect what is running

Because Kira is transparent by default, nothing about the running system is hidden behind a generated config or a binary you cannot read:

- Installed package metadata lives under `/var/lib/flux/installed/<package>/`.
- runit services live under `/etc/sv/`, and `sv status /etc/sv/<name>` tells you exactly what is running. See [Init System](/architecture/init-system).
- The running kernel configuration is inspectable at `/proc/config.gz`.

## Where to go from here

- [flux command reference](/flux/commands), for the full package manager toolkit.
- [System Overview](/architecture/overview), for how the pieces of Kira fit together.
- [Troubleshooting](/troubleshooting), if something does not work the way you expect.
