# Releasing and Versioning

This page records how heartbeat is versioned and what the repository history
shows about how releases were made. It describes only what is recorded in
`CHANGELOG.md` and Git history. Anything that is not recorded is listed as a
gap at the end.

## Versioning rules

`CHANGELOG.md` states that the format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and that the project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The
README also says versions come from Git tags and gives
`git describe --tags --always` to read the current one.

Version 2.0.0 had three breaking changes: the module path, `Handler` returning
an `http.Handler`, and the `utc_date_time` key. See
[Migrating from v1](Migrating-from-v1) for the upgrade steps.

## The v2 module path

Go requires a module at major version 2 or higher to carry the major version
in its path. The `go.mod` of this repository starts with:

```text
module github.com/twistingmercury/heartbeat/v2
```

So v2 consumers import `github.com/twistingmercury/heartbeat/v2`, and the
CHANGELOG lists the path change as a breaking change in 2.0.0. The v1 line
used the path without the suffix.

## CHANGELOG entry format

Each release has a heading of the form `## [X.Y.Z] - YYYY-MM-DD`, for example
`## [2.0.0] - 2026-10-15`. Under it, entries are grouped by type. The groups
used in the file include `Added`, `Changed`, `Deprecated`, `Fixed`, `Improved`,
`Removed` and `Security`. Breaking changes are marked with a bold
**Breaking:** prefix on the entry.

Work that has not shipped goes under a `## [Unreleased]` heading. The commits
that cut v2.0.0 and v2.0.1 show how it is promoted: each renamed that heading
to the dated version heading (`## [2.0.1] - 2026-10-15` for v2.0.1).

## What the history shows about cutting a release

For v2.0.0, `git log` shows:

- A commit titled "Release v2.0.0" whose only change is renaming the
  `[Unreleased]` heading in `CHANGELOG.md` to `[2.0.0] - 2026-10-15`.
- A tag named `v2.0.0` pointing at that commit. It is an annotated tag whose
  message is `v2.0.0`, and it carries an SSH signature.
- Both exist on the `origin` remote. The Dependabot merges that followed came
  after the tag.

### How v2.0.1 was cut

For v2.0.1, `git log` and the tag show:

- A commit titled "Release v2.0.1" that renamed the `[Unreleased]` heading in
  `CHANGELOG.md` to `[2.0.1] - 2026-10-15` and changed the version line in
  `README.md` from v2.0.0 to v2.0.1. It is on the pull request branch, as the
  second parent of the merge commit.
- Pull request #20 merged with a merge commit (c4fc517).
- The tag `v2.0.1` points at that merge commit. It is annotated, its message
  is `v2.0.1`, and it carries an SSH signature that `git tag -v` reports as
  good.
- A GitHub release titled "v2.0.1: Stop echoing dependency URLs in parse
  errors" is published for the tag.

This is a record of what was done, not a required procedure. The release
commit reached `main` through the pull request, not by a direct push.

### Tags in general

The tags are named `vX.Y.Z`, except `0.9.2`, which has no `v` prefix. Of the
tags, `v0.9.0`, `v1.1.0` and `v1.2.0` are lightweight rather than annotated;
`v2.0.0` and `v2.0.1` are annotated and SSH-signed.
Earlier releases were not cut the same way each time. For example, `v1.2.0`
points at a merge commit (pull request #15) that followed a commit titled
"Bring docs in line with the code and prepare 1.2.0".

From the two most recent releases, the pattern is:

1. Rename the `[Unreleased]` heading in `CHANGELOG.md` to a dated version
   heading.
2. Commit that change as "Release vX.Y.Z". For v2.0.1 this included the
   README version line and went through a pull request.
3. Tag the commit `vX.Y.Z`. For v2.0.1 the tag is on the merge commit.
4. Publish a GitHub release for the tag. Releases exist for v2.0.0 and v2.0.1,
   titled `vX.Y.Z: <summary>`.

The steps above are inferred from history. The repository has no document
that lists them.

## Gaps

These parts of the process are not recorded anywhere in the repository:

- The commands used to create and push the tag, including whether the SSH
  signature is expected for every release. Both recent tags have one.
- Whether `make build` or CI must pass before tagging. CI runs on pushes and
  pull requests to `main`, but no file ties it to a release.
- How the choice of major, minor or patch is made beyond the Semantic
  Versioning statement in the CHANGELOG.
- Whether a GitHub release is expected for every tag. They exist for v2.0.0
  and v2.0.1; the CHANGELOG and workflows do not mention GitHub releases.

If you maintain the project and want this page to say more, record those
steps in the repository first and then update this page.
