---
name: bondstone-component
description: Use when the user asks to create or change a bondstone pack, bridge, adapter or preset, or a fixture of one, wherever it lies: in a source of components such as bondstone-lab, in a repository's own .bondstone/ folder, or in bondstone's library. Says what to read, how to design the component with the user, and how to test it until the engine agrees.
---

# Writing a bondstone component

A component is a folder named as the component, below `packs/`, `bridges/`, `adapters/` or `presets/`: of a git source of components, of a repository's `.bondstone/`, or of bondstone's `library/`. Do not write one from memory. The engine is the judge of every file: write a little, run it, and read what it says.

## What to read first

1. **The format.** [format.md](format.md), beside this file, is the reference for every manifest, rule, view and fixture, as bondstone 1.0.0-rc.1 reads them. Read the sections of the kind you write in full, and sections 7, 8 and 13 for any pack or bridge. The engine cannot tell its own version: when the user runs another version of bondstone, read the reference at `https://github.com/bondstone/bondstone/blob/v<version>/docs/format.md` instead, and say which you read.
2. **Examples.** The installed library lies at `<prefix>/share/bondstone/library`, where `<prefix>` is the folder above the one that holds the `bondstone` that `PATH` finds; `bondstone packs` names it on its first line. Its `packs/adr`, `packs/bug`, `bridges/adr-capability` and `presets/starter` are complete, fixtures included. Copy their shape: how descriptions, hints and templates are written, and how fixtures are laid out.
3. **What exists.** `bondstone packs` lists every component of the installed library and of the sources that the current repository lists. Read those close to the need before you design a new one.

## Steps

1. **Ask about the need**, before writing anything: which documents the user's projects have or should have, what goes wrong with them today, and an example of a good one and of a bad one. Ask at most three questions at a time. When an existing component already holds most of it, propose to use it, to configure it with a preset (severities, the profile's own rules), or to add a bridge, before a new pack.
2. **Choose the kind.** A **pack** declares document types, links between them, rules and views. A **bridge** links the types of packs to each other through roles, and adds rules and views over those links; it declares no types. A **preset** chooses packs, bridges and adapters, and sets severities, locks and rules of its own. An **adapter** reads the files of another tool, such as Spec Kit, as documents, without changing them. Say which you chose and why, in one sentence.
3. **Write the manifest.**
   - `version: 0.1.0` for a new component outside bondstone's library, and `engine: ^1.0`. In bondstone's library, follow its `AGENTS.md`.
   - Give every type, field, link and rule a `description` that says what it is and when to write it. `bondstone explain` shows these to users and to their agents, who know nothing else about the component.
   - Give every rule a `hint` that says exactly what to change, filling in `{node}` and the other placeholders that its requirement provides. Never let a hint lead into breaking another rule; when only the user can decide, the hint says to ask them.
   - Give a rule a `fix` only when one bondstone command resolves it. A fix never waives, pins or records known violations.
   - Prefer few rules that matter to many that nag. Start a rule that is a matter of taste at `warn`.
4. **Write a template** for each document type of a pack, in `templates/<type>.md`: every section that the type requires, each holding a placeholder `{{ ... }}` that says how to write that part well, as the library's templates do.
5. **Write the fixtures**, in `fixtures/<name>/`, each with a `fixture.yaml` and a `head/` that holds a whole small repository, with its own `.bondstone/profile.yaml` that names the component:
   - one named `passes`, with realistic documents of every type and `expect: []`;
   - one for each rule, named after what it shows, whose documents break that rule and nothing else, and whose `expect` lists exactly those violations, with `detail` where the rule gives one;
   - for a lifecycle with `steps` or `new`, fixtures with a `base/` and a `message`, which show a step and a starting status that are refused (`history.step`, `history.new-status`).

   Use one small example domain for every fixture of a component, so that they read as one project. Never make a fixture pass by lowering a severity in its profile.
6. **Test until the engine agrees.** From the folder that holds `packs/` and the other kinds:

   ```sh
   bondstone pack test packs/<name>        # or bridges/<name>, presets/<name>, adapters/<name>
   ```

   A configuration error points at the manifest; a fixture that fails shows the diagnostics it got and those it expected. Fix the component or the fixture, whichever is wrong, and run it again until every fixture passes.
7. **Try it as a user would**, in a scratch folder outside every repository: `git init`, copy the component to `.bondstone/<kind>s/<name>/`, write a profile that names it, and run `bondstone profile check`, `bondstone explain` on each type and rule, `bondstone new` for each type, `bondstone gen` and `bondstone check`. Read what a user would read: the new documents, the view, every message and hint. Rewrite what reads badly, and test again. Delete the scratch folder afterwards.
8. **Report** what the component asks of a repository, in a few sentences a user could read, the fixtures and that they pass, and what the trial showed.

## Changing a component that exists

Read its fixtures first: they say what it promises. Raise the minor version for a change that can fail a repository that passed before, such as a new rule, a stricter requirement or a renamed type, field or link, and the patch version for any other change, so that the ranges of the repositories that use it (`^0.1`, `^1.0`) keep their checks stable. Add or change a fixture for every changed rule.

## Never without the user

- Run `bondstone update` in a repository, which moves its pins and changes the rules it is checked with.
- Publish, tag or push a component.
- Remove or loosen a rule of a component that repositories already use.
