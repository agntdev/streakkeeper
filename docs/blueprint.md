# StreakKeeper — Bot specification

**Archetype:** workflow

**Voice:** calm and encouraging — write every user-facing message, button label, error, and empty state in this voice.

A private Telegram bot for habit tracking with gentle reminders, one-tap completion, streak tracking, and weekly summaries. Focuses on simplicity, privacy, and subtle encouragement for non-technical users.

> This is the complete contract for the bot. Implement EVERY entry point, flow, feature, integration, and edge case below. The completeness review checks the bot against this document after each build pass.

## Primary audience

- Individual users seeking private habit tracking
- Non-technical users preferring one-tap interactions

## Success criteria

- Users maintain active streaks for 7+ days
- 80% weekly habit completion rate reported
- Weekly summaries accessed by 60% of active users

## Entry points

Every feature must be reachable from the bot's command/button surface (button-first; only /start and /help are slash commands).

- **/start** (command, actor: user, command: /start) — Open onboarding or main menu
- **/new** (command, actor: user, command: /new) — Start habit creation flow
- **/habits** (command, actor: user, command: /habits) — View all habits dashboard
- **/week** (command, actor: user, command: /week) — View weekly summary
- **Create New Habit** (button, actor: user, callback: habit:create) — Launch habit creation wizard
- **Pause/Resume** (button, actor: user, callback: habit:toggle) — Toggle habit status

## Flows

### Onboarding
_Trigger:_ /start

1. Welcome message
2. Timezone selection
3. Tutorial examples

_Data touched:_ User

### Habit Creation
_Trigger:_ /new

1. Name input
2. Schedule selection
3. Reminder time setup
4. Optional note

_Data touched:_ Habit

### Reminder Interaction
_Trigger:_ Scheduled time

1. Send reminder message
2. Process button tap
3. Update occurrence status

_Data touched:_ Occurrence, Metrics

### Weekly Summary
_Trigger:_ /week

1. Generate habit stats
2. Format summary message
3. Display progress visuals

_Data touched:_ Metrics

## Data entities

Durable data (must survive a restart) uses the toolkit's persistent store, never in-memory maps.

- **User** _(retention: persistent)_ — Telegram account with private preferences
  - fields: Telegram ID, Display name, Timezone, Max free habits
- **Habit** _(retention: persistent)_ — User-defined habit with schedule rules
  - fields: Title, Schedule type, Reminder time, Status, Creation date, Note
- **Occurrence** _(retention: persistent)_ — Daily habit tracking record
  - fields: Date, Status, Action timestamp, Source
- **Metrics** _(retention: persistent)_ — Progress statistics
  - fields: Current streak, Best streak, Completion percentage, Milestones

## Integrations

- **Telegram** (required) — Bot API messaging
Call external APIs against their real contract (correct endpoints, ids, params); credentials from env. Do not fake responses.

## Owner controls

- Create/edit/delete habits
- Adjust reminder times
- Pause/resume habits
- View weekly summaries

## Notifications

- Scheduled reminders
- Milestone celebrations
- Weekly summaries
- Completion confirmations

## Permissions & privacy

- All data private to user
- No cross-user visibility
- Data accessible only in user's chat

## Edge cases

- Timezone changes during active streak
- Postponed reminders overlapping with new occurrences
- Paused habits resuming after multiple days

## Required tests

- End-to-end habit creation and completion flow
- Timezone transition handling
- Weekly summary generation with 30-day window

## Assumptions

- Users will maintain 1-3 active habits initially
- Milestone thresholds align with common goal patterns
- Telegram-provided timezone is reliable when available
