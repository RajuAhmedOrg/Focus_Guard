# FOCUS GUARD

**Take Control of Your Time.**

FOCUS GUARD is a free, privacy-first Android app designed to help people use their phones intentionally through configurable daily limits, continuous-session limits, thoughtful reminders, and local usage reports.

> **Project status:** Planning and repository bootstrap. The Android application is not yet a finished or production-ready product. Features described below are goals and must be validated on real devices.

## Principles

- Free to use; no paid tier planned.
- Public, community-contributable source code.
- Local-first: personal usage data stays on the device.
- No advertising, analytics SDK, tracking, account, or project-operated cloud backend.
- Bengali and English interface from the first public release target.
- Respectful, user-controlled interventions; no shame-based messaging.
- Honest about Android limitations: this app cannot guarantee unbypassable blocking.

## Planned features

- Select only the apps the user wants to manage.
- Per-app daily usage limits and continuous-session limits.
- A global daily active-screen-use budget.
- Configurable reminders, warning stages, and break prompts.
- Built-in Bengali/English message library and user-created messages.
- Daily, weekly, and monthly local reports.
- Light, dark, and system themes.

## Technology direction

Native Android, Kotlin, Jetpack Compose, Material 3, MVVM/Clean Architecture, Room, DataStore, Coroutines and Flow. Exact dependency and SDK versions will be pinned when the build scaffold is created and tested.

## Repository layout

```text
app/                 Android application module (being bootstrapped)
core/                Shared domain, data, monitoring and design foundations (planned)
feature/             Feature modules (planned)
docs/                Product, architecture, privacy, UX and roadmap documents
README.md
CONTRIBUTING.md
CODE_OF_CONDUCT.md
SECURITY.md
CONTRIBUTORS.md
LICENSE
```

## Getting started

The Android Studio project setup guide will be added to `docs/DEVELOPMENT_SETUP.md` after the initial build is verified. Do not treat the current scaffold as a runnable release build.

## Privacy

See [docs/PRIVACY.md](docs/PRIVACY.md). The project intends to process usage information on-device only. Android permissions will be requested only when needed, explained clearly, and remain revocable by the user.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md) before contributing.

## License

The project is licensed under **GNU GPL-3.0-or-later**. See [LICENSE](LICENSE). Third-party dependencies, fonts, icons, and other assets retain their own licenses; see the dependency notices that will be added before distribution.

## Project roles

- **Founder & Project Maintainer:** the project owner, responsible for final decisions, repository administration, release approval, and human review.
- **ChatGPT — AI Development Contributor:** AI-assisted drafting, architecture, code suggestions, tests, and documentation. AI output must be reviewed, tested, and accepted by a human maintainer. This label does not imply that an AI system is a legal person, account owner, or independent publisher.

## Important limitations

Android usage reporting and background execution vary by OS version and device manufacturer. Overlay access may be unavailable on some screens. Users can revoke permissions, force-stop, or uninstall the app. FOCUS GUARD will be a best-effort self-management tool, not a security lock or parental-control guarantee.
