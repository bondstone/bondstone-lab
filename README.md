# bondstone-lab

Experimental packs, bridges, adapters and presets for [bondstone](https://github.com/bondstone/bondstone). Components are tried out here, in real projects, before they move to bondstone's library. Expect them to change. Each stays at a 0.x version for as long as it lives here.

| Component | Version | What it is |
| --- | --- | --- |
| [`glossary`](packs/glossary/pack.yaml) pack | 0.1.0 | One document per term that the project uses with a meaning of its own. A deprecated term names the accepted term that replaces it. |

## The plugin for writing components

`bondstone-author` is a Claude Code plugin with two skills: `bondstone-component`, which designs a pack, bridge, adapter or preset with you, writes it with its fixtures, and tests it until `bondstone pack test` passes, and `bondstone-try`, which adds a component from a git source such as this one to one of your projects and collects what gets in the way. Install it in Claude Code:

```text
/plugin marketplace add bondstone/bondstone-lab
/plugin install bondstone-author@bondstone-lab
```

The skills are plain Agent Skills in [`plugins/bondstone-author/skills/`](plugins/bondstone-author/skills/), which other agents can use as they are. They describe bondstone 1.0.0-rc.1; once they have proven themselves, they move to bondstone.

## Use it in a project

List this repository under `sources` in the project's `.bondstone/profile.yaml`, and name the components that you want:

```yaml
sources:
  - git: https://github.com/bondstone/bondstone-lab.git
    ref: main
packs:
  - glossary@^0.1
```

Then pin it, and commit what this writes:

```sh
bondstone update
git add .bondstone/pins.yaml
```

`bondstone update` fetches this repository, and pins it at a commit and each component at its version, with a fingerprint, in `.bondstone/pins.yaml`. After that, every command works offline at that commit, whatever happens on `main`: the project takes a newer version only when someone runs `bondstone update` again and commits the change of the pins. To take only tested states, use a tag instead of `main` as `ref`.

A fresh clone, and CI, fetch what is pinned and move no pin, before they check:

```sh
bondstone update --restore
```

bondstone looks for each component first in the project's own `.bondstone/`, then in the sources in the order listed, then in the installed library, and takes the first copy whose version fits the range. `bondstone packs` shows which copy is in use.

## Add a component

A component is a folder of `packs/`, `bridges/`, `adapters/` or `presets/`, laid out as in bondstone's [format reference](https://github.com/bondstone/bondstone/blob/main/docs/format.md). With the plugin installed, ask Claude for it: the skill `bondstone-component` takes these steps with you.

By hand:

1. Write its manifest at version `0.1.0`, with `engine: ^1.0`, and a template for each document type of a pack.
2. Give every rule a fixture that breaks it, and give the component one fixture that passes, in `fixtures/<name>/`.
3. Run the fixtures, with bondstone and its library installed:

   ```sh
   bondstone pack test packs/* bridges/* adapters/* presets/*
   ```

   CI runs them on every pull request and on every push to `main` (`.github/workflows/test.yml`).
4. Add the component to the table above.

A fixture takes the component it tests, and the other components of this repository, without pins; any other component comes from the installed library. A fixture cannot take components from a git source.

Raise the minor version for a change that breaks projects that use the component, such as a new rule or a renamed type, and the patch version for any other change, so that `^0.1` keeps a project's check stable.

## Move a component to bondstone

Once a component has proven itself in real projects:

1. Copy its folder, with its fixtures, to `library/` in bondstone, at version `1.0.0`, and release it in a library version.
2. Remove it here, in a change that names the release.
3. In each project, change the range to `^1.0`, remove the source from `sources` if nothing else is taken from it, and run `bondstone update`. It reports `moved pack <name> 1.0.0, now from the library`, which the change of `.bondstone/pins.yaml` shows for review.

## License

[MIT](LICENSE)
