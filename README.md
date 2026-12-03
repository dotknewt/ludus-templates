# dotknewt ludus-templates

A templates-only [Ludus source](https://docs.ludus.cloud/docs/using-ludus/sources)
with the Packer templates used by the
[awesome-ludus](https://github.com/dotknewt/awesome-ludus) blueprints.
Each directory under `templates/` is one Ludus template.

The template files live in
[dotknewt/ludus-template-files](https://github.com/dotknewt/ludus-template-files),
mounted here as a git submodule at `templates/`. Ludus fetches submodules when
it registers a source.

## Quick start

Two templates fail to build until a role has been added first. Read their
guides before building them:
[no-commando-vm](https://github.com/dotknewt/ludus-template-files/blob/main/no-commando-vm/README.md)
and
[no-flare-vm](https://github.com/dotknewt/ludus-template-files/blob/main/no-flare-vm/README.md).
The Guide column in the [template table](#templates) links every template
that has its own instructions.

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

| Directory | Template name (`vm_name`) | Guide |
|---|---|---|
| `debian-13-x64-no-server` | `debian-13-x64-no-server-template` | - |
| `kali-rolling-x64-no-desktop` | `kali-rolling-x64-no-desktop-template` | - |
| `no-commando-vm` | `no-commando-vm-template` | [README](https://github.com/dotknewt/ludus-template-files/blob/main/no-commando-vm/README.md) |
| `no-flare-vm` | `no-flare-vm-template` | [README](https://github.com/dotknewt/ludus-template-files/blob/main/no-flare-vm/README.md) |
| `ubuntu-24.04-x64-no-desktop` | `ubuntu-24.04-x64-no-desktop-template` | - |
| `ubuntu-24.04-x64-no-server` | `ubuntu-24.04-x64-no-server-template` | - |
| `ubuntu-26.04-x64-no-desktop` | `ubuntu-26.04-x64-no-desktop-template` | - |
| `ubuntu-26.04-x64-no-server` | `ubuntu-26.04-x64-no-server-template` | - |
| `windows-11-22h2-x64-no-enterprise` | `windows-11-22h2-x64-no-enterprise-template` | - |
| `windows-11-23h2-x64-no-enterprise` | `windows-11-23h2-x64-no-enterprise-template` | - |
| `windows-11-24h2-x64-no-enterprise-tpm` | `windows-11-24h2-x64-no-enterprise-tpm-template` | [README](https://github.com/dotknewt/ludus-template-files/blob/main/windows-11-24h2-x64-no-enterprise-tpm/README.md) |
| `windows-11-25h2-x64-no-enterprise` | `windows-11-25h2-x64-no-enterprise-template` | - |
| `windows-server-2019-x64-no-standard-unpatched` | `windows-server-2019-x64-no-standard-unpatched-template` | - |
| `windows-server-2022-x64-no-standard` | `windows-server-2022-x64-no-standard-template` | - |
| `windows-server-2025-x64-no-standard` | `windows-server-2025-x64-no-standard-template` | [README](https://github.com/dotknewt/ludus-template-files/blob/main/windows-server-2025-x64-no-standard/README.md) |
| `windows-server-2025-x64-no-standard-tpm` | `windows-server-2025-x64-no-standard-tpm-template` | [README](https://github.com/dotknewt/ludus-template-files/blob/main/windows-server-2025-x64-no-standard-tpm/README.md) |

## Development

See [DEVELOPER.md](DEVELOPER.md) to work on this repository.

## History

This repository was split from `dotknewt/awesome-ludus` at commit `a057f78`,
keeping the history of `templates/`.
On 2026-12-03 the template files moved, with their history, to
`dotknewt/ludus-template-files`.

## License

[AGPL-3.0-or-later](LICENSE)
