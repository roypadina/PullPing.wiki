# Notifications

When something on a pull request or issue you are tracking **needs you**, PullPing shows a small panel at the top right of the screen your mouse is on. It never takes keyboard focus, so typing in another app is never interrupted. Some things that ask nothing of you show too, as [updates](#updates), such as someone merging your pull request. Everything else is listed in [Activity](Usage#activity) without a panel. Your own actions never notify you, and with **Ignore bots** (`pullping settings set ignoreBots true`, since 0.11.0) neither do events by bots (GitHub Apps) or CI results: they go to Activity like your own.

Each pop-up says in one plain sentence what happened, then the details: who and how long ago, the title, the repository and number and the head branch (an issue: who opened it), then who said it where ("sam mentioned you in a review on src/sync/job.go") and what was said, as plain text with your @login highlighted; for a mention, the paragraph that names you. Types without text get a sentence: which checks failed, who approved and how many checks passed, what was pushed after your review, how long a review has waited. The last line, **Next:**, says what the pull request or issue needs from you now ("Fix the failing checks, then push", "Update the branch and resolve the conflicts"), or "Nothing to do" after a merge. It is left out when the sentence above already says it. Once a pull request is merged or closed it raises no conflict, CI, review or ready-to-merge pop-ups (GitHub keeps reporting conflicts on closed pull requests); comments and mentions on it still notify you, with "(already closed)" after the next step. Point at a pop-up (or a group row) for a **detail card** on its left with the full title, branch, author, the quote at length and chips for age, CI and approvals; the pop-up itself never resizes.

![An Alert panel](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/notification-alert.png)

## What notifies, and what is Activity only

A panel means "do something", or it is an [update](#updates). Each event gets a reason, or none:

| Reason | When |
|---|---|
| Review requested | a review is requested from you |
| Re-review | you are asked again after reviewing, or you requested changes (or your approval was dismissed) and the author pushed since |
| Team review requested | a review is requested from a team of yours |
| Changes requested | on your pull request |
| CI failed | on your pull request |
| Conflicts | your pull request starts conflicting with its base branch |
| Mentioned | anywhere |
| Assigned to you | anywhere |
| New issue | someone else opens an issue in a repository you watch (Settings → Repositories → Track Issues in My Repositories, Other Repositories, minus Excluded Repositories); issues already open when watching began never notify |
| New comments | comments and reviews on your pull requests and issues (and issues assigned to you, issues in repositories you watch, and discussions you started or wrote in) |
| Ready to merge | your pull request is approved, its checks are green (or it has none) and GitHub says it can merge; also when that becomes true after CI passed |
| Updates | nothing is asked of you, but you should know: see [Updates](#updates) |

Everything else is **Activity only**: an approval while CI still runs, everything on other people's pull requests that doesn't ask you for something (merges, closes, comments that don't mention you), and the updates you did not tick. Automation rules and hooks still run on every kind of event, panel or not; an automation in Ask mode still shows its Run button.

## Updates

Since 0.15.0, a banner tells you when someone else merges, closes or reopens your pull request or issue, marks an answer in a discussion you take part in, or opens a new discussion in a repository you watch (with [Track discussions](Usage#discussions) on). An update never puts anything in Needs Me.

- **How they show:** **Settings → Notifications → Notify Me When → Updates: nobody waits for you**: Off, Banner (default) or Alert.
- **Which ones:** the **Updates** checklist on the same tab. On by default: New discussions; Merged, closed, reopened; Answer marked. Off until you tick them: Pushes, CI results (failing CI on your pull request always has its own reason, above), Labels and titles, Draft and ready changes. Except for New discussions, they are about your own pull requests, issues and discussions (the ones you wrote in too).
- **Another list for one repository:** `pullping settings set updateKindsByRepo '{"octo-org/widgets":["merged","closed"]}' --merge`. It is used instead of the checklist, not added to it. `octo-org/*` covers all of an owner's repositories, the repository's own list wins, and an empty list means no updates from there. `pullping settings set updateKindsByRepo --remove octo-org/widgets` goes back to the checklist.

## Styles: Off, Banner, Alert

Set per reason in **Settings → Notifications**.

![Settings: Notifications](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-notifications.png)

| Style | Behavior |
|---|---|
| Off | No panel for this reason (the event is still in Activity). |
| Banner | Hides itself after 5, 8 (default), 12 or 20 seconds. Hovering pauses the timer. |
| Alert | Stays until you act on it. A review request, re-review or reminder panel also closes by itself once the review no longer waits on you. |

**Defaults.** Alert for review requested, re-review, changes requested, CI failed, mentioned, assigned to you and new issue; Banner for team review requested, conflicts, new comments, ready to merge and updates. Updating from 0.6 keeps your choices: each reason takes the stronger of the old per-kind styles behind it (review requested from "Review requested" on others' pull requests, ready to merge from "Review approved" and "CI passed" on yours, and so on), and a kind you had turned off stays off.

Other settings on that tab: **Show Notifications** (the master switch: off means no panels and no reminders, the menu-bar count still updates), **Auto-hide banners after**, and **Play Sound** (a sound once when panels appear).

## One panel per pull request

The panel's title is the reason ("Review requested", "Re-review needed", "Changes requested", "CI failed", "Ready to merge", "Mentioned"…), not the kind of event. Several events on the same pull request merge into one panel ("Changes requested · 2 updates"). When two or more are on screen together they share one [group](#group) card; only one notification panel is ever on screen. Clicking the panel's **Open** opens the pull request in your browser and marks it read.

Every action on a panel also exists in the menu-bar panel and the menus, for keyboard and VoiceOver use. New notifications are announced to VoiceOver.

## Pop-up styles

Panels come in three styles, chosen per kind of notification in **Settings → Pop-ups**:

| Style | Look | Default for |
|---|---|---|
| Island | A card in soft sky colours, light or dark like your Mac, always open | Every case (since 0.11.0) |
| Hairline | The same card, plain, always open | A choice per case |
| Capsule | A one-line pill that opens when you point at it | A choice per case |

A Capsule keeps its title on its one line; it opens in place without moving anything else, and its pin keeps it open. Notifications with a Run button and PullPing's own messages open fully. **Preview** next to each row shows an example; **Restore Defaults** puts every style (and Updates in a group) back. A preview sets a real notification aside until you close it. A change applies to the next notification. The state is always a symbol and a word, never colour alone; Increase Contrast, Reduce Transparency and Reduce Motion are honoured.

![Settings: Pop-ups](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-popups.png)

## Group

When two or more notifications are on screen together, they share one card, and it never moves other windows: newest first, one row per pull request, issue or PullPing message; a closed row shows its state, title, repository and branch. Up to five rows show, fewer on a small screen; the footer says "+N more" beside **Open PullPing**. The card grows downward from a fixed top.

Click a row (or its chevron) to open it in place: what was said (up to five lines) and its buttons (**Open**, or the first **Run …** or agent button when there is one, then **Snooze ⌄**, **Mute**) appear below, and the row that was open closes. Pointing never changes the card's size: while you point at it, new notifications and rows that go wait until the pointer leaves (at most 10 seconds). Changes requested, CI failures, conflicts, rows with a Run offer and PullPing's own messages start open; a click closes them too. **Settings → Pop-ups → Updates in a group** picks **Click to expand** (default) or **Always expanded** (every row open); **Preview** shows an example. The card header has **Dismiss All** (clears every update, also those under "+N more", and closes the card) and every row has its own ✕ that works without opening the row; dismissing the last row closes the card.

A single notification keeps its own style. A group with an Alert row or a Run button stays until you close it; otherwise it hides like a Banner, and pointing at it pauses that.

![A group of notifications](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/notification-digest.png)

## Panel buttons

| Button | What it does |
|---|---|
| Open | Opens the pull request in your browser and marks it read |
| Snooze ⌄ | Hides the pop-up now and shows the same pop-up again In 15 Minutes, In 1 Hour, In 3 Hours or Tomorrow at 9:00, marked "Snoozed … ago" (no second phone push); **When it changes** waits for the next update; **Mute this PR…** silences it |
| Run Now, Cancel | On a pull request whose rule [waits before starting](Agent-Automations#wait-before-starting): start the run now, or drop it |
| Mute PR (Mute Issue, Mute Discussion) | Keeps it listed, silences its panels and reminders |
| Close (✕) | Dismisses this panel only |

Every button has a tooltip.

## Review reminders

While a review or re-review waits on you on an open, non-draft pull request (a team request too, while Team review requested isn't Off), the panel shows again every 15, 30, 60 (default), 120 or 240 minutes, or never: "Still waiting on your review (requested 3 h ago)", "Still waiting on your re-review". Set it in **Settings → Notifications → Review Reminders → Remind me every**.

Reminders stop when you review, the request is removed, the pull request is merged or closed, or you mute or snooze it. Since 0.15.0 there are fewer of them:

- **None while it is the author's turn:** when your last review or comment is newer than the latest commit, the latest review request and the author's last comment, review or reply. They come back when the author does one of those. Bots and other reviewers don't count.
- **One a day once your agent is on it:** when one of your review rules already started an agent on the newest commit. PullPing sees that the session started, not that the review is done, so the reminder doesn't stop. New commits, a new review request or a new comment bring back the usual interval.

Either way the pull request stays in Needs Me and in the counts.

A reminder comes right after PullPing checks GitHub (so it can be up to one check interval late, on data at most a minute or two old), and an open panel shows only the newest one. Since 0.7.2, a review panel left on screen closes by itself at the next check after you review.

## Remind Me, snooze, mute, hide, stop tracking

| Action | Effect |
|---|---|
| Remind Me | At the time you pick, the item is new and in Needs Me again, with an Alert panel titled **Reminder** ([Remind Me](Usage#remind-me)). |
| Snooze Notifications | Silences its panels and reminders for a while (15 minutes, 1 hour, 3 hours, tomorrow 9:00). The main window's and menus' Snooze; a pop-up's **Snooze ⌄** brings that pop-up back instead (above). |
| Mute | Keeps the pull request listed (in its row with a Muted chip, and under **Muted & Hidden**), silences its panels and reminders, and leaves it out of the menu-bar count. |
| Mute owner/name | The same for every pull request and issue of the repository, including ones tracked later (a new pull request or issue there arrives muted: Activity lists it as "Not shown: muted"); none starts an automation on its own. Unmute it from any of its rows or in **Settings → Repositories**; unmuting one item only notifies for that one again. **Edit → Undo** reverses Mute owner/name and Unmute owner/name. |
| Hide | Removes it from every list and count (only under **Muted & Hidden**), but it still notifies you. |
| Stop tracking | Removes it and ignores it from then on. |

Snooze keeps an item quiet until a time and does nothing then; Remind Me brings it back to you at a time. A **Reminder** panel is always an Alert and always counts in Needs Me (no setting); it shows nothing while notifications are off or paused, or the item is muted or snoozed, but the item still becomes new. Tick **Reminder** in Settings → Phone to get it on your phone too.

Use these from the panel, the menu-bar panel's right-click menu or the main window. **Hide** and **Stop Tracking** have an Undo (**Edit → Undo**).

## Pause

Right-click the menu-bar icon → **Pause Notifications** for 1 hour, 3 hours or until tomorrow 9:00. Panels, phone notifications and reminders stay quiet until then. **Dismiss All Notifications** closes the panels on screen.

## Phone notifications (ntfy)

PullPing can also send pushes to your phone through [ntfy](https://ntfy.sh), an open-source notification service. It is optional and off until you set a topic.

![Settings: Phone](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-phone.png)

1. Install the ntfy app on your phone (iOS or Android).
2. Pick a topic name nobody else will guess, and subscribe to it in the ntfy app. Treat the topic like a password: on a public server, anyone who knows it can read it.
3. In PullPing open **Settings → Phone**. Enter the **Server** (default `https://ntfy.sh`; use your own server's address if you run one) and the **Topic**.
4. Click **Send Test Notification**. Your phone should buzz with "Phone notifications work."
5. Tick the kinds of event to send, for **Mine** and for **Others**. Nothing is sent until you tick one.

Details:

- **Same rules as panels:** never your own actions, never muted, snoozed or paused pull requests. Review reminders follow "Review requested". If **Show Notifications** is off, nothing is sent.
- **Independent of the desktop panels:** chosen per kind of event, not per reason, so a passing CI run can go to your phone though it shows no panel. In a discussion you only watch, only what also has a reason on your Mac goes out. A kind can go to the phone only. An event whose reason is set to Alert on the desktop (Settings → Notifications) goes out at ntfy's high priority, the rest at default priority.
- **Tap to open:** tapping the notification opens the pull request, issue or discussion on GitHub.
- **Access token (optional):** for a protected ntfy server. Kept in your login keychain, never in a file.
- **Fallback topic URL (optional):** a full topic URL (`https://host/topic`) PullPing tries when your server times out or answers with an error. Also in the keychain. Fallback sends carry no access token.
- **What is sent:** a title like "Review requested: owner/repo #12", the pull request's or issue's title, the actor and a short summary of the latest activity, and a small trace footer (sender, flow, event id, log hint). The sender line includes your Mac's short host name. Only your ntfy server (and the optional fallback) receives it.

## Limits

PullPing polls GitHub, so an event can arrive up to one check interval late (3 minutes by default, 1 to 15 in Settings → General). macOS offers no API to detect Focus or Do Not Disturb, so panels appear even during a Focus; turn notifications off in Settings → Notifications, or use **Pause Notifications**, to silence PullPing.
