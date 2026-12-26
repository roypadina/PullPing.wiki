# Usage

PullPing lives in the menu bar and has no Dock icon. Open it from `/Applications` again to bring up its window.

## Which pull requests are tracked

Open pull requests that you opened, that are assigned to you, that request your review (directly or through a team), or that you commented on, reviewed or were mentioned in. Merged and closed ones stay listed for 1, 3 (default), 7 or 14 days (**Settings → General → Keep merged and closed pull requests for**), so a late comment still reaches you.

The first sync of an account is silent: PullPing learns what already exists, and only tells you about what happens afterwards (plus review requests, assignments and mentions it finds).

### Issues

Since 0.4.0, open issues are tracked too: ones you opened, are assigned to, commented on or were mentioned in. They have their own **Issues** row (Assigned to Me, Opened by Me, In My Repositories, Mentioned) and show in Needs Me while something on them is unread, with an **Issue** chip on the row; a closed issue shows **Completed** or **Not planned** and stays for the same retention time. Mentions, assignments and comments on your issues notify; label changes, renames, reopening and closing are listed in Activity (see [Notifications](Notifications)). Issues have no reviewers, checks or review reminders.

**Settings → Repositories → Track Issues** (on by default) turns them off and removes them from the lists. Issues you were already part of when you update, or when you turn the switch back on, arrive quietly, marked read.

Since 0.7.0, PullPing also tracks every open issue in the repositories your accounts own (**Settings → Repositories → Track Issues in My Repositories**, on by default), and in **Other Repositories** you add (`owner/name`, or `owner/*` for every repository of a user or organization; at most 20; type them separated by commas and press Return). They stay under **Issues ▸ In My Repositories** while they are open, read or not. When someone else opens a new one, you get a **New issue** notification (an Alert by default), it shows "New issue by @alice" and counts in Needs Me (**Issues in My Repositories**, "to triage") until you read it; Mark as Unread and Remind Me bring it back. Comments by others on these issues count as new comments, like on your own. Issues that were already open when PullPing started watching a repository (the update, a repository added later, the switch turned back on) are listed quietly; an issue opened while your Mac was off still notifies the next time PullPing checks. More than 500 open issues in the watched repositories: PullPing starts with the 500 newest and follows every newer one. Removing a repository (or turning the switch off) removes its issues, except ones you are part of.

**Excluded Repositories** (`owner/name`, at most 20) leaves repositories out of Track Issues in My Repositories and Other Repositories: their issues you are not part of leave the lists on the next check, and new ones there don't notify; ones you opened, are assigned to or are mentioned in stay. To watch only some of your own repositories, exclude the rest, or turn Track Issues in My Repositories off and list the ones you want under Other Repositories. Removing a repository from the list brings its open issues back quietly; only issues opened after that notify.

### Discussions

Since 0.15.0, PullPing can follow GitHub Discussions. Turn on **Settings → Notifications → Track discussions in watched repositories** (off by default). It follows the open discussions in the same repositories as the watched issues ([above](#issues)), also when Track Issues is off. They get a **Discussions** row: Started by Me, Taking Part, In Watched Repositories.

- A new discussion by a person is an [update](Notifications#updates), a banner by default. Comments and replies notify where you started the discussion or wrote in it, mentions always. The rest shows as a dot and in Activity.
- What was open before you turned it on is listed quietly, marked read. Turning it off removes the list.
- A fine-grained token needs Discussions: Read ([Accounts and tokens](Accounts-and-tokens#fine-grained-token)).
- PullPing reads the last 20 comments of a discussion and the last 10 replies to each. A reply under an older comment is not an event of its own; the discussion still shows as updated.
- GitHub doesn't say who closed or reopened a discussion. Where it could have been you, PullPing stays quiet.
- With more than 500 open discussions in the watched repositories, PullPing starts with the 500 last updated.

## The menu-bar panel

![Status panel](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/status-panel.png)

Click the menu-bar icon. It opens on **Needs Me**: what waits on you, in **To Review** (reviews and re-reviews asked of you or your team), **Your Pull Requests** (to fix or to merge, or with new comments) and **Mentions, Assigned & Reminders**. Then issues and discussions, when there are any: **Issues in My Repositories** and [**Waiting for My Reply**](#waiting-for-my-reply). What waits on others (your pull requests waiting on reviewers, CI or auto-merge) and what you reviewed come last. In a long list each folds into one line; click it to open or close it.

Since 0.15.0 the panel has a new look, light and dark:

- **At the top**, one sentence says how things are ("10 of 20 need you"), and a ring shows how much of your list needs you. A quiet line says how old the list is, or that you are offline; click it to refresh. All of it shrinks as you scroll.
- **The first item** says what to do next, with an **Open** button.
- **Each item has a coloured circle.** Its colour says whose turn it is: red, something to fix; yellow, your turn; green, ready to merge; blue, someone else's turn. Its icon says what it is: a pull request, a review, an issue or a discussion.
- **Next to it**: the title, the repository and number, the status in words ("Re-review · 2 pushes", "Changes requested by @carol", "Approved · Ready to merge"), CI, the latest activity and an unread dot.
- **Click an item** to open its details: what to do next, buttons for the usual steps, then what happened last, reviewers, checks and branch in full sentences. Click again to close them; double-click opens it in your browser.

The controls:

- **Accounts:** with several accounts, switch between **All** and each account at the top ("Work 3 •": [numbers and dots](#numbers-and-dots)). The choice is remembered.
- **Filters:** above the list, one for each sidebar row (Needs Me, My Pull Requests, Reviews, Issues, Discussions, Watching, Closed, Muted & Hidden), with how many items it holds and a dot when something in it is new. The ones that don't fit are under **More**. The choice is remembered too.
- **Repository:** **More ▸ Repository** (with two or more repositories) shows one repository only; a line above the list names it, with **Show All**. The numbers, dots and the sentence at the top keep counting every repository. Not remembered after quitting.
- **Keyboard:** arrow keys move (⇧↑/⇧↓ extend the selection), **↩** opens the selected pull requests in your browser, **⌘↩** opens the one selected in the main window, **Esc** closes the panel. The [single keys](#shortcuts) O, U, M, H and R work here too.
- **Right-click a row:** Open in Browser, Mark as Read (Mark as Unread once read), Remind Me, Mute, Mute owner/name, Hide, Snooze Notifications and Stop Tracking. With several rows selected (⌘-click, ⇧-click) it acts on all of them.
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
| **Issues** | Assigned to Me · Opened by Me · In My Repositories · Mentioned | open issues (with Track Issues on); In My Repositories: issues in repositories you watch |
| **Discussions** | Started by Me · Taking Part · In Watched Repositories | open discussions (with [Track discussions](#discussions) on) |
| **Watching** | | open pull requests you commented on or were mentioned or assigned in, without a review role |
| **Closed** | | merged and closed, kept for a few days |
| **Muted & Hidden** | Muted · Hidden | shown only when it holds something; muted ones also stay in their own row |

**Needs Me** gathers the items that need you from all of them: everything in Your Turn and Needs Your Review, team requests, unread mentions and assignments, new comments on your pull requests and issues, new issues in your repositories (their own section, **Issues in My Repositories**), issues and discussions [waiting for your reply](#waiting-for-my-reply), and [reminders](#remind-me) that are due. It is the menu-bar number. Needs Me and the "your turn" sections list the oldest waiting first (they are queues); the others list the latest activity first. Only commenting on a pull request that changes later puts it under Reviewed ("You commented · updated since"), not in Needs Me.

### Waiting for My Reply

Since 0.15.0, a section of Needs Me lists the open issues and discussions in repositories you own where someone else wrote last. Reading one doesn't take it off the list. Your reply, closing it, or Mute does. It never notifies.

Bots don't count. Turn on **Settings → Notifications → Count issues opened by bots** to list issues that a bot opened and nobody answered too, such as a bug report an app filed.

These items count in the menu bar as soon as you update, so the number can go up. To leave them out, turn off **Issues and discussions in my repositories waiting for my reply** in **Settings → Menu Bar → Count in the Menu Bar**; they leave Needs Me too.

### The number on the icon

By default the number is the **Needs Me** list: review and re-review requests, unread assignments and mentions, your own pull requests with changes requested, failed CI, conflicts, new comments, or ready to merge, new issues in your repositories, new comments on issues you opened, are assigned to or that are in your repositories, and what is [waiting for your reply](#waiting-for-my-reply). **Settings → Menu Bar → Count in the Menu Bar** has a switch per reason (**Assigned to me** among them); a reason you switch off leaves Needs Me too. In **Settings → Menu Bar → Menu bar count** you can count everything unread instead, or show no number.

![Settings: Menu Bar, with Show in the Menu Bar, Menu bar count set to Pull requests that need me, the dot for new activity, and a Count in the Menu Bar switch per reason](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-menu-bar.png)

### Numbers and dots

Everywhere a group of items is named (the icon, account segments, sidebar rows) PullPing shows two things: a **number**, how many items need you (on the panel's filters: how many items they hold), and a **dot**, something there happened that you have not opened yet (a comment, a review, CI, a merge, by someone else). The number stays until the GitHub state changes; the dot goes when you open the item in the browser, select it in the main window (at once by default: **Settings → General → Inbox → Mark as read when selected**, also after 1, 2 or 5 seconds, or Never), or **Mark as Read** it. **Mark as Unread** brings the dot back. Opening the panel or switching filters clears nothing. Muted, hidden and snoozed items light no group dot (a snoozed one lights it again when the snooze ends); their own row keeps its dot. On the menu-bar icon the dot is drawn into the glyph; **Settings → Menu Bar → Show a dot for new activity** turns it off (it is off with the "All unread" count, which already counts unread).

### Right-click the menu-bar icon (or ⋯ in the panel)

Both open the same menu: Open PullPing, Activity, Refresh Now, Mark All as Read, Dismiss All Notifications, Pause Notifications (1 hour, 3 hours, until tomorrow 9:00), Settings, About, PullPing Guide, What's New in PullPing (once a release has What's New pages), Support on Ko-fi and Quit. Control-click works too.

## PullPing Guide and What's New

**PullPing Guide** in the icon's right-click menu (also in the **Help** menu, **About** and **Settings → General**) opens a short paged tour: the menu-bar panel, accounts, Needs Me, notifications, the main window, Remind Me and Handle with Agent. It opens by itself once on a fresh install, after the Welcome window. **Skip**, **Esc** or the close button ends it on any page.

After an update that brings new features, a short **What's New** window shows them once. A launch at login opens nothing; instead the icon's right-click menu marks **What's New in PullPing** as New until you open it.

## The main window

![Main window](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/main-window.png)

Open it with **⌘1**, **Open Window** in the panel, or by opening PullPing again.

- **Sidebar:** Mail-style. The same rows for **All Accounts** and for each account (see [Whose turn it is](#whose-turn-it-is)), with counts and dots ([numbers and dots](#numbers-and-dots)): Needs Me counts everything that needs you, My Pull Requests its Your Turn section, Reviews its review requests, Issues the issues that need you; the dot covers every item the row lists. A collapsed account shows a dot when anything in it is new. Activity shows a dot while it has entries you haven't seen. Prefer one inbox per account? **Settings → General → Inbox → Per account.** Unified lists all accounts together, then each account.
- **List:** the row's sections. The search field searches every row and groups the results under their row's name. **Repository** in the toolbar (or **View → Repository**) shows one repository only, in the lists, the search and Activity; a bar above the list names it, with **Show All**. Counts and dots keep covering every repository, and the choice is not remembered after quitting. In Needs Me the selected row stays in place until you move on, even when reading it ended its reason (a mention, new comments, a reminder).
- **Detail:** the selected pull request with whose turn it is ("Your turn: Re-review needed"), its reviewers (with the commit a review was left on when the pull request moved on since), checks and recent activity (an issue shows its activity only), and the buttons Open in Browser and Mark as Read (or Unread), with Remind Me, Mute, Mute owner/name, Hide, Snooze Notifications and Stop Tracking under **⋯**.
- **Several at once:** ⌘-click, ⇧-click, ⇧↑/⇧↓ or ⌘A select several rows. The right-click menu, the **Pull Request** menu and the single keys act on all of them; the detail shows "N Items Selected", what they need, and Mark as Read, Open in Browser and More. A multi-selection is never marked read by itself, and opening more than 10 in the browser asks first.

## Activity

![Activity](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/activity.png)

**Activity**, the last row under All Accounts and under each account in the sidebar (also in the menu-bar icon's menu, the panel's **Activity** button and the Window menu), is a read-only log of everything that happened, whether or not it showed a panel:

- every event on a tracked pull request or issue, with chips for what PullPing did: **Notified** (a panel showed), **Phone**, and, for an event that needed you but stayed quiet, why (muted, snoozed, paused or notifications off),
- review reminders,
- every automation run and Handle with Agent launch (**Ran …** or **Failed: …**, with the error; what happened to an event for a linked session: sent, read, resumed or waiting, see [Live connection](Agent-Automations#live-connection); and, since 0.15.0, why an automatic run waits or did not start).

The filter button in the toolbar (filled while a filter is on) narrows it: **All**, **Needs Me** (events that asked something of you), **My PRs**, **Reviews**, **Runs**. Entries since your last visit are under **New**; leaving Activity (another row, or another window) marks them seen. Right-click a row for **Open in Browser** or **Copy Link**.

Newest first, by day, with search (repository, number, title, who, automation). Select a row to see its pull request in the detail; double-click or Return opens it in the browser, also once PullPing no longer tracks it. A newly tracked pull request's earlier history is not listed (it would flood the list); the first sync of an account adds nothing either.

Entries are kept for 30 days (**Settings → General → Keep activity for**: 7, 30 or 90 days) and at most 5000, in `~/Library/Application Support/PullPing/activity.jsonl`, one JSON object per line. `pullping activity` prints them, also while PullPing is not running: `--since 2d` (or `30m`, `1h`, a date), `--pr <url | owner/repo#n>`, `--limit <n>` (20 by default), `--json`.

## What the row actions do

| Action | Effect |
|---|---|
| Mark as read / Mark as unread | One command (**⇧⌘U**, **U**): clears the unread dot, or brings it back; when a mention, a comment on your pull request or a reminder had put it in Needs Me, it is back there. Mark all as read: **⌥⇧⌘U**. |
| Remind Me | In 1 hour, 3 hours, tomorrow at 9:00, next week at 9:00, or **Custom…** (**⌃⌘R**, **R**). See [Remind Me](#remind-me). |
| Snooze Notifications | Silences its panels and reminders for 15 minutes, 1 hour, 3 hours or until tomorrow 9:00. |
| Mute | Keeps it listed, silences panels and reminders, leaves it out of the menu-bar count. Find it under the **Muted** filter. |
| Mute owner/name | Mutes every pull request and issue of the repository, new ones too; they never start an automation on their own. Unmute it the same way or in **Settings → Repositories**; **Edit → Undo** reverses it. Unmuting one of its items unmutes only that one. |
| Hide | Removes it from every list and count, but it still notifies you. Find it under **Hidden**. Undo available. |
| Stop tracking | Removes it and ignores it from then on. **Edit → Undo** brings it back; **Settings → General → Reset Ignored Pull Requests** clears the whole ignore list. |

## Remind Me

**Remind Me ▸** (right-click menu, **Pull Request** menu, the detail's **⋯**) brings an item back to you later: in 1 hour, in 3 hours, tomorrow at 9:00, next week at 9:00 (7 days from today), or **Custom…** for any date and time (in the sheet, Return sets it: **R** then **↩** is tomorrow 9:00). Setting a reminder marks the item read; setting another replaces it; **Clear Reminder** removes it. Until then the row shows "Remind Tomorrow, 9:00 AM".

When it is due (checked every 30 seconds, also for reminders that came due while PullPing was closed), the item becomes new and needs you: "PullPing reminded you" in its activity and in Activity, a **Reminder** chip, a place in Needs Me (under Mentions, Assigned & Reminders unless something else already put it there) and in the count, and an Alert panel titled **Reminder** (see [Notifications](Notifications)). Reading the item ends it; Mark as Unread brings it back. A reminder is lost when you stop tracking the item, or when a merged or closed one leaves the list first; a switched-off account keeps its reminders until it is on again.

## Shortcuts

| Command | Menu | Single key |
|---|---|---|
| Refresh now | ⌘R | |
| Open the main window | ⌘1 | |
| Open in browser | ⇧⌘O | O or ↩ |
| Mark as read or unread / Mark all as read | ⇧⌘U / ⌥⇧⌘U | U |
| Mute or unmute | ⌃⌘M | M |
| Hide or unhide | ⌃⌘H | H |
| Remind Me ▸ Custom… | ⌃⌘R | R |
| Stop tracking | ⌘⌫ | |
| Settings | ⌘, | |

**Single keys** work while a pull request list has keyboard focus, in the main window and the menu-bar panel (not while typing in the search field), on the selected rows; VoiceOver says what changed ("Marked as read", "Muted"…). They work on non-Latin keyboard layouts such as Hebrew too. **Settings → Shortcuts** lists every shortcut and has the switch that turns the single keys off. To change a menu shortcut, see [the FAQ](FAQ#how-do-i-change-a-shortcut).

![Settings: Shortcuts, with the Single-key shortcuts switch and each pull request and app command with its menu shortcut and single key](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-shortcuts.png)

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
| Accounts | Add, label, pause (the switch) and remove accounts: [Accounts and tokens](Accounts-and-tokens) |
| Repositories | Track Issues, Track Issues in My Repositories, Other Repositories and Excluded Repositories ([Issues](#issues)); Muted Repositories, each with Unmute |
| Notifications | Style per reason (what is asked of you), auto-hide time, sound, Updates, Discussions, Waiting for My Reply (issues opened by bots), review reminders: [Notifications](Notifications) |
| Pop-ups | A style per case (Island by default, Hairline or Capsule) with Preview, Updates in a group, Restore Defaults: [Notifications](Notifications#pop-up-styles) |
| Menu Bar | Show in the Menu Bar, the menu-bar count and the reasons it counts, the menu-bar dot for new activity: [Numbers and dots](#numbers-and-dots) |
| Phone | ntfy server and topic, which events to send: [Notifications](Notifications#phone-notifications-ntfy) |
| Automations | Copy Setup Prompt, Run Automations, Live connection (the Claude Code plugin), Handle with Agent, Open With, Prompts, rules, repository folders, agent hooks, linked sessions (and their cleanup), recent runs: [Agent automations](Agent-Automations) |
| Shortcuts | Every keyboard shortcut (menu shortcuts and single keys), Single-key shortcuts on or off, Open Keyboard Settings… to change a menu shortcut: [Shortcuts](#shortcuts) |
| General | Check GitHub every 1 to 15 minutes (3 by default), Open at Login, inbox layout (unified or per account), how long to keep merged and closed pull requests, how long to keep [Activity](#activity), reset ignored pull requests, Guide (PullPing Guide), About (About PullPing, Welcome Guide, Support on Ko-fi) |

Every setting in these tabs (and a few with no switch, like `ignoreBots`) also has a command: `pullping settings` ([Every setting from the command line](Agent-Automations#every-setting-from-the-command-line)); accounts, items and repositories have `pullping accounts`, `pullping pr` and `pullping repos` ([The `pullping` command](Agent-Automations#the-pullping-command)). Tokens and sign-in stay here.

![Settings → Repositories: Track Issues, Track Issues in My Repositories, Other Repositories, Excluded Repositories and the Muted Repositories list with Unmute buttons](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-repositories.png)
