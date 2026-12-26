# UI/UX Direction

## Visual direction
Calm, modern Material 3 interface. Use a restrained deep-teal/mint/amber palette, rounded cards, clear hierarchy, readable typography, and accessible contrast. Avoid alarm-red visual language, guilt, shame, or manipulative friction.

## Navigation
Bottom navigation: Home, Apps, Messages, Reports, Settings.

## Main screens
- **Home:** monitoring status, today's screen time, global budget/progress, selected-app summaries, next configured reminder, shortcuts to rules and reports.
- **Apps:** searchable list of launchable apps, selected-app management, clear rule status.
- **App details:** daily limit, continuous-session limit, break duration, stages and message assignments.
- **Messages:** categories, bilingual built-ins, custom messages, assignment controls.
- **Reports:** day/week/month, total use, selected vs other apps, per-app use, prompts and breaks; mark incomplete data clearly.
- **Settings:** language, theme, global budget, override delay, permissions, privacy, local data deletion, about.

## Interaction rules
- Explain permission purpose before opening Android settings.
- Never imply monitoring is active if required permission/service is unavailable.
- Overlay must be dismissible through a clear action; provide notification/in-app fallback.
- Show why an intervention appeared (app/global rule and measured duration).
- Keep user-created message text unchanged.
- Support Bengali and English from v1 target; test long Bengali strings and small screens.
- Minimum 48dp touch targets where practical; support system font scaling.
