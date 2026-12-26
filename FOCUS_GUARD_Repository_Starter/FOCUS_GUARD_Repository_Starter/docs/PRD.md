# Product Requirements Document (PRD)

**Product:** FOCUS GUARD  
**Tagline:** Take Control of Your Time.  
**Status:** Approved product direction; implementation and device feasibility still to be validated.

## 1. Problem
People can lose more time than intended in selected apps. FOCUS GUARD should make usage visible and offer configurable moments to pause and choose deliberately.

## 2. Product goals
- Help users manage selected distracting apps and overall daily phone use.
- Support both cumulative daily limits and continuous-session limits.
- Offer configurable, respectful reminders and breaks.
- Provide understandable local reports.
- Be free, open-source, privacy-first, bilingual, accessible, and usable on a range of Android devices.

## 3. Non-goals
- Guaranteed or unbypassable app blocking.
- Parental surveillance, employee monitoring, or remote administration.
- User accounts, cloud sync, social feeds, ads, tracking, or monetization.
- Reading screen contents, messages, passwords, or keystrokes.

## 4. Primary user flows
1. First launch: explain purpose and limitations.
2. Setup: user chooses language, optional global limit, and permissions with explanations.
3. App selection: user explicitly selects apps to manage.
4. Rule setup: configure daily and continuous-session limits and break duration.
5. Intervention: show an assigned message at a configured stage; offer a break or a mindful continuation/override according to the rule.
6. Review: inspect daily, weekly, and monthly reports.
7. Control: edit rules, revoke permissions, export only if explicitly added later, or delete local data.

## 5. Functional requirements
- FR-01: The user can select and deselect individual launchable apps.
- FR-02: Each selected app can have a cumulative daily usage limit.
- FR-03: Each selected app can have a continuous-session limit and configurable break duration.
- FR-04: The app can offer a global daily active-use budget.
- FR-05: The user can configure multiple reminder/warning/break/limit stages.
- FR-06: Each stage can use a built-in or custom message.
- FR-07: Built-in messages are available in Bengali and English with stable IDs.
- FR-08: Custom messages are preserved exactly as entered and are not automatically translated.
- FR-09: Reports distinguish measured data from unavailable/incomplete data.
- FR-10: Rules and history remain local and survive app restarts and device reboots where Android permits.
- FR-11: Permission loss is detected and explained without pretending monitoring is active.
- FR-12: User can delete locally stored app data from Settings.

## 6. Non-functional requirements
- NFR-01: No analytics, ad SDK, tracking, account, or project backend.
- NFR-02: Ask for minimum permissions and explain each before system prompts.
- NFR-03: Accessible typography, contrast, touch targets, and scalable layouts.
- NFR-04: Support light, dark, and system themes.
- NFR-05: Monitoring must be battery-conscious and resilient to process death.
- NFR-06: Do not represent UsageStats as exact real-time measurement.

## 7. Intervention behavior
Interventions should be respectful and non-coercive. Overlay is the preferred presentation where permission and OS behavior allow it; notification or in-app fallback must exist. A delayed override may be offered, with a clear emergency exit. Do not promise that a user cannot force-stop, uninstall, or revoke permissions.

## 8. Acceptance criteria for first usable beta
- App selection and rule editing work reliably.
- Usage measurement is compared against a stopwatch and Android Digital Wellbeing on target devices; discrepancies are documented.
- Daily and session counters do not double-count overlays or duplicate stage events.
- Permissions revoked or monitoring interrupted are clearly reflected in the UI.
- Bengali and English screens are reviewed for clarity and layout overflow.
- Network inspection confirms no usage data is transmitted.
- Local data deletion works and is tested.
