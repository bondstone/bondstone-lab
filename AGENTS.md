# Working on bondstone-lab

This repository holds experimental bondstone components, in `packs/`, `bridges/`, `adapters/` and `presets/`, and the Claude Code plugin `bondstone-author`, in `plugins/bondstone-author/`, which `.claude-plugin/marketplace.json` offers. Both are tried here before they move to bondstone.

## Components

Write and change a component as `plugins/bondstone-author/skills/bondstone-component/SKILL.md` says, whether or not the plugin is installed: its reference of the format is `format.md` beside it. Every component here stays at a 0.x version. After a change, run its fixtures with bondstone and its library installed:

```sh
bondstone pack test packs/* bridges/* adapters/* presets/*   # only the folders that exist
```

and add or update its line in the table of `README.md`. A component that moves to bondstone is removed here in a change that names the bondstone release that has it.

## The plugin

- The skills are plain Agent Skills, one folder with a `SKILL.md` each, in `plugins/bondstone-author/skills/`. Write them for any agent: they name bondstone commands and files, never a tool of one agent.
- `format.md` is a copy of `docs/format.md` of bondstone at the tag `v<BONDSTONE_VERSION>`, the version that `.github/workflows/test.yml` tests with, byte for byte. When that version changes, copy it again and change the version that `SKILL.md` names; CI fails while they differ.
- Raise `version` in `plugins/bondstone-author/.claude-plugin/plugin.json` with every change of the plugin that should reach those who installed it.
- `claude plugin validate .` and `claude plugin validate plugins/bondstone-author` must pass.

## CI

`.github/workflows/test.yml` runs the fixtures of every component, checks that both manifests are valid JSON with the keys Claude Code needs, and that `format.md` is the reference at the tested version. It installs the bondstone named by `BONDSTONE_VERSION`.
