# Release Checklist

## Purpose

This document ensures consistency and quality before publishing a release.

## Checklist

- [ ] Update [CHANGELOG](changelog)
- [ ] Update the [Documentation Index](../index)
- [ ] Run `cargo test`
- [ ] Run `markdownlint "**/*.md"`
- [ ] Validate main examples in `examples/`
- [ ] Validate CLI (`lex`, `parse`, `check`)
- [ ] Review the [SPEC](../reference/spec) for inconsistencies
- [ ] Tag the version in Git (`vX.Y.Z`)
- [ ] Publish the release on GitHub
