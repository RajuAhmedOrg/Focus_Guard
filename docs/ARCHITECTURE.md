# Architecture

## Architecture direction
Native Android Kotlin application using Jetpack Compose and Material 3. Prefer MVVM at the presentation boundary and Clean Architecture dependency direction: presentation → domain; data and Android platform adapters implement domain interfaces. Keep business rules testable without Android framework dependencies.

## Planned layers
- `app`: application class, navigation host, dependency wiring, manifest and app-level lifecycle.
- `core/domain`: entities, repository interfaces, use cases, time abstractions.
- `core/data`: Room database, DAOs, repository implementations, DataStore preferences.
- `core/monitoring`: UsageEvents ingestion, screen interactive state, session and daily tracking, reconciliation.
- `core/intervention`: stage evaluation, intervention coordination, overlay/notification adapters, delayed override.
- `core/designsystem`: theme, typography, reusable Compose components.
- `feature/home`, `apps`, `messages`, `reports`, `settings`: UI and feature view models.

## Key platform APIs
- `UsageStatsManager` / `UsageEvents` for usage observations after explicit Usage Access consent.
- `WindowManager` overlay permission for a contextual prompt where supported.
- `NotificationManager` as a fallback.
- `Room` for durable local rules, sessions, and stage/intervention records.
- `DataStore` for small preferences such as language and theme.
- `WorkManager` for deferrable reconciliation/maintenance, not second-accurate monitoring.

## Monitoring model
- Use monotonic elapsed time for durations; wall-clock timestamps and local date/time-zone context for calendar reports.
- Global active-use counter counts device interactive/unlocked foreground time according to a documented inclusion policy.
- Selected-app counter counts the foreground duration of each selected package.
- A selected app contributes once to the global total and once to its own app total; it is not added twice to the global total.
- Switching away pauses the session. Returning before the configured break duration resumes the same session; after a full break, start a new session.
- Close missing sessions on the next reliable foreground/screen-off observation and reconcile with aggregate UsageStats when possible.
- Split daily totals at local calendar boundaries. Handle timezone changes, reboot, missing events, split-screen and PiP as explicit test cases.
- Persist event cursor/deduplication state; stage events must be idempotent.

## Stage engine
A stage has a stable ID, scope (global or app), metric, threshold, action, message assignment, enabled state, and repeat policy. Record Pending/Triggered/Dismissed/Completed/Skipped state to prevent duplicate prompts. On recovery after downtime, use a catch-up policy that avoids flooding the user. If global and app rules trigger together, consolidate to one intervention while retaining both reasons and applying the most restrictive configured action.

## Delayed override
Persist requested change, request time, eligible time, status, and cancellation state. Waiting must not reset on ordinary app restart/reboot. Do not claim protection against deliberate wall-clock manipulation or uninstall/permission revocation.

## Initial data model (subject to migration design)
`AppRule`, `GlobalRule`, `DailyLimitRule`, `SessionLimitRule`, `Message`, `MessageCategory`, `MessageStage`, `MessageAssignment`, `UsageSession`, `StageEvent`, `InterventionEvent`, `OverrideRequest`, and `PermissionState`.

## Risks and validation gates
Before implementing persistent monitoring, test on the actual target Infinix device and at least one emulator: event ordering, screen lock/unlock, process death, overlay permission, notification fallback, battery optimization, reboot recovery, permission revocation, and OEM background restrictions. Android/OEM behavior varies; exact second-level measurement and uninterrupted service cannot be guaranteed.

## AccessibilityService policy
Do not use an AccessibilityService in the initial implementation unless a narrowly scoped technical need is demonstrated, Play policy is reviewed, and separate explicit consent/disclosure is designed. Never read screen text, passwords, or content.
