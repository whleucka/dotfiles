---
name: jackout
description: Cut a release, from checks through tag and published notes. Use when the user types /jackout or asks to cut, tag or publish a release.
---
Release the current project. The argument, if any, is the version.

1. Read the project's `CLAUDE.md` or `AGENTS.md`. Its release steps override these. For Hashiru, use the `hashiru` skill.
2. Stop and report if the tree is dirty, the branch is not the release branch, or it is behind or ahead of its remote.
3. Run the project's tests and check CI for this commit. Stop on any failure.
4. List the commits since the last tag. If they touch save or wire formats, auth or migrations, or are large, and nothing has reviewed them, suggest `morpheus` and wait for the answer.
5. Pick the version the project's way, and draft notes in the style of the last release (`gh release view`). Include what users must do to upgrade.
6. Show the version and notes, and ask before tagging. Tagging and publishing need a yes.
7. Tag, push the tag, publish, and confirm the release exists. Report its URL.
