# Usage

PullPing lives in the menu bar and has no Dock icon. Open it from `/Applications` again to bring up its window.

## Which pull requests are tracked

Open pull requests that you opened, that are assigned to you, that request your review (directly or through a team), or that you commented on, reviewed or were mentioned in. Merged and closed ones stay listed for 1, 3 (default), 7 or 14 days (**Settings → General → Keep merged and closed pull requests for**), so a late comment still reaches you.

The first sync of an account is silent: PullPing learns what already exists, and only tells you about what happens afterwards (plus review requests, assignments and mentions it finds).

### Issues

Since 0.4.0, open issues are tracked too: ones you opened, are assigned to, commented on or were mentioned in. They have their own **Issues** row (Assigned to Me, Opened by Me, Mentioned) and show in Needs Me while something on them is unread, with an **Issue** chip on the row; a closed issue shows **Completed** or **Not planned** and stays for the same retention time. Mentions, assignments and comments on your issues notify; label changes, renames, reopening and closing are listed in Activity (see [Notifications](Notifications)). Issues have no reviewers, checks or review reminders.

**Settings → General → Track Issues** (on by default) turns them off and removes them from the lists. Issues you were already part of when you update, or when you turn the switch back on, arrive quietly, marked read.

## The menu-bar panel

![Status panel](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/status-panel.png)

Click the menu-bar icon. It opens on **Needs Me**: what waits on you, in **To Review** (reviews and re-reviews asked of you or your team), **Your Pull Requests** (to fix or to merge, or with new comments) and **Mentions & Assigned**. Below them, collapsed, **Waiting on Others** (your pull requests waiting on reviewers, CI or auto-merge) and **Reviewed** (pull requests you reviewed). Each row shows the repository and number, the account it belongs to, the title, a status chip that says whose turn it is ("Re-review · 2 pushes since your review", "Changes requested by @carol", "Approved · Ready to merge"), CI status (on issues: **Issue**, then **Completed** or **Not planned** once closed), the latest activity and an unread dot.

- **Accounts:** with several accounts, switch between **All** and each account at the top ("Work 3 •": [numbers and dots](#numbers-and-dots)). The choice is remembered.
- **Filter:** the menu at the top right picks any sidebar row: Needs Me, My Pull Requests, Reviews, Issues, Watching, Closed, Muted & Hidden; each shows its number and dot. A dot beside the menu means another filter has something new. Remembered too.
- **Header:** spells out what needs you in the selected account, for example "1 to review · 1 to re-review · 1 changes requested", and how many items have something new ("2 new").
- **Keyboard:** arrow keys move, **↩** opens the selected pull request in your browser, **⌘↩** opens it in the main window, **Esc** closes the panel.
- **Right-click a row:** Open in Browser, Mark as Read, Mute, Hide, Snooze and Stop Tracking.
- **Activity** at the bottom opens the [Activity](#activity) list.

### Whose turn it is

Every tracked item lives in one place, decided from GitHub's state:

| Row | Sections | What lands there |
|---|---|---|
| **My Pull Requests** | Your Turn | changes requested, CI failed, conflicts with the base branch, or approved but behind it under strict branch protection ("Behind base: update branch"; not with auto-merge or the merge queue, which update it themselves); approved, checks green (or none) and mergeable: "Ready to merge" |
| | Waiting on Others | waiting for reviewers ("Waiting on @alice, @bob"), for CI, or for auto-merge / the merge queue |
| | Drafts | your drafts (collapsed) |
| **Reviews** | Needs Your Review | review requested from you; re-review: requested again, or you requested changes (or your approval was dismissed) and the author pushed since |
| | Team Requests | review requested from a team of yours only |
| | Reviewed | you reviewed and nothing is asked of you now ("You approved · updated since") |
| **Issues** | Assigned to Me · Opened by Me · Mentioned | open issues (with Track Issues on) |
| **Watching** | | open pull requests you commented on or were mentioned or assigned in, without a review role |
| **Closed** | | merged and closed, kept for a few days |
| **Muted & Hidden** | Muted · Hidden | shown only when it holds something; muted ones also stay in their own row |

**Needs Me** gathers the items that need you from all of them: everything in Your Turn and Needs Your Review, team requests, unread mentions and assignments, and new comments on your pull requests and issues. It is the menu-bar number. Needs Me and the "your turn" sections list the oldest waiting first (they are queues); the others list the latest activity first. Only commenting on a pull request that changes later puts it under Reviewed ("You commented · updated since"), not in Needs Me.

### The number on the icon

By default the number is the **Needs Me** list: review and re-review requests, unread assignments and mentions, your own pull requests with changes requested, failed CI, conflicts, new comments, or ready to merge, and new comments on issues you opened or are assigned to. **Settings → Menu Bar → Count in the Menu Bar** has a switch per reason (**Assigned to me** among them). In **Settings → Menu Bar → Menu bar count** you can count everything unread instead, or show no number.

### Numbers and dots

Everywhere a group of items is named (the icon, account segments, filters, sidebar rows) PullPing shows two things: a **number**, how many items need you, and a **dot**, something there happened that you have not opened yet (a comment, a review, CI, a merge, by someone else). The number stays until the GitHub state changes; the dot goes when you open the item in the browser, select it in the main window for a second, or **Mark as Read** it. Opening the panel or switching filters clears nothing. Muted, hidden and snoozed items light no group dot (a snoozed one lights it again when the snooze ends); their own row keeps its dot. On the menu-bar icon the dot is drawn into the glyph; **Settings → Menu Bar → Show a dot for new activity** turns it off (it is off with the "All unread" count, which already counts unread).

### Right-click the menu-bar icon (or ⋯ in the panel)

Both open the same menu: Open PullPing, Activity, Refresh Now, Mark All as Read, Dismiss All Notifications, Pause Notifications (1 hour, 3 hours, until tomorrow 9:00), Settings, About, Support on Ko-fi and Quit. Control-click works too.

## The main window

![Main window](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/main-window.png)

Open it with **⌘1**, **Open Window** in the panel, or by opening PullPing again.

- **Sidebar:** Mail-style. The same rows for **All Accounts** and for each account (see [Whose turn it is](#whose-turn-it-is)), with counts and dots ([numbers and dots](#numbers-and-dots)): Needs Me counts everything that needs you, My Pull Requests its Your Turn section, Reviews its review requests, Issues the issues that need you; the dot covers every item the row lists. A collapsed account shows a dot when anything in it is new. Activity shows a dot while it has entries you haven't seen. Prefer one inbox per account? **Settings → General → Inbox → Per account.** Unified lists all accounts together, then each account.
- **List:** the row's sections. The search field searches every row and groups the results under their row's name.
- **Detail:** the selected pull request with whose turn it is ("Your turn: Re-review needed"), its reviewers (with the commit a review was left on when the pull request moved on since), checks and recent activity (an issue shows its activity only), and the buttons Open in Browser, Mark as Read, Mute, Hide and Stop Tracking.

## Activity

![Activity](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/activity.png)

**Activity**, the last row under All Accounts and under each account in the sidebar (also in the menu-bar icon's menu, the panel's **Activity** button and the Window menu), is a read-only log of everything that happened, whether or not it showed a panel:

- every event on a tracked pull request or issue, with chips for what PullPing did: **Notified** (a panel showed), **Phone**, and, for an event that needed you but stayed quiet, why (muted, snoozed, paused or notifications off),
- review reminders,
- every automation run and Handle with Agent launch (**Ran …** or **Failed: …**, with the error; **Asked: …** when an automatic run found its session open in Ghostex and asked instead).

The filter button in the toolbar (filled while a filter is on) narrows it: **All**, **Needs Me** (events that asked something of you), **My PRs**, **Reviews**, **Runs**. Entries since your last visit are under **New**; leaving Activity (another row, or another window) marks them seen. Right-click a row for **Open in Browser** or **Copy Link**.

Newest first, by day, with search (repository, number, title, who, automation). Select a row to see its pull request in the detail; double-click or Return opens it in the browser, also once PullPing no longer tracks it. A newly tracked pull request's earlier history is not listed (it would flood the list); the first sync of an account adds nothing either.

Entries are kept for 30 days (**Settings → General → Keep activity for**: 7, 30 or 90 days) and at most 5000, in `~/Library/Application Support/PullPing/activity.jsonl`, one JSON object per line. `pullping activity` prints them, also while PullPing is not running: `--since 2d` (or `30m`, `1h`, a date), `--pr <url | owner/repo#n>`, `--limit <n>` (20 by default), `--json`.

## What the row actions do

| Action | Effect |
|---|---|
| Mark as read | Clears the unread dot; **⇧⌘U**. Mark all as read: **⌥⇧⌘U**. |
| Snooze | Silences its panels and reminders for 15 minutes, 1 hour, 3 hours or until tomorrow 9:00. |
| Mute | Keeps it listed, silences panels and reminders, leaves it out of the menu-bar count. Find it under the **Muted** filter. |
| Hide | Removes it from every list and count, but it still notifies you. Find it under **Hidden**. Undo available. |
| Stop tracking | Removes it and ignores it from then on. **Edit → Undo** brings it back; **Settings → General → Reset Ignored Pull Requests** clears the whole ignore list. |

## Shortcuts

| Command | Shortcut |
|---|---|
| Refresh now | ⌘R |
| Open the main window | ⌘1 |
| Open in browser | ⇧⌘O |
| Mark as read / Mark all as read | ⇧⌘U / ⌥⇧⌘U |
| Stop tracking | ⌘⌫ |
| Settings | ⌘, |

Refresh now checks immediately, at most once every 10 seconds. PullPing also checks after your Mac wakes and when the network comes back.

## `pullping://` links

For Shortcuts, Raycast or scripts:

- `pullping://open`: open the main window
- `pullping://open?pr=<id>`: open that pull request (or issue) in the main window
- `pullping://refresh`: refresh now
- `pullping://settings`: open Settings

## Settings

| Tab | What is in it |
|---|---|
| General | Check GitHub every 1 to 15 minutes (3 by default), Open at Login, inbox layout (unified or per account), Track Issues, how long to keep merged and closed pull requests, how long to keep [Activity](#activity), reset ignored pull requests, About (About PullPing, Welcome Guide, Support on Ko-fi) |
| Menu Bar | Show in the Menu Bar, the menu-bar count and the reasons it counts, the menu-bar dot for new activity: [Numbers and dots](#numbers-and-dots) |
| Accounts | Add, label, pause (the switch) and remove accounts: [Accounts and tokens](Accounts-and-tokens) |
| Notifications | Style per reason (what is asked of you), auto-hide time, sound, review reminders: [Notifications](Notifications) |
| Phone | ntfy server and topic, which events to send: [Notifications](Notifications#phone-notifications-ntfy) |
| Automations | Copy Setup Prompt, Run Automations, Handle with Agent, Open With, Prompts, rules, repository folders, agent hooks, linked sessions, recent runs: [Agent automations](Agent-Automations) |
