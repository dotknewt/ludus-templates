# dotknewt ludus-templates

A templates-only [Ludus source](https://docs.ludus.cloud/docs/using-ludus/sources)
with the Packer templates used by the
[awesome-ludus](https://github.com/dotknewt/awesome-ludus) blueprints.
Each directory under `templates/` is one Ludus template.

The template files live in
[dotknewt/ludus-template-files](https://github.com/dotknewt/ludus-template-files),
mounted here as a git submodule at `templates/`. Ludus fetches submodules when
it registers a source. For a working copy, clone with submodules:

```sh
git clone --recurse-submodules https://github.com/dotknewt/ludus-templates
```

Change a template in that repository, then update the pointer here with
`git submodule update --remote templates` and commit it.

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
  --templates debian-13-x64-no-server-template,windows-server-2022-x64-no-standard-template
ludus templates build -n windows-server-2022-x64-no-standard-template
```

Run `ludus source add https://github.com/dotknewt/ludus-templates` without
`--all` or `--templates` to pick templates interactively. Pin an immutable
revision with `--ref <commit-sha>`.

Blueprints reference a template by its Packer `vm_name`, not by its
directory name.

## Templates

Names follow `<os>-<release>-<arch>-<locale>-<role/edition>[-<extra>...]`;
the locale is the keyboard layout; templates default to Norwegian (`no`).
Linux templates carry the major release only and track its latest point
release. `no-commando-vm` and `no-flare-vm` keep their original names.

| Directory | Template name (`vm_name`) |
|---|---|
| `debian-13-x64-no-server` | `debian-13-x64-no-server-template` |
| `kali-rolling-x64-no-desktop` | `kali-rolling-x64-no-desktop-template` |
| `no-commando-vm` | `no-commando-vm-template` |
| `no-flare-vm` | `no-flare-vm-template` |
| `ubuntu-24.04-x64-no-desktop` | `ubuntu-24.04-x64-no-desktop-template` |
| `ubuntu-24.04-x64-no-server` | `ubuntu-24.04-x64-no-server-template` |
| `ubuntu-26.04-x64-no-desktop` | `ubuntu-26.04-x64-no-desktop-template` |
| `ubuntu-26.04-x64-no-server` | `ubuntu-26.04-x64-no-server-template` |
| `windows-11-22h2-x64-no-enterprise` | `windows-11-22h2-x64-no-enterprise-template` |
| `windows-11-23h2-x64-no-enterprise` | `windows-11-23h2-x64-no-enterprise-template` |
| `windows-11-24h2-x64-no-enterprise-tpm` | `windows-11-24h2-x64-no-enterprise-tpm-template` |
| `windows-11-25h2-x64-no-enterprise` | `windows-11-25h2-x64-no-enterprise-template` |
| `windows-server-2019-x64-no-standard-unpatched` | `windows-server-2019-x64-no-standard-unpatched-template` |
| `windows-server-2022-x64-no-standard` | `windows-server-2022-x64-no-standard-template` |
| `windows-server-2025-x64-no-standard` | `windows-server-2025-x64-no-standard-template` |
| `windows-server-2025-x64-no-standard-tpm` | `windows-server-2025-x64-no-standard-tpm-template` |

## History

This repository was split from `dotknewt/awesome-ludus` at commit `a057f78`,
keeping the history of `templates/`.
On 2026-12-03 the template files moved, with their history, to
`dotknewt/ludus-template-files`.

## License

[AGPL-3.0-or-later](LICENSE)
