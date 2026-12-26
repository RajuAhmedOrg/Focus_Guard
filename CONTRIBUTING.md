# Contributing to FOCUS GUARD

Thank you for helping improve a free, privacy-first tool. Contributions are welcome in Kotlin/Android development, UI/UX, Bengali and English language review, testing across devices, accessibility, and documentation.

## Before starting

1. Read `README.md`, `docs/PRD.md`, `docs/ARCHITECTURE.md`, and `docs/PRIVACY.md`.
2. Check existing issues and discussions before starting duplicate work.
3. For substantial changes, open an issue first and describe the problem, proposed solution, privacy impact, and test plan.
4. Do not submit secrets, personal usage data, API keys, signing keys, or private user information.

## Development principles

- Kotlin-first, native Android; Jetpack Compose and Material 3 for UI.
- Keep domain logic independent of Android framework classes where practical.
- Keep personal usage data on-device. No analytics, telemetry, ad SDK, account system, or cloud upload without a public project decision and explicit privacy review.
- Request the minimum permissions and explain why each is needed.
- Do not add `QUERY_ALL_PACKAGES` or an AccessibilityService without a documented necessity, policy review, and maintainer approval.
- Never claim that usage monitoring or app blocking is exact or impossible to bypass.
- UI copy must be respectful, non-shaming, and available in Bengali and English.
- Preserve stable message IDs across translations. Never silently translate or rewrite user-created messages.

## Suggested workflow

1. Discuss the change.
2. Implement a focused change on a branch.
3. Add or update unit/instrumentation tests.
4. Test on an emulator and, for monitoring/overlay changes, at least one physical device when possible.
5. Update documentation and localization.
6. Open a pull request describing behavior, screenshots where useful, permissions affected, test results, and known limitations.

## Commit and pull request guidance

Use concise commit messages, for example `feat: add app rule editor` or `fix: deduplicate session stage events`. Keep pull requests focused. Do not bundle unrelated formatting or dependency upgrades with feature work.

## License and contributions

By submitting a contribution, you agree that it is offered under the repository's GNU GPL-3.0-or-later license, unless a separate written agreement is made with the maintainer. Identify third-party code and assets and provide their source and license. Do not submit material you do not have the right to contribute.

## AI-assisted contributions

AI tools may be used, but contributors remain responsible for correctness, licensing, security, privacy, and testing. Disclose substantial AI assistance in the pull request. AI-generated code is not considered reviewed merely because a tool produced it.
