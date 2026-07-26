# Hiring Command Center — Slack Automation Layer Spec

> Implementation spec for the Slack-side automations of the **Hiring Command Center**.
> Scope: only the pieces Slack's native Lists / Workflow Builder **cannot** do and that
> therefore require a custom Slack app (Bolt + a datastore + a scheduler).

---

## 1. Why this exists

The original ask was a full **Hiring Operations workspace built natively in Slack** using
Slack **Lists, Workflows, Forms, Scheduled Automations, and the Home tab**. In practice,
Slack's native features cannot deliver most of it:

- **Slack Lists have no computed fields.** There is no way to express `Conversion % = Onboarded / TOFU`
  as a live field that recalculates when the numerator/denominator change.
- **Slack Lists have no true cross-list relations.** A "Linked Hiring Role" that points from a
  *Daily Task* / *Blocker* / *Funnel* record back to an *Active Hiring Project* record (and stays
  in sync) is not supported — you only get free text or a manual duplicate.
- **The exact multi-option dropdowns** (stage pipelines, priority scales, campaign types) are not
  fully reproducible in native Lists field types.
- **Workflow Builder cannot create List records from a Form submission with conditional logic**
  (e.g. "create N Daily Task rows, one per priority, only for the chosen role").
- **Workflow Builder cannot run an hourly check against List data** ("any task due today and not Done?").
- **Workflow Builder cannot auto-move a task to "tomorrow"** (rewrite `due_date = today + 1`).
- **The Home tab is only customizable from inside a custom-built Slack app** (`views.publish`).

So the deliverable is split:

| Layer | Delivered as |
|-------|--------------|
| Browser tracking / reporting layer | **`hiring-command-center.html`** — single-file dashboard covering all five lists, the funnel with live Conversion %, filters, and the Home-tab summary views, pre-loaded with the two sample projects. |
| **Automation layer (this document)** | A custom **Slack Bolt app** + datastore + scheduler. |

This document specs **only the automation layer**.

---

## 2. Architecture overview

### 2.1 Components

- **Slack Bolt app** — Node.js / TypeScript (`@slack/bolt`). Hosts slash commands, global
  shortcuts, modal (`view_submission`) handlers, button (`block_actions`) handlers, and the
  `app_home_opened` handler.
- **Datastore** — **Postgres** (recommended) via `pg` / Prisma. *Lighter alternative:* a **Google
  Sheet** with one tab per table, accessed through **Apps Script** web-app endpoints or the Sheets
  API. The five "lists" become five tables (or five sheet tabs). The HTML dashboard reads the same
  shape.
- **Scheduler** — **node-cron** in-process for a single long-running host, or a **hosted cron**
  (Render Cron, Railway, GitHub Actions schedule, Vercel Cron, or a cloud scheduler) hitting an
  internal HTTP endpoint. The scheduled jobs fire the Morning Planning, hourly reminder, and
  Evening Review flows.

### 2.2 Diagram

```
                         ┌──────────────────────────────────────────┐
                         │              Slack workspace              │
                         │  DMs · slash cmds · shortcuts · Home tab  │
                         └───────────────┬───────────────┬──────────┘
             events / interactions       │               │  views.publish
             (socket mode or HTTP)        │               │  chat.postMessage
                                          ▼               ▲
                         ┌──────────────────────────────────────────┐
                         │            Bolt app (Node/TS)             │
                         │  • slash: /update-funnel /report-blocker  │
                         │  • shortcuts + view_submission handlers   │
                         │  • block_actions (buttons)                │
                         │  • app_home_opened -> Home view           │
                         └───────┬───────────────────────┬──────────┘
                                 │ SQL                    ▲ fires jobs
                                 ▼                        │
                         ┌───────────────┐        ┌───────────────────┐
                         │   Postgres    │        │  Scheduler        │
                         │  5 tables     │◄───────│  node-cron /      │
                         │  (or Sheets)  │  query │  hosted cron      │
                         └───────┬───────┘        └───────────────────┘
                                 │ same data shape
                                 ▼
                         ┌───────────────────────────┐
                         │  hiring-command-center.html│  (reporting layer)
                         └───────────────────────────┘
```

### 2.3 List → table mapping

| # | "List" name (Slack/HTML) | DB table | Owner of writes |
|---|--------------------------|----------|-----------------|
| 1 | Active Hiring Projects | `hiring_projects` | manual / `/update-funnel` link |
| 2 | Hiring Funnel | `hiring_funnel` | `/update-funnel` |
| 3 | Daily Tasks | `daily_tasks` | Morning + Evening jobs, reminders |
| 4 | Outreach Tracker | `outreach` | Morning form (campaigns) |
| 5 | Blockers | `blockers` | `/report-blocker`, Morning/Evening forms |

### 2.4 Required Slack scopes (Bot Token)

```
commands          # slash commands /update-funnel /report-blocker
chat:write        # DM reminders, post updates
im:write          # open DM channels with the user
users:read        # resolve user ids / timezone for scheduling
im:history        # (optional) read DM context for reminder threads
```

If you additionally sync to **native Slack Lists** via the Lists API (optional mirror), add the
relevant Lists scopes (e.g. `lists:read`, `lists:write`) — note this API is newer and gated, so the
Postgres tables remain the source of truth and Lists are a best-effort mirror.

For socket mode also create an **App-Level Token** with scope `connections:write`.

### 2.5 Events & interactions to subscribe to

- **Events**: `app_home_opened`
- **Interactivity**: `view_submission` (modals), `block_actions` (buttons/overflow),
  global/message **shortcuts**, and **slash commands** (`/update-funnel`, `/report-blocker`).

---

## 3. Data model

All tables carry `id` (PK) and `created_at` / `updated_at` timestamps (omitted below for brevity).
`linked_role` columns are FKs to `hiring_projects.id` to give the cross-list relation Slack Lists
lack.

### 3.1 `hiring_projects` — Active Hiring Projects

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid / serial | PK |
| `role_name` | text | e.g. "Senior Backend Engineer" |
| `department` | text | |
| `status` | enum(`Open`,`On Hold`,`Filled`,`Cancelled`) | |
| `priority` | enum(`P0`,`P1`,`P2`,`P3`) | |
| `hiring_manager` | text | |
| `target_headcount` | int | |
| `start_date` | date | |
| `target_close_date` | date | |
| `notes` | text | |

### 3.2 `hiring_funnel` — Hiring Funnel

One row per hiring role. **Conversion % is computed, never stored** (or stored as a generated column).

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid / serial | PK |
| `role_id` | uuid | FK -> `hiring_projects.id` (Linked Hiring Role) |
| `role_name` | text | denormalized for display |
| `current_stage` | enum(`Sourcing`,`Screening`,`Assessment`,`AI Interview`,`Human Interview`,`Offer`,`Onboarding`,`Closed`) | |
| `tofu` | int | Top of funnel (applicants / sourced) |
| `registered` | int | |
| `assessment_cleared` | int | |
| `ai_interview_completed` | int | |
| `ai_cleared` | int | |
| `human_interviews` | int | |
| `offers` | int | |
| `onboarded` | int | |
| `conversion_pct` | numeric (computed) | `= onboarded / NULLIF(tofu,0) * 100` |

Postgres generated column:

```sql
conversion_pct numeric GENERATED ALWAYS AS
  (CASE WHEN tofu > 0 THEN round(onboarded::numeric / tofu * 100, 1) ELSE 0 END) STORED
```

### 3.3 `daily_tasks` — Daily Tasks

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid / serial | PK |
| `user_id` | text | Slack user id (owner) |
| `title` | text | one of the top-3 priorities |
| `linked_role` | uuid null | FK -> `hiring_projects.id` |
| `status` | enum(`Todo`,`In Progress`,`Done`,`Snoozed`) | default `Todo` |
| `due_date` | date | default today |
| `due_time` | time null | used by snooze |
| `source` | enum(`morning`,`evening`,`manual`) | provenance |
| `notes` | text | |

### 3.4 `outreach` — Outreach Tracker

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid / serial | PK |
| `linked_role` | uuid null | FK -> `hiring_projects.id` |
| `campaign_name` | text | |
| `channel` | enum(`LinkedIn`,`Email`,`Referral`,`Job Board`,`Agency`,`Other`) | |
| `planned_date` | date | |
| `sent_count` | int | |
| `responses` | int | |
| `status` | enum(`Planned`,`Active`,`Paused`,`Done`) | |

### 3.5 `blockers` — Blockers

| Column | Type | Notes |
|--------|------|-------|
| `id` | uuid / serial | PK |
| `linked_role` | uuid null | FK -> `hiring_projects.id` (Hiring Role) |
| `description` | text | |
| `priority` | enum(`Critical`,`High`,`Medium`,`Low`) | |
| `owner` | text | Slack user id or name |
| `eta` | date null | |
| `status` | enum(`Open`,`In Progress`,`Resolved`) | default `Open` |
| `reported_by` | text | Slack user id |

---

## 4. The five automations

Each automation below is specified with: **trigger**, **Slack API surface**, **handler
pseudocode**, and **data-model side effects**.

### Automation 1 — Morning Planning

- **Trigger**: cron `0 9 * * 1-5` (weekdays 09:00, in the user's tz).
- **Surface**: the job DMs the user a message with a **"Plan my day"** button; clicking opens a modal
  (a modal must be opened from a real interaction, so the scheduled DM carries the trigger button).
  Alternatively DM a message with input blocks — but the modal is cleaner.
- **Modal fields**: Top 3 priorities (3 plain-text inputs), Which hiring roles (multi-select from
  `hiring_projects`), Any interviews today (plain text), Any campaigns planned (plain text +
  channel select), Any blockers (plain text).
- **On submit**: create up to 3 `daily_tasks` rows (`source='morning'`, `due_date=today`); if
  campaigns given, insert an `outreach` row (`status='Planned'`); if a blocker given, insert a
  `blockers` row.

```
cron('0 9 * * 1-5'):
  user = OWNER_USER_ID
  channel = openDM(user)
  postMessage(channel, "Good morning! Time to plan your hiring day.",
              button(action_id="open_morning_modal", text="Plan my day"))

on block_actions "open_morning_modal":
  views.open(trigger_id, MORNING_MODAL_JSON)   // see §5.1

on view_submission "morning_planning_submit":
  v = parseState(view)
  for p in [v.priority1, v.priority2, v.priority3] where p not empty:
     insert daily_tasks(user_id, title=p, linked_role=v.roles[0], status='Todo',
                        due_date=today(), source='morning')
  if v.campaign: insert outreach(campaign_name=v.campaign, channel=v.channel,
                                 planned_date=today(), status='Planned', linked_role=...)
  if v.blocker:  insert blockers(description=v.blocker, priority='Medium',
                                 owner=user_id, status='Open', reported_by=user_id)
  ack()  // close modal
  postMessage(channel, "Locked in. N tasks created for today.")
```

### Automation 2 — Pending-task reminders

- **Trigger**: cron `0 * * * *` (hourly).
- **Query**: `SELECT * FROM daily_tasks WHERE user_id=$1 AND due_date = CURRENT_DATE AND status NOT IN ('Done','Snoozed')`.
- **Surface**: if rows exist, DM **"You have pending hiring tasks."** with a section per task and
  three buttons. (Snoozed tasks whose snooze time has passed are re-included.)
- **Buttons / action_ids**:
  - `task_mark_complete` — set `status='Done'`.
  - `task_update_status` — open a small modal / overflow to set `In Progress` / `Todo` / `Done`.
  - `task_snooze` — bump `due_time = now + 2h` and set `status='Snoozed'`; if past end of day,
    push `due_date = today + 1`. Schedule a one-off reminder at the new time.
- **Side effects**: status/date/time mutations on `daily_tasks`.

```
cron('0 * * * *'):
  tasks = query pending tasks for today
  if tasks.empty: return
  postMessage(dm, "You have pending hiring tasks.", REMINDER_BLOCKS(tasks))  // see §5.2

on block_actions "task_mark_complete":
  update daily_tasks set status='Done' where id = action.value
  respond(replace_original, refreshedReminder())

on block_actions "task_snooze":
  t = load(action.value)
  newTime = now() + 2h
  if newTime.date > today: set due_date = today+1, due_time = 09:00
  else set due_time = newTime, status='Snoozed'
  scheduleReminder(t.id, newTime)
  respond("Snoozed until " + newTime)

on block_actions "task_update_status":
  views.open(trigger_id, STATUS_MODAL(action.value))
```

### Automation 3 — Update Hiring Funnel (`/update-funnel`)

- **Trigger**: slash command `/update-funnel` (or a global shortcut `update_funnel`).
- **Modal fields**: Role (select from `hiring_projects`), Current Stage (select), and integer inputs
  for TOFU, Registered, Assessment Cleared, AI Interview Completed, AI Cleared, Human Interviews,
  Offers, Onboarded.
- **On submit**: **upsert** the `hiring_funnel` row keyed by `role_id`; `conversion_pct` recomputes
  automatically (generated column or in code).

```
on command "/update-funnel":
  views.open(trigger_id, FUNNEL_MODAL_JSON)

on view_submission "update_funnel_submit":
  v = parseState(view)
  upsert hiring_funnel (role_id) values(
     role_name, current_stage=v.stage, tofu=v.tofu, registered=v.registered,
     assessment_cleared=v.assess, ai_interview_completed=v.aiDone, ai_cleared=v.aiCleared,
     human_interviews=v.human, offers=v.offers, onboarded=v.onboarded)
  // conversion_pct = onboarded / tofu * 100 recomputed
  ack()
  postMessage(dm, `Funnel updated for ${v.role_name}: conversion ${pct}%`)
```

### Automation 4 — Report Blocker (`/report-blocker`)

- **Trigger**: slash command `/report-blocker`.
- **Modal fields**: Hiring Role (select), Describe the blocker (multiline), Priority (select
  Critical/High/Medium/Low), Owner (users_select), ETA (datepicker).
- **On submit**: insert a `blockers` row (`status='Open'`, `reported_by = submitter`).

```
on command "/report-blocker":
  views.open(trigger_id, BLOCKER_MODAL_JSON)

on view_submission "report_blocker_submit":
  v = parseState(view)
  insert blockers(linked_role=v.role_id, description=v.desc, priority=v.priority,
                  owner=v.owner, eta=v.eta, status='Open', reported_by=submitter)
  ack()
  postMessage(dm, "Blocker logged. It now shows on the Home tab.")
```

### Automation 5 — Evening Review

- **Trigger**: cron `0 18 * * 1-5` (weekdays 18:00).
- **Surface**: DM with a "Wrap up my day" button -> modal asking: what you completed (multi-select
  of today's open tasks), what's still pending (auto-derived, shown read-only), blockers, and top
  priorities for tomorrow (3 inputs).
- **On submit**:
  1. Mark selected tasks `Done`.
  2. Move remaining not-Done tasks to tomorrow: `due_date = today + 1`.
  3. Create tomorrow's priority list: insert `daily_tasks` rows (`source='evening'`,
     `due_date = today + 1`) from the 3 tomorrow priorities.
  4. Insert any new blockers.

```
cron('0 18 * * 1-5'):
  postMessage(dm, "Time to wrap up.", button("open_evening_modal","Wrap up my day"))

on block_actions "open_evening_modal":
  todays = query tasks where due_date=today and status!='Done'
  views.open(trigger_id, EVENING_MODAL(todays))

on view_submission "evening_review_submit":
  v = parseState(view)
  update daily_tasks set status='Done' where id in v.completedIds
  update daily_tasks set due_date = today+1
     where user_id=me and due_date=today and status!='Done'
  for p in v.tomorrowPriorities where not empty:
     insert daily_tasks(user_id, title=p, status='Todo', due_date=today+1, source='evening')
  if v.blocker: insert blockers(...)
  ack()
  postMessage(dm, "Nice work. Tomorrow's plan is queued.")
```

---

## 5. Block Kit snippets

### 5.1 Morning Planning modal (`morning_planning_submit`)

```json
{
  "type": "modal",
  "callback_id": "morning_planning_submit",
  "title": { "type": "plain_text", "text": "Morning Planning" },
  "submit": { "type": "plain_text", "text": "Start my day" },
  "close": { "type": "plain_text", "text": "Cancel" },
  "blocks": [
    { "type": "input", "block_id": "p1",
      "label": { "type": "plain_text", "text": "Top priority #1" },
      "element": { "type": "plain_text_input", "action_id": "val" } },
    { "type": "input", "block_id": "p2", "optional": true,
      "label": { "type": "plain_text", "text": "Priority #2" },
      "element": { "type": "plain_text_input", "action_id": "val" } },
    { "type": "input", "block_id": "p3", "optional": true,
      "label": { "type": "plain_text", "text": "Priority #3" },
      "element": { "type": "plain_text_input", "action_id": "val" } },
    { "type": "input", "block_id": "roles", "optional": true,
      "label": { "type": "plain_text", "text": "Which hiring roles?" },
      "element": {
        "type": "multi_static_select", "action_id": "val",
        "placeholder": { "type": "plain_text", "text": "Select roles" },
        "options": [
          { "text": { "type": "plain_text", "text": "Senior Backend Engineer" }, "value": "role_1" },
          { "text": { "type": "plain_text", "text": "Product Designer" }, "value": "role_2" }
        ]
      } },
    { "type": "input", "block_id": "interviews", "optional": true,
      "label": { "type": "plain_text", "text": "Any interviews today?" },
      "element": { "type": "plain_text_input", "action_id": "val", "multiline": true } },
    { "type": "input", "block_id": "campaign", "optional": true,
      "label": { "type": "plain_text", "text": "Any campaigns planned?" },
      "element": { "type": "plain_text_input", "action_id": "val" } },
    { "type": "input", "block_id": "blocker", "optional": true,
      "label": { "type": "plain_text", "text": "Any blockers?" },
      "element": { "type": "plain_text_input", "action_id": "val", "multiline": true } }
  ]
}
```

### 5.2 Pending-task reminder message (3 buttons)

```json
{
  "blocks": [
    { "type": "header",
      "text": { "type": "plain_text", "text": "You have pending hiring tasks" } },
    { "type": "section",
      "text": { "type": "mrkdwn", "text": "*Screen 5 backend candidates*\nDue today · Senior Backend Engineer" } },
    { "type": "actions",
      "block_id": "task_123_actions",
      "elements": [
        { "type": "button", "action_id": "task_mark_complete",
          "style": "primary", "value": "task_123",
          "text": { "type": "plain_text", "text": "Mark Complete" } },
        { "type": "button", "action_id": "task_update_status",
          "value": "task_123",
          "text": { "type": "plain_text", "text": "Update Status" } },
        { "type": "button", "action_id": "task_snooze",
          "value": "task_123",
          "text": { "type": "plain_text", "text": "Snooze" } }
      ] },
    { "type": "divider" },
    { "type": "section",
      "text": { "type": "mrkdwn", "text": "*Send Product Designer outreach batch*\nDue today · Product Designer" } },
    { "type": "actions",
      "block_id": "task_124_actions",
      "elements": [
        { "type": "button", "action_id": "task_mark_complete", "style": "primary", "value": "task_124",
          "text": { "type": "plain_text", "text": "Mark Complete" } },
        { "type": "button", "action_id": "task_update_status", "value": "task_124",
          "text": { "type": "plain_text", "text": "Update Status" } },
        { "type": "button", "action_id": "task_snooze", "value": "task_124",
          "text": { "type": "plain_text", "text": "Snooze" } }
      ] }
  ]
}
```

### 5.3 Home tab view (`app_home_opened`)

```json
{
  "type": "home",
  "blocks": [
    { "type": "header", "text": { "type": "plain_text", "text": "Hiring Command Center" } },
    { "type": "actions", "elements": [
      { "type": "button", "action_id": "home_refresh", "style": "primary",
        "text": { "type": "plain_text", "text": "Refresh" } },
      { "type": "button", "action_id": "open_funnel_modal",
        "text": { "type": "plain_text", "text": "Update Funnel" } },
      { "type": "button", "action_id": "open_blocker_modal",
        "text": { "type": "plain_text", "text": "Report Blocker" } }
    ] },
    { "type": "divider" },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": "*Today's Tasks (3)*\n• Screen 5 backend candidates\n• Send designer outreach\n• Prep offer for Onboarding" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": ":rotating_light: *Overdue (1)*\n• Reference check — 2 days late" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": ":calendar: *Upcoming Deadlines*\n• Backend target close — Aug 8\n• Designer target close — Aug 15" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": "*Active Roles (2)*\n• Senior Backend Engineer — P0 — Screening\n• Product Designer — P1 — Assessment" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": "*Funnel Summary*\n```Role                 TOFU  Onb  Conv%\nBackend Engineer      120    4   3.3%\nProduct Designer       80    2   2.5%```" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": ":construction: *Blockers (1)*\n• Awaiting VP headcount approval — High — ETA Jul 30" } },
    { "type": "section", "text": { "type": "mrkdwn",
      "text": "*Recent Updates*\n• Funnel updated for Backend (16:04)\n• Blocker logged for Designer (11:20)" } },
    { "type": "context", "elements": [ { "type": "mrkdwn",
      "text": "*Weekly Metrics* · 14 tasks done · 3 offers · 2 onboarded · updated 26 Jul 2026" } ] }
  ]
}
```

---

## 6. Representative handler pseudocode (Bolt, TS-ish)

```ts
import { App } from '@slack/bolt';
import cron from 'node-cron';
import { db } from './db';
import { buildHomeView, morningModal, funnelModal, reminderBlocks } from './views';

const app = new App({
  token: process.env.SLACK_BOT_TOKEN,
  signingSecret: process.env.SLACK_SIGNING_SECRET,
  appToken: process.env.SLACK_APP_TOKEN,   // socket mode
  socketMode: !!process.env.SLACK_APP_TOKEN,
});

const OWNER = process.env.OWNER_USER_ID!;

// --- Home tab -------------------------------------------------------------
async function publishHome(userId: string) {
  const data = await db.homeSummary(userId);
  await app.client.views.publish({ user_id: userId, view: buildHomeView(data) });
}
app.event('app_home_opened', ({ event }) => publishHome(event.user));
app.action('home_refresh', async ({ ack, body }) => { await ack(); await publishHome(body.user.id); });

// --- Automation 3: /update-funnel ----------------------------------------
app.command('/update-funnel', async ({ ack, body, client }) => {
  await ack();
  const roles = await db.listRoles();
  await client.views.open({ trigger_id: body.trigger_id, view: funnelModal(roles) });
});

app.view('update_funnel_submit', async ({ ack, view, body }) => {
  const s = view.state.values;
  const num = (b: string) => parseInt(s[b].val.value || '0', 10);
  await db.upsertFunnel({
    role_id: s.role.val.selected_option.value,
    current_stage: s.stage.val.selected_option.value,
    tofu: num('tofu'), registered: num('registered'),
    assessment_cleared: num('assess'), ai_interview_completed: num('aiDone'),
    ai_cleared: num('aiCleared'), human_interviews: num('human'),
    offers: num('offers'), onboarded: num('onboarded'),
  });
  await ack();
  await publishHome(body.user.id);
});

// --- Automation 2: hourly reminders + buttons ----------------------------
cron.schedule('0 * * * *', async () => {
  const tasks = await db.pendingToday(OWNER);
  if (!tasks.length) return;
  const dm = await app.client.conversations.open({ users: OWNER });
  await app.client.chat.postMessage({
    channel: dm.channel!.id!, text: 'You have pending hiring tasks.',
    blocks: reminderBlocks(tasks),
  });
});

app.action('task_mark_complete', async ({ ack, body, action, respond }) => {
  await ack();
  await db.setTaskStatus((action as any).value, 'Done');
  const tasks = await db.pendingToday(body.user.id);
  await respond({ replace_original: true, blocks: reminderBlocks(tasks),
                  text: tasks.length ? 'Pending tasks' : 'All caught up!' });
});

app.action('task_snooze', async ({ ack, action, respond }) => {
  await ack();
  await db.snoozeTask((action as any).value, /* +2h */);
  await respond({ text: 'Snoozed for 2 hours.' });
});

// --- Automation 1 & 5: scheduled DMs with modal-trigger buttons ----------
cron.schedule('0 9 * * 1-5', () => dmWithButton(OWNER,
  'Good morning! Time to plan your hiring day.', 'open_morning_modal', 'Plan my day'));
cron.schedule('0 18 * * 1-5', () => dmWithButton(OWNER,
  'Time to wrap up your day.', 'open_evening_modal', 'Wrap up my day'));

app.action('open_morning_modal', async ({ ack, body, client }) => {
  await ack();
  await client.views.open({ trigger_id: (body as any).trigger_id, view: await morningModal() });
});

app.view('morning_planning_submit', async ({ ack, view, body }) => {
  const s = view.state.values;
  for (const b of ['p1', 'p2', 'p3']) {
    const title = s[b]?.val?.value?.trim();
    if (title) await db.insertTask({ user_id: body.user.id, title, source: 'morning' });
  }
  await ack();
  await publishHome(body.user.id);
});

(async () => { await app.start(process.env.PORT || 3000); })();
```

---

## 7. Slack Home tab

`app_home_opened` -> `views.publish` renders a `type:"home"` view mirroring the HTML dashboard:

- **Today's Tasks** — `daily_tasks` where `due_date = today AND status != 'Done'`.
- **Overdue** — `daily_tasks` where `due_date < today AND status != 'Done'`.
- **Upcoming Deadlines** — `hiring_projects.target_close_date` within the next 14 days.
- **Active Roles** — `hiring_projects` where `status = 'Open'`, with priority + current stage.
- **Funnel Summary** — `hiring_funnel` rows with TOFU / Onboarded / `conversion_pct`.
- **Blockers** — `blockers` where `status != 'Resolved'`, sorted by priority.
- **Recent Updates** — last N `updated_at` events across tables.
- **Weekly Metrics** — counts: tasks done this week, offers, onboarded.

A **Refresh** button (`home_refresh`) re-queries and re-publishes. The Home view is republished
automatically after any `view_submission` or button that mutates data, so it stays live.

---

## 8. Deployment

### 8.1 Environment variables

```
SLACK_BOT_TOKEN=xoxb-...          # bot token (scopes in §2.4)
SLACK_SIGNING_SECRET=...          # verify HTTP requests (HTTP mode)
SLACK_APP_TOKEN=xapp-...          # app-level token, socket mode only
DATABASE_URL=postgres://user:pass@host:5432/hiring   # Postgres
OWNER_USER_ID=U01234567           # who receives DMs
PORT=3000                         # HTTP mode
TZ=America/Los_Angeles            # cron / due-date tz
```

### 8.2 Run

```bash
npm install
npm run migrate     # create the 5 tables
npm run dev         # ts-node / nodemon
# or
npm run build && node dist/app.js
```

### 8.3 Socket mode vs HTTP

- **Socket mode** (`SLACK_APP_TOKEN` set, `socketMode:true`): no public URL needed, ideal for a
  single always-on host or internal deployment. In-process **node-cron** runs the schedules.
- **HTTP mode**: expose `POST /slack/events` (and command/interaction URLs) behind HTTPS; set the
  Request URL + Interactivity URL + slash command URLs in the Slack app config. Use a **hosted
  cron** to hit an internal `POST /cron/:job` endpoint (protected by a shared secret) since a
  stateless/serverless host may not keep node-cron alive.

### 8.4 Where cron jobs live

| Job | Cron | Host option |
|-----|------|-------------|
| Morning Planning | `0 9 * * 1-5` | node-cron (socket) **or** hosted cron -> `/cron/morning` |
| Pending reminders | `0 * * * *` | node-cron **or** hosted cron -> `/cron/reminders` |
| Evening Review | `0 18 * * 1-5` | node-cron **or** hosted cron -> `/cron/evening` |

Keep all cron in one module; for serverless prefer the hosted-cron + HTTP-endpoint pattern so
schedules survive cold starts.

---

## 9. What ships where

| Requested feature | Native Slack? | HTML dashboard | Custom Bolt app |
|-------------------|:-------------:|:--------------:|:---------------:|
| 5 lists as records | Partial (Lists) | Yes (view/filter) | Yes (source of truth) |
| Computed **Conversion %** | No | Yes | Yes |
| Cross-list **Linked Hiring Role** | No | Yes | Yes (FKs) |
| Multi-option stage/priority dropdowns | Partial | Yes | Yes |
| Form -> create task rows w/ logic | No | n/a | Yes (Automation 1/5) |
| Hourly pending-task check + DM | No | n/a | Yes (Automation 2) |
| Auto-move tasks to tomorrow | No | n/a | Yes (Automation 5) |
| Morning / Evening planning forms | Partial (Forms only) | n/a | Yes (Automation 1/5) |
| `/update-funnel` modal + upsert | No | n/a | Yes (Automation 3) |
| `/report-blocker` modal | No | n/a | Yes (Automation 4) |
| Customized **Home tab** | No | Mirrored view | Yes (`views.publish`) |
| Funnel / filters / summary reporting | No | Yes | Reads same data |
| Pre-loaded sample projects | No | Yes | Seed migration |

---

*End of spec.*
