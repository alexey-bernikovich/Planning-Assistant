# Versioning

This package uses Semantic Versioning with three numbers: `MAJOR.MINOR.PATCH`. The root `VERSION` file is the authoritative package version. Read it directly; never infer a version from file contents.

Git tags use a `v` prefix, for example `v0.1.0`. Write the bare version (`0.1.0`) in text, changelogs, and release notes.

## Before 1.0.0

The package is still at `0.x`: its structure and instructions may change while it is being validated on real projects. While the major version is `0`:

- **MINOR** (`0.1.0` -> `0.2.0`) — new capabilities, new or changed package contracts, and backward-incompatible changes.
- **PATCH** (`0.1.0` -> `0.1.1`) — backward-compatible fixes and clarifications that do not add capabilities or change expected behavior or the package contract.
- **MAJOR** is reserved for `1.0.0` and later breaking changes.

In other words, while at `0.x`, anything that changes how a future project package is structured or how the assistant is expected to behave bumps MINOR. Only safe fixes bump PATCH, and only when such a fix is released as a separate version (see "When to tag" below).

## What counts as the package contract

A change affects the contract when it changes any of the following:

- the required files and folders of the assistant package (`README.md`, `AGENTS.md`, `SKILL.md`, `config.yaml`, `GLOSSARY.md`, `glossary.ru.md`, `steps/`, `references/`, `templates/`, `base-skills/`, `skills/planning-assistant/`, `Planning/`);
- the stage route, the stage file names used for `planning/` result files, or the required step sections (`Goal`, `Questions`, `What to record`, `Completion criteria`, `Save to`);
- the keys, types, allowed values, and meaning of settings in `config.yaml` and `planning/settings.yaml` (fixing a default value without changing the meaning of the key is PATCH);
- the working folder layout (`Planning/<project>/planning/` with `progress.md`, `settings.yaml`, and stage result files);
- the future project package layout, including `solution/`, scope assignments and reports, or the required sections of its `AGENTS.md`;
- task IDs, task-card fields, the result block, the plan table columns, or task status values and their location in `plan/plan.md`;
- the base-skill layout (`base-skills/<skill>/SKILL.md`) or the rule that copies base skills into `skills/` of every future project package.

Changes that do not affect the contract include typo fixes, clearer wording with the same meaning, added examples, and links to more detailed explanations. The sort order of file names in `steps/` is not part of the contract: stage order is defined by the route in `AGENTS.md` and the stage table in `progress.md`.

## Classification table

| Change | Version bump (0.x) | Version bump (1.0.0+) |
| --- | --- | --- |
| Typo, wording clarification, broken link, small template correction without changing fields or sections | PATCH | PATCH |
| New base skill, new optional stage, new optional setting, new template, new optional field or section | MINOR | MINOR |
| Change to a required file, stage, setting meaning or format, task-card field, plan column, status model, or copy rule; renaming or moving a contract file; removing a setting | MINOR | MAJOR |
| Change that breaks existing future project packages or requires users to edit them | MINOR | MAJOR |

When an update contains several kinds of changes, use the highest required bump.

## Examples

- Fix a broken link in `README.md` or clarify a sentence in `steps/03-scenarios-and-requirements.md`: **PATCH** (`0.1.1`).
- Fix the default `destination_path` in `config.yaml` (for example, replace a machine-specific absolute path with a portable relative path) and clarify how it is resolved: **PATCH** (`0.1.1`) when the key and its purpose stay the same.
- Add a new base skill under `base-skills/` or add a new optional setting to `config.yaml`: **MINOR** (`0.2.0`).
- Move task status from task cards to `plan/plan.md` (Q79), add the base-skill copy rule and `skills/` folder, or change the plan table columns: **MINOR** while at `0.x` (`0.2.0`); **MAJOR** after `1.0.0`.
- Rename or remove a required template file, or remove `keep_planning_folder`: **MINOR** while at `0.x`; **MAJOR** after `1.0.0`.

## When to release 1.0.0

Release `1.0.0` when the package has been validated by at least one real planning project: the full route was completed, stage 7 assembled a self-contained future project package, the base skills were copied into `skills/`, and the package could be used by an implementation agent without manual repairs. After `1.0.0`, use the standard SemVer rule: breaking changes bump MAJOR, backward-compatible additions bump MINOR, and fixes bump PATCH.

## When to tag

A tag marks a released version, not every commit or every fix. A version exists only when it has a tag. Do not tag intermediate commits or individual fix commits.

- While at `0.x`, tag every MINOR release (`v0.1.0`, `v0.2.0`, `v0.3.0`, ...). These are the milestones that add capabilities or change the package contract.
- Tag a PATCH release (`v0.1.1`, `v0.2.1`, ...) only when the fix must be shipped as a separate version, for example because someone already uses the package and needs the fix now. If there is no such need, leave fixes as ordinary commits; they will be included in the next MINOR release. Do not create a release just for a typo or a small clarification.
- After `1.0.0`, tag every published release (`v1.0.0`, `v1.1.0`, `v1.1.1`, ...), because users pin versions.
- Never move or delete a published tag. If a release turns out to be wrong, publish a new PATCH version instead.
- The PATCH bump rule describes how to number a fix if it is released; it does not require releasing every fix.

## Release checklist

1. Review the changes since the last release tag and decide whether the update is worth releasing now (see "When to tag").
2. Classify the update using the table above and choose the new version.
3. Update `CHANGELOG.md` with the release changes and migration guidance. Update `VERSION` to the new version.
4. Update the README version display and any other version references in the repository.
5. Commit the release and create an annotated tag `vX.Y.Z` (for example, `v0.2.0`).
6. Push the commit and the tag to GitHub.
7. Create a GitHub Release for the tag with short release notes. Mark `0.x` releases as pre-releases until `1.0.0`.

## Quick decision guide

1. Is there already a published release? If not, the first release is `0.1.0`; do not bump from an unreleased version.
2. Is the update worth releasing now? While at `0.x`, fixes that add no capabilities can wait and ship with the next MINOR release; tag a PATCH release only when the fix is needed separately.
3. Does the update add a capability or change the package contract? Use MINOR while at `0.x` (MAJOR after `1.0.0`).
4. Is it only a fix or clarification with the same behavior and contract? Use PATCH for the release number, and tag it only if you are actually publishing that release.
