# dotknewt ludus-templates

A templates-only [Ludus source](https://docs.ludus.cloud/docs/using-ludus/sources)
with the Packer templates used by the
[awesome-ludus](https://github.com/dotknewt/awesome-ludus) blueprints.
Each directory under `templates/` is one Ludus template.

## Prerequisites

`no-commando-vm` and `no-flare-vm` run Bad Sector Labs roles during the build.
Add those roles as the Ludus user that builds the templates first:

```sh
ludus ansible role add badsectorlabs.ludus_commandovm
ludus ansible role add badsectorlabs.ludus_flarevm
```

## Quick start

```sh
# Register the source and install all of its templates
ludus source add https://github.com/dotknewt/ludus-templates --all

# Registering does not build; build the images separately
ludus templates build
```

To install and build only some templates:

```sh
ludus source add https://github.com/dotknewt/ludus-templates \
  --templates no-debian-13-x64-server-template,no-windows-server-2022-x64-template
ludus templates build -n no-windows-server-2022-x64-template
```

Run `ludus source add https://github.com/dotknewt/ludus-templates` without
`--all` or `--templates` to pick templates interactively. Pin an immutable
revision with `--ref <commit-sha>`.

Blueprints reference a template by its Packer `vm_name`, not by its
directory name.

## Templates

| Directory | Template name (`vm_name`) |
|---|---|
| `no-commando-vm` | `no-commando-vm-template` |
| `no-debian-13-x64-server` | `no-debian-13-x64-server-template` |
| `no-flare-vm` | `no-flare-vm-template` |
| `no-kali-2024.4-x64-desktop` | `no-kali-2024.4-x64-desktop-template` |
| `no-kali-2026.2-x64-desktop` | `no-kali-2026.2-x64-desktop-template` |
| `no-ubuntu-24.04.2-x64-desktop` | `no-ubuntu-24.04.2-x64-desktop-template` |
| `no-ubuntu-24.04.2-x64-server` | `no-ubuntu-24.04.2-x64-server-template` |
| `no-ubuntu-26.04.1-x64-desktop` | `no-ubuntu-26.04.1-x64-desktop-template` |
| `no-ubuntu-26.04.1-x64-server` | `no-ubuntu-26.04.1-x64-server-template` |
| `no-windows-11-22h2-x64-enterprise` | `no-windows-11-22h2-x64-enterprise-template` |
| `no-windows-11-23h2-x64-enterprise` | `no-windows-11-23h2-x64-enterprise-template` |
| `no-windows-11-24h2-x64-enterprise-tpm` | `no-windows-11-24h2-x64-enterprise-tpm-template` |
| `no-windows-11-25h2-x64-enterprise` | `no-windows-11-25h2-x64-enterprise-template` |
| `no-windows-server-2019-x64-no-security-updates` | `no-windows-server-2019-x64-no-security-updates-template` |
| `no-windows-server-2022-x64` | `no-windows-server-2022-x64-template` |
| `no-windows-server-2025-x64-tpm` | `no-windows-server-2025-x64-tpm-template` |
| `no-wintest` | `no-wintest-template` |
| `win2025-server-x64-us-standard` | `win2025-server-x64-us-standard-template` |
| `windows-11-24h2-x64-enterprise-tpm-us` | `windows-11-24h2-x64-enterprise-tpm-us-template` |
| `windows-11-25h2-x64-enterprise-us` | `windows-11-25h2-x64-enterprise-us-template` |

## History

This repository was split from `dotknewt/awesome-ludus` at commit `a057f78`,
keeping the history of `templates/`.

## License

[AGPL-3.0-or-later](LICENSE)
