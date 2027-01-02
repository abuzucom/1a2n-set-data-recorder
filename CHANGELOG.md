# Changelog

This file documents notable project changes.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] (2027-01-01)

### Changed
- Adopt `abuzucom/agents` v2.92.0. The set covers the policy, its copies,
  the hooks, the checkers, the skills, the policy tests, and five workflows.
  `docs/template-drift.md` lists the local differences.
- Review pull requests with `abuzucom/agents-personas` v1.19.1. The foucault,
  euler, and freeman reviews run on every pull request. The adorno, generay,
  and havel reviews run on a label.

### Added

- Added a Roadmap section to the README. It links the task index in the
  GitHub issues.
- Added the `abuzucom/agents` policy and enforcement integration.
- Added the Go CDJ session server foundation and static user interface.
- Added session JSONL history, Pro DJ Link device state, and recording metadata.
- Added DJ-focused setup, workflow, storage, safety, and integration guidance.

### Fixed

- Restored the handoff rules in the README. The policy tests check this text.
