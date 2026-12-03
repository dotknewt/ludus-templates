# Developing ludus-templates

This repository delivers `source.yml`, the README and the `templates`
submodule pointer. The templates themselves are developed in
[dotknewt/ludus-template-files](https://github.com/dotknewt/ludus-template-files);
follow its
[DEVELOPER.md](https://github.com/dotknewt/ludus-template-files/blob/main/DEVELOPER.md)
to change one.

## Working copy

```sh
git clone --recurse-submodules https://github.com/dotknewt/ludus-templates
```

In an existing checkout, run `git submodule update --init`.

## Update the templates pointer

After a template change is pushed to ludus-template-files, update the pointer
here as described in
[Changing a template](https://github.com/dotknewt/ludus-template-files/blob/main/DEVELOPER.md#changing-a-template).

## Template table

When a template is added, renamed or removed, or gains or loses a README,
update the template table in
[README.md](README.md) in the same pointer commit. Link the template's README
in the Guide column when it has one. Instructions for a single template
belong in that template's README, not in this repository.
