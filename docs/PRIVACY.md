# Privacy Policy and Data Handling Plan

**Status:** Project policy target; must be checked against the implemented app before any release.

## Core promise
FOCUS GUARD is designed to process app-usage information locally on the user's device. The project does not plan to operate accounts, cloud sync, advertising, analytics, tracking, or a backend that receives usage history.

## Data expected to be processed
- Selected app package identifiers and user-defined rules.
- Usage session durations and daily aggregates needed for limits and reports.
- Built-in message selections and user-created message text.
- Preferences such as language and theme.
- Permission/monitoring state needed to explain whether features are functioning.

## Storage and transmission
Data is stored locally using Android storage/Room and DataStore as appropriate. The app must not transmit personal usage history or custom messages. Any future network feature requires a separate public proposal, privacy review, explicit user choice, and updated policy before implementation.

## Permissions
Usage Access and overlay access are sensitive capabilities. Explain the purpose, request them only when the user enables related features, and provide a path to Android settings to revoke them. Notifications may be requested where required by Android version. Do not use permissions for unrelated purposes.

## Retention and deletion
Keep only the minimum history needed for local reports and rule operation. Define a retention/pruning policy before release. Provide a user-accessible local data deletion action and test that it removes applicable records.

## Third parties
The app may use Android platform APIs and open-source libraries. Their licenses and any data behavior must be reviewed and documented. No analytics/ad SDKs are permitted under the current project direction.

## Limitations
This document is not a substitute for a release-specific legal review. The final policy must accurately describe the actual app, dependencies, permissions, and distribution channel.
