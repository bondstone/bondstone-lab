---
name: bondstone-try
description: Use when the user asks to try a bondstone component from a git source, such as bondstone-lab, in one of their repositories, or to stop using one. Says how to add the source and the component, what to ask before pinning, and how to collect what the trial shows.
---

# Trying a component from a git source

A repository that has `.bondstone/profile.yaml` can take packs, bridges, adapters and presets from git repositories that its profile lists under `sources`. A trial adds one, lives with it for a few real changes, and ends either with the component kept, with what went wrong reported to where it came from, or with the component removed.

## Steps

1. **See where the repository stands.** Without `.bondstone/profile.yaml`, stop: setting bondstone up is the `bondstone` skill's task, and only when the user asks. Run `bondstone check` and note how many errors and warnings there are before the trial, so that what the component adds can be told apart.
2. **Agree on the change with the user**: the source's URL, its `ref` (a tag takes only tested states; a branch such as `main` takes the newest each time the pins move), the component and its range, such as `glossary@^0.1`.
3. **Change the profile**: add the source under `sources`, in the place in the list that the user wants, since bondstone takes each component from the first place that holds a version that fits, the repository's own `.bondstone/` first and the installed library last; and add the component to `packs`, `bridges`, `adapters` or `extends`.
4. **Ask before pinning.** `bondstone update` fetches the source and pins it at a commit, and every component taken from outside the repository at its version, in `.bondstone/pins.yaml`. It moves pins, so run it only when the user agrees. To pin only the new component and keep every other pin, give its name: `bondstone update <name>`. Show the user the lines it writes.
5. **See what the component asks.** Run `bondstone gen`, which writes its views, then `bondstone check`. Explain each new violation with `bondstone explain <rule>`. Ask the user whether to fix the documents, or, for violations that existed before in substance, to record them with `bondstone baseline`. Record nothing, and lower no severity, until they say so.
6. **Commit** the profile, the pins and the views as one change. Its CI needs to fetch the source: a CI job that checks the repository runs `bondstone update --restore` before `bondstone check`, which fetches the pinned commit and moves no pin, and, for a private source, needs credentials that git already uses, such as a deploy key.
7. **Collect what gets in the way**, during the trial: a rule that fires where it should not, a hint that does not say what to do, a template that is hard to fill in, a type or field that is missing. When the user agrees, report each to the source, for bondstone-lab as an issue of `bondstone/bondstone-lab`, with the component's version, what happened and what was expected.

## Ending a trial

To stop using a component, remove it, and the source when nothing else is taken from it, from the profile, and run `bondstone update` when the user agrees: it removes their pins. Then run `bondstone gen`, which deletes the views that no component makes any more, and `bondstone check`. A component that moved to bondstone's library is taken from there once the range fits the library's version and the source no longer holds it or no longer comes first: `bondstone update` then writes `now from the library`.
