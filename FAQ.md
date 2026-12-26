# FAQ

## Which pull requests does PullPing track?

Open pull requests that you opened, that are assigned to you, that request your review (directly or through a team), or that you commented on, reviewed or were mentioned in. Merged and closed ones stay for 1, 3 (default), 7 or 14 days so a late comment still reaches you.

## Which issues does PullPing track?

Since 0.4.0, open issues you opened, are assigned to, commented on or were mentioned in, with an **Issue** chip on the row and **Completed** or **Not planned** once closed. Since 0.7.0 also every open issue in the repositories your accounts own (**Settings → Repositories → Track Issues in My Repositories**, on by default) and in the **Other Repositories** you add (`owner/name` or `owner/*`, at most 20); they stay under **Issues ▸ In My Repositories** while open. Comments, mentions, assignments, label changes, renames, reopening and closing are tracked like pull request events; a new issue in your repositories, mentions, assignments and comments on your issues (and on issues in your repositories) notify, the rest is in Activity. **Settings → Repositories → Track Issues** turns them all off. See [Usage](Usage#issues).

## Why no notification for issues that were already open?

PullPing remembers when it started watching each repository (or `owner/*`): when you updated, added the repository, or turned the switch back on. Issues opened before that are listed quietly, marked read; only issues opened after it notify, also one opened while your Mac was off. Issues you open yourself never notify you.

## Does it track GitHub Discussions?

Yes, since 0.15.0, when you turn it on: **Settings → Notifications → Track discussions in watched repositories**. It follows the same repositories as the watched issues. See [Usage](Usage#discussions).

## Can I watch issues in only some of my repositories?

Yes, two ways, both in **Settings → Repositories**. List the ones to leave out under **Excluded Repositories** (`owner/name`, at most 20). Or turn **Track Issues in My Repositories** off and list the ones you want under **Other Repositories**. Either way, issues you opened, are assigned to or are mentioned in stay tracked. See [Usage](Usage#issues).

## What if my repositories have more than 500 open issues?

PullPing starts with the 500 newest open issues of the watched repositories and then follows every newer one; older ones are not listed. Issues you are part of are tracked as before, whatever their age.

## Does it change anything on GitHub?

Only when you click Post. PullPing reads: it runs read-only queries against the GitHub API. The only writes come from a [background run](Agent-Automations#background-runs-and-drafts)'s draft: you open the draft, edit it, choose Comment, Request changes or Approve, and click Post; PullPing then posts that one review with the account's token. A drafted reply on an issue or in a discussion posts one comment the same way (Post Comment). Background runs are off by default, and no setting, rule or command posts on its own. PullPing never merges, closes or pushes anything.

## Can I use several GitHub accounts?

Yes, as many as you like, each with its own token. Switch between All and each account in the panel, or choose one inbox per account in **Settings → General → Inbox → Per account**. See [Accounts and tokens](Accounts-and-tokens).

## Classic or fine-grained token?

Classic is simpler and gives complete CI status: scopes `repo` and `read:org`. Fine-grained tokens work too, with one token per organization and the permissions listed in [Accounts and tokens](Accounts-and-tokens#fine-grained-token); CI status may be incomplete with them.

## Why does a notification arrive a few minutes late?

PullPing polls GitHub instead of receiving pushes, every 3 minutes by default (1 to 15 in Settings → General). **Refresh now** (⌘R) checks immediately. It also checks after wake and when the network comes back.

## Why not use GitHub's own notifications?

GitHub's notification inbox lives on the website, one account at a time. PullPing keeps every account's pull requests in one menu-bar panel, shows CI and review state at a glance, and nudges you again until a requested review is done.

## Does it respect Focus and Do Not Disturb?

No. The panels are PullPing's own windows, and macOS offers no API to detect Focus, so they appear during a Focus too. Use **Pause Notifications** (right-click the menu-bar icon) for an hour, three hours or until tomorrow 9:00, or turn notifications off in Settings → Notifications.

## Can it count something other than "needs me"?

Yes: **Settings → Menu Bar → Menu bar count**: pull requests that need you (default), all unread, or no number. With "need me", **Count in the Menu Bar** has a switch per reason: review requested from you, re-review (re-requested, or updated after you requested changes), review requested from your team, changes requested, CI failed, conflicts, unread mentions, assigned to you (while the assignment is unread), new issues in your repositories (until read), new comments or reviews on your pull requests and issues, ready to merge, issues and discussions in your repositories waiting for your reply. A reason you switch off leaves the Needs Me list too. The all unread and no number choices are for the menu-bar icon only: the window always counts what needs you, and a dot marks new activity ([Numbers and dots](Usage#numbers-and-dots)).

## Why did the number in the menu bar go up after an update?

Version 0.15.0 added **Waiting for My Reply**: open issues and discussions in repositories you own where someone else wrote last. They count until you reply. To leave them out, turn off **Issues and discussions in my repositories waiting for my reply** in **Settings → Menu Bar**. See [Usage](Usage#waiting-for-my-reply).

## What does Hide do, compared with Mute?

Mute keeps the pull request listed but silences its panels and reminders and leaves it out of the count. Hide removes it from every list and count but it still notifies you. Stop Tracking removes it and ignores it from then on. See [Notifications](Notifications#remind-me-snooze-mute-hide-stop-tracking).

## Can I silence one repository?

Yes: right-click any of its pull requests or issues and choose **Mute owner/name** (also in the **Pull Request** menu). Everything in it, new pull requests and issues too, stays listed but never notifies, never counts and never starts an automation on its own. You can still unmute one item of it. Unmute the repository the same way or in **Settings → Repositories**; **Edit → Undo** reverses it. To stop seeing its issues at all, use Excluded Repositories (above). To see only one repository for a moment, use the **Repository** filter in the window's toolbar or **More ▸ Repository** in the panel.

## Does it work with GitHub Enterprise Server?

Not yet. PullPing talks to github.com only.

## Is there a rate limit?

GitHub gives each token 5,000 API points per hour; PullPing uses a small fraction. If a token runs low, PullPing pauses refreshing until the limit resets and shows "Rate limited" on the account.

## What does PullPing send over the network, and where do tokens live?

Only `api.github.com` (plus `github.com` for Sign in with GitHub and the daily update check, and `avatars.githubusercontent.com` for account pictures), plus your ntfy server if you set up phone notifications, plus the feedback relay (release builds). Tokens live in your login keychain and are sent only to GitHub. Release builds also send one anonymous usage report a day (app and macOS version, how the app was installed, its update settings, which features are on, counts such as pop-ups shown and launches; never repository names, titles, accounts or topics), which you can turn off in Settings → General → Usage Data, and the bug reports and feature requests you write, through a small relay on Cloudflare that stores them and forwards the usage data to TelemetryDeck; neither stores your IP address. No crash reporting. Your pull request data stays in `~/Library/Application Support/PullPing`. See [Permissions](Permissions).

## Can I go back to an older version?

Upgrades are fine; going back costs you settings. Accounts and tokens are always kept.

**From 0.15.0 to 0.14.x:** version 0.14.x cannot read the settings 0.15.0 saves, so the app's settings (notifications, repositories, menu bar, phone) go back to the defaults. Your rules stay, but they lose what 0.14.x doesn't know: a rule no longer waits before starting, and **Applies to** is ignored, so check your automatic rules first. If you tracked discussions, PullPing also starts over with a silent first sync. `pullping settings export <file>` before you go back keeps a copy that 0.15.0 can import later (without the ntfy topic).

**From 0.4.0 to 0.3.0:** version 0.3.0 cannot read the state and settings 0.4.0 writes: it moves the state aside to `state.broken.json` in `~/Library/Application Support/PullPing` and starts over with a silent first sync, and your settings go back to the defaults.

## Where can I see past notifications?

In the main window's sidebar, under **Activity** (or **Activity** in the menu-bar icon's menu). It lists every event PullPing saw in the last 30 days, also the ones that showed no panel (most of them: only what needs you and the updates you picked notify), whether it notified you or went to your phone, why one that needed you stayed quiet (muted, snoozed, paused, notifications off), and every automation run. **Needs Me** above the list shows only the events that asked something of you. `pullping activity` prints the same from the command line. See [Usage](Usage#activity).


## Why no notification when CI passes, or for a push?

A notification means something needs you: a review, a fix on your pull request, a merge you can do, a mention or an assignment. Since 0.15.0 a banner also tells you when someone else merges, closes or reopens your pull request or issue. CI passing on its own, new commits, labels, titles and draft changes are listed in **Activity** without a panel until you tick them in **Settings → Notifications → Updates**. CI passing that makes your pull request ready to merge always notifies ("Ready to merge"). Phone pushes are chosen per kind of event in **Settings → Phone**. See [Updates](Notifications#updates).

## How do I change a shortcut?

Menu shortcuts: open **Settings → Shortcuts → Open Keyboard Settings…**, then under **Keyboard Shortcuts → App Shortcuts** add PullPing and type the menu title exactly, for example `Mark as Read` (a toggling item has two titles: add `Mark as Unread` too). ⌃⌘R belongs to **Custom…** inside the **Remind Me** submenu, so type `Custom…` (with the ellipsis character) to change it. The single keys (O, U, M, H, R) cannot be changed; **Settings → Shortcuts → Single-key shortcuts** turns them off.

## Can I automate it?

There are `pullping://` links for Shortcuts and Raycast: `pullping://open`, `pullping://open?pr=<id>`, `pullping://refresh` and `pullping://settings`. See [Usage](Usage#pullping-links). There is also the `pullping` command, for automations (below) and, since 0.15.0, for every setting: [Every setting from the command line](Agent-Automations#every-setting-from-the-command-line).

## Can PullPing start Claude Code or Codex?

Yes, since 0.5.0, and only when you set it up: a rule in **Settings → Automations**, a hook an agent adds with `pullping hook add`, or the **Handle with Agent** button on notifications. It opens the agent in Terminal, iTerm2, Ghostty, Ghostex or your own command line, asks first by default and never adds a permission flag. The easiest way to set it up is to let your agent do it: **Settings → Automations → Copy Setup Prompt**, paste it into Claude Code or Codex. See [Agent automations](Agent-Automations).

## Why isn't it notarized?

Notarization needs a paid Apple Developer account. PullPing is open source and signed with a self-made certificate; see [Installation → First launch](Installation#first-launch-not-notarized).

## Why is it free?

I build small Mac tools to fix annoyances in my own day, then share them free and open source. If PullPing saves you from a forgotten review, a coffee on [Ko-fi](https://ko-fi.com/roypadina) keeps the next one coming. ☕

## Does a new review reach the agent session that is already open?

With the Claude Code plugin, yes: `pullping setup install --claude`; an open session usually connects within a minute. Without it, or with another agent, the event waits until the session closes, and a notice says so. PullPing never starts a second copy of an open session. See [Live connection](Agent-Automations#live-connection).
