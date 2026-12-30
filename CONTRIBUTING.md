# Contributing

Open a focused pull request against `main`. Describe the behavior you expect,
the change you made and how to reproduce the result. Include a failing case
for a defect and a regression test for the fix. Review the staged diff and run
`git diff --cached --check` before committing.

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

Follow the [pull request template](.github/PULL_REQUEST_TEMPLATE.md).
List the checks you ran and identify any gaps. For hardware changes, cite
the source revision and separate host, emulator and device results.
Keep credentials, device identifiers, raw captures and builds out of Git.
Use the [security policy](SECURITY.md) for sensitive reports.

## Licensing

Submit only material you have the right to contribute. By submitting an
original contribution you agree to license it under either MIT or Apache-2.0
at the recipient's option. Identify third-party material and include its
upstream revision, license, notices and a summary of changes. Follow the
[license review](docs/licensing.md) for imports.
