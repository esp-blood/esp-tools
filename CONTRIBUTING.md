# Contributing during private development

Keep work local to an authorized checkout. Start each change with one observable
outcome. Include a failing case for a defect and a regression test for the fix.
Finish one verifiable unit before committing it. Review the staged diff and
run `git diff --cached --check`.

## Commit messages

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
in English throughout. Write a lowercase imperative subject of at most 72
characters without a final period. Separate the body with a blank line. Explain
the reason, risk, and migration path for a breaking change. For example,

```text
fix(build): reject an incomplete library before linking
```

Put this checkout’s `bin` directory on `PATH`. The hook needs host Blood 0.0.27.
Enable the local check with `git config --local core.hooksPath .githooks`.
It checks the envelope and rejects Han characters. Review the language and mood
manually. Keep one intent per commit. Include a scope for a package change.

## Review

Use the [review template](.github/PULL_REQUEST_TEMPLATE.md) locally. Record
the exact checks and missing evidence. For hardware changes, include a source
revision and separate host, image, and physical observations. The owner decides
when to publish. Keep private reports, logs, device identifiers, credentials,
and binaries out of Git. Follow the [license review](docs/licensing.md) for imports.
