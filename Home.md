# PullPing

**Know when your pull requests need you.** A small native macOS menu-bar app that tracks every GitHub pull request (and issue) you are involved in, across several accounts, and tells you when something happens: a review, a comment, a failing check, a request for your review.

```bash
brew install --cask roypadina/tap/pullping
```

[Website](https://apps.roypadina.synology.me/apps/pullping/) · [Repo](https://github.com/roypadina/PullPing) · [Releases](https://github.com/roypadina/PullPing/releases)

![PullPing status panel](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/status-panel.png)

## Pages

- **[Installation](Installation)**: Homebrew, release zip, first launch (not notarized), upgrade, uninstall.
- **[Usage](Usage)**: what is tracked (issues and discussions too), the menu-bar panel, the main window, filters, row actions, shortcuts, `pullping://` links.
- **[Accounts and tokens](Accounts-and-tokens)**: classic and fine-grained tokens, SSO, several accounts, rate limits.
- **[Notifications](Notifications)**: Banner and Alert panels, updates, review reminders, snooze, mute, hide, pause, phone pushes through ntfy.
- **[Agent automations](Agent-Automations)**: start Claude Code or Codex on a pull request event: rules, agent hooks, Handle with Agent, linked sessions, the live connection and its Claude Code plugin, the `pullping` command.
- **[Permissions](Permissions)**: none, and what that means for tokens and login.
- **[Troubleshooting](Troubleshooting)**: icon missing, nothing shows up, token problems, late or missing notifications.
- **[FAQ](FAQ)**: what is tracked, issues, polling, Focus, GitHub Enterprise, privacy, going back a version.
- **[Building from source](Building-from-source)**: SwiftPM, tests, `build.sh`, signing, release zip.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick start

1. Install with the command above and open **PullPing** from `/Applications`. A menu-bar icon appears (no Dock icon). See [first launch](Installation#first-launch-not-notarized) if macOS blocks it.
2. Add an account: **Add Account…** in the Welcome window, or **Settings → Accounts**. You need a personal access token: see [Accounts and tokens](Accounts-and-tokens).
3. Click the menu-bar icon to see what needs you: reviews to do, your pull requests to fix or merge, mentions. **⌘1** opens the main window.
4. Choose how loud PullPing is in **Settings → Notifications**: Off, Banner or Alert for each reason. See [Notifications](Notifications).

The first sync of an account is silent: PullPing learns what already exists and only tells you about what happens afterwards.

## What it does

| Feature | What you get |
|---|---|
| Every pull request you are in | Opened by you, assigned to you, your review requested (directly or through a team), or you commented, reviewed or were mentioned |
| Issues too | Opened by you, assigned to you, or you commented or were mentioned, plus every open issue in your repositories (a **New issue** notification when someone opens one); an **Issue** chip on the row, **Completed** or **Not planned** once closed; **Settings → Repositories → Track Issues** turns them off |
| Discussions | Optional: GitHub Discussions in the repositories you watch, in a list of their own |
| Several accounts | Personal and work, each with its own token and label; one unified inbox or one inbox per account |
| Menu-bar panel and main window | Sorted by whose turn it is: Needs Me, My Pull Requests (Your Turn, Waiting on Others, Drafts), Reviews (Needs Your Review, Team Requests, Reviewed), Issues, Discussions, Watching, Closed. The panel opens with one sentence ("10 of 20 need you"), and a colour on each item says whose turn it is; search and a detail view in the main window |
| Waiting for My Reply | Open issues and discussions in repositories you own where someone else wrote last |
| Calm notification panels | When something needs you, plus a banner for updates such as someone merging your pull request; Banner (hides itself) or Alert (stays) per reason, never takes keyboard focus, one panel per pull request or issue, as an Island card that says who did what and where (repository, branch, what was said; Hairline or Capsule per kind if you like), Snooze ⌄ brings a pop-up back later, and two or more at once grouped into one card (click a row to open it); everything else in Activity |
| Review reminders | A nudge every 15 to 240 minutes while your review is requested, none while it is the author's turn |
| Snooze, mute, hide | From the panel, the menu bar and the main window; mute a whole repository, new items too |
| Repositories | Leave repositories out of the issues you watch; show one repository at a time in the window or the panel |
| Phone pushes | Optional, through [ntfy](https://ntfy.sh), chosen per kind of event |
| Agent automations | Optional: start Claude Code or Codex in a terminal on a pull request event, from rules, agent hooks or the **Handle with Agent** button; asks first by default. With the Claude Code plugin, new events reach a session that is already open. See [Agent automations](Agent-Automations) |
| Command line | Every setting has a command, with export and import: [`pullping settings`](Agent-Automations#every-setting-from-the-command-line) |

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary). Only GitHub is contacted (`api.github.com`; `github.com` for Sign in with GitHub and the daily update check; `avatars.githubusercontent.com` for account pictures), plus your ntfy server if you set up phone notifications and, in release builds, a small feedback relay (one anonymous usage report a day, which you can turn off, and the reports you send). No crash reporting.

## Support

If PullPing saves you from a forgotten review, you can support its development. It's optional and always appreciated.

Once in a while, PullPing asks too. A small receipt card shows up about 10 seconds after you close the menu-bar panel, when a pull request of yours was just merged or approved and nothing else needs you: no review asked of you, nothing to fix, no reminder due, no account error, no failure in the last hour. It only appears after PullPing has pinged you more than 50 updates (counted from the version that added this card) and at least 7 days have passed, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If a notification or a PullPing window opens while the card is still open, it closes and counts as a snooze (closed within 10 seconds, it doesn't count toward the 3 a year); one left unanswered for 5 minutes, or when you step away, fades and counts as a snooze too. It never takes keyboard focus (its answers are also in the right-click menu), and its counts stay on your Mac.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
