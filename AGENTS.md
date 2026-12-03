# ludus-templates

A templates-only Ludus source. `templates/` is a git submodule of
`dotknewt/ludus-template-files`; this repository holds only `source.yml`, the
README and the submodule pointer.

Before adding, changing, renaming or removing a template, read
[templates/AGENTS.md](templates/AGENTS.md) and follow its steps: the edit is
committed inside `templates/`, then the pointer is bumped here and in
`awesome-ludus`. If `templates/` is empty, run `git submodule update --init`.

When a template is added, renamed or removed, update the template table in
`README.md` in the same pointer commit.
