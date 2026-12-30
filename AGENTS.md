# Agent guide

This checkout owns the esp-blood host tools and command launcher.
Begin with `git status --short --branch` and preserve unrelated edits.

## Scope and validation

Use host Blood 0.0.27 for all command implementations. Keep the shell launcher
limited to bootstrapping and caching first-party Blood packages. Keep register
maps, chip code, hardware profiles and application logic in their own repositories.
Use the [local checks](README.md#checks) and test changes against the pinned
consumer repositories before updating their locks.
## Work in small verified steps

Follow the [pstack feature playbook](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/poteto-mode/playbooks/feature.md)
within the owner's authorization.

1. Write the acceptance check first. Identify prerequisites, independent tasks,
   shared writes, and the smallest change each reviewer can verify.
2. Separate compiler, SDK, board, application, and test changes. Assign a
   single owner to shared build configuration and dependency locks.
3. Run the smallest relevant checks. Review the actual product of each stage.
   Record design decisions and their evidence in `docs/decisions.tsv`.
4. Review staged changes. Use the [commit rules](CONTRIBUTING.md). Use English
   for all commit messages, source, and engineering documents. Keep the two
   README files in sync. Only commit authorized work.
5. Stop at local review while private. Never push, post an issue, open a public
   PR, change visibility, or publish without explicit authorization.

Keep private logs, toolchains, binaries and device identifiers out of Git.
Separate host, build, emulation and physical observations. Device operations
need explicit current authorization and a confirmed target and interface.
Never erase by default. Follow the [private terms](LICENSE.md).
