# Agent automations

Since 0.5.0, PullPing can start a local coding agent ([Claude Code](https://docs.anthropic.com/en/docs/claude-code) or [Codex](https://github.com/openai/codex)) in a terminal when a pull request or issue event arrives. It writes the prompt to a file and a small script and opens a terminal that runs it. It never types into the agent, never reads its output and never adds a permission flag. With the [live connection](#live-connection) it also hands an open session the next event. Nothing runs until you (or an agent, with `pullping`) add a rule or hook, or turn on Handle with Agent.

![Settings: Automations](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-automations.png)

## Set it up with your agent

**The easiest way to configure all of this is to let your agent do it with you.** Paste this into Claude Code or Codex (or click **Settings → Automations → Copy Setup Prompt**): it reads PullPing's own setup guide and asks you one question at a time.

```
Set up PullPing agent automations with me. Run `pullping setup guide` (the app itself:
/Applications/PullPing.app/Contents/MacOS/PullPing setup guide), read all of it, then follow it step by step:
ask me each question, apply my answers with the pullping commands it lists, and verify at the end. It includes the
Claude Code plugin that keeps a live connection to PullPing. Do not turn on anything that runs automatically, reads
my agent history or posts to GitHub unless I say yes to that exact question.
```

The guide covers the agent and its wrapper command, where sessions open, your repository folders, the Handle with Agent button, linking sessions to pull requests, the live connection, the prompts, optional rules, and a dry run at the end (`pullping handler run --pr <ref> --dry-run`). The copy the agent reads ships inside the app, so it matches your version; the same text is in the repo at [`docs/agent-setup.md`](https://github.com/roypadina/PullPing/blob/main/docs/agent-setup.md). `pullping setup status` shows what is set.

## Rules

**Settings → Automations → Add Rule…** A rule says:

- **Events:** the kinds of event it reacts to (comment added, CI failed, review approved, …; `pullping kinds` lists them). **New issue** (`issueOpened`, since 0.7.0) fires when someone else opens an issue in a repository you watch (Settings → Repositories → Track Issues in My Repositories): for example `pullping rule add --name "Triage new issues" --on issueOpened --repos 'octo-org/*'`. It never fires on an issue you opened, so a **Mine** rule never matches it.
- **Applies to** (since 0.15.0): Pull requests that involve me, Issues, Discussions (`--applies-to involved,issues,discussions`). Every rule stays on pull requests and issues until you tick Discussions. **New discussion** and **Answer marked** only arrive on discussions.
- **Pull requests:** Any, Mine (what you opened) or Others; optionally only some repositories (`owner/name` or `owner/*`; `!owner/name` or `!owner/*` leaves those out, e.g. `--repos '!octo-org/*'` = every repository but octo-org's) and only events by some logins (**Only from**).
- **My review** (since 0.11.0): run only while your own review of the pull request is in that state: Not reviewed (none, or dismissed; your own pull requests count as none), Changes requested, Approved (since 0.15.0 also for the push that dismissed your approval), Commented, or **Changes requested or commented** (since 0.14.0: your latest review asked for changes or only commented, so one re-review rule covers both); Any by default (`--my-review none|changes-requested|approved|commented|not-approved|any`). Example: re-review only where you asked for changes, `--on newCommits --my-review changes-requested`.
- **Mode:** Ask (default) or Run automatically. See [Ask or run](#ask-or-run).
- **Wait before starting** (since 0.15.0, rules that run automatically): see [below](#wait-before-starting).
- **Agent:** Claude or Codex, with an optional **Command** that replaces `claude` or `codex` (a wrapper function, for example).
- **Open in:** the terminal (see [Where it opens](#where-it-opens)).
- **Opens** (since 0.14.0, rules that run automatically): Open & Show, Open Without Showing, or the default from **Automatic runs** (`--focus show|keep|default`; see [Open & Show or Open Without Showing](#open--show-or-open-without-showing)).
- **Working directory:** default `{repo_dir}`, the repository's clone (see [Repository folders](#repository-folders)).
- **Session:** a new session, or **The pull request's linked session** (see [Linked sessions](#linked-sessions)).
- **Prompt:** text with [placeholders](#prompt-placeholders), and **Runs per pull request** (**Runs per issue** on a rule that only runs on issues; 3 by default, 1 to 50, or `--repeat <n>`).

**Try with Latest Pull Request** runs the rule right away on your most recent pull request, so you can check the prompt. **Recent Runs** at the bottom of the tab shows what started and what failed, with the whole error message.

![The rule editor](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/rule-editor.png)

### Wait before starting

A rule that runs automatically can wait first, so you can do the work yourself (`--delay 30m`, `2h` or `1d`; at most 7 days; 0, the default, starts at once). Nothing starts, opens or reaches a session until the time is over.

- It counts from the first event. More events on the same pull request in that time are the same run, with the newest commit.
- When the time comes, PullPing checks the pull request again and starts only if it still asks for it. If you reviewed it meanwhile, the request was withdrawn, it was closed or the rule is off, nothing starts and Activity says why.
- The pop-up and the pull request's details say "Starts at 14:30", with **Run Now** and **Cancel**. In the shell: `pullping runs --waiting`, then `pullping run now <id>` or `pullping run cancel <id>`.
- The wait survives a restart and sleep. A run you start by hand doesn't wait.

```bash
pullping rule add --name "Review for me" --on reviewRequested --auto --delay 30m
```

### Runs that wait

Since 0.15.0, an event that comes at a bad moment is kept, not lost. Activity says what a run waits for and how it ended.

- **Within 10 minutes of the rule's last run** on the same pull request: one run starts on the first check after that, for the newest commit, unless a run already covered it. A connected session that is working right now gets the event at once.
- **A push while your first review of a pull request still runs:** a connected session is told at once. When the review is posted, or 30 minutes after the review started (or after the last such message), one re-review starts for the newest commit, unless the review covers it. If no review was posted, the first review's rule runs again, once.
- **Stacked pull requests** (one's base branch is another's head branch, same repository and author): a push moves all of them, so rules on new commits or review requests start **one** run for the whole stack. It waits until the pushes have been quiet for 3 minutes, 15 minutes at most. The run lists every pull request that moved, bottom first, and links them all to the session that does the work.
- **Missed runs are caught up.** When an automatic review or re-review rule fits an open pull request, and for 30 minutes its newest commit has had no review of yours, no run and nothing waiting, PullPing queues one run. At most once per commit. What was there before starts nothing: before the update, before you added an account, or while no rule fitted or Run Automations was off. Your own pushes and rules with **Only from** are never caught up. What arrives during a pause is, after it. While a review request is open and you have not reviewed, a later push counts as missed too.

### Limits and their notices

- **Runs per pull request used up:** a notice says the rule reached its limit, once per pull request and rule, with **Run Anyway** (one more run) and **Open Settings**. Raise the limit in the rule, or with `pullping rule edit <id> --repeat <n>` (up to 50).
- **3 failed starts** on a pull request: the rule stops there until the next commit. A notice shows the last error, with the same two buttons. The same error on several pull requests shows one notice.

Every stopped run has a line in Activity.

## Agent hooks

A hook is a rule for one pull request, issue or discussion, added from the command line, usually by the agent that opened it: "resume this session when the pull request is approved or commented on".

```bash
pullping hook add --pr "$(gh pr view --json url -q .url)" --on reviewApproved,reviewChangesRequested,comment \
  --session "$CLAUDE_CODE_SESSION_ID" --prompt "Review what changed on {pr_url} since my last turn and act on it."
```

A hook runs once and is then removed; an unused one expires after 14 days. Hooks show under **Settings → Automations → Agent Hooks** and in the main window's detail for their pull request.

## Ask or run

An automation asks by default: the notification gets a **Run …** button and stays until you act, and the pull request's right-click menu and the main window's toolbar get **Run Automation**. **Run automatically** starts it at once. **Settings → Automations → Run Automations** (or `pullping automations off`) turns every automation off.

## Handle with Agent

![Notifications with agent buttons](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/notification-agent.png)

Turn it on in **Settings → Automations → Handle with Agent** (or `pullping handler on`). Every card in the menu-bar panel, the notifications you pick and the pull request's menu get a **Handle with Agent** button: one click starts your agent on that pull request or issue with a prompt you can edit (by default: read it with `gh`, then the task of its scenario, see [Prompts](#prompts); a new session links itself to the pull request and, when a round ends, does what the `sessionLife` prompt text says). Once a run starts (a click, or a rule on its own), the pop-up stops asking: its buttons give way to a status line ("Starting…", then "Agent running · … in Ghostex") and it goes about 5 seconds later. A run that can't start shows its error there instead and stays until you close it; in a group, only that pull request's row changes.

- **Which notifications:** **Edit…** picks the kinds of event (`pullping handler set --on <kind,…|all>`). By default: comments, mentions, review requests, reviews, assignments, CI failed, ready for review, reopened, new issues and new discussions. Only events that need you and the updates you picked show a notification at all (see [Notifications](Notifications#what-notifies-and-what-is-activity-only)), so the button appears on those; the pull request's menu always has it.
- **Which items** (since 0.15.0): **Applies to** in the same sheet, as in a rule. Pull requests and issues by default; discussions once you tick them (`pullping handler set --applies-to involved,issues,discussions`).
- **Same choices as a rule:** agent, optional command and the working directory (`{repo_dir}`). It opens with the default under [Open With](#open-with).
- **With a linked session** the button becomes **Resume Session** and **New Session**.
- **More choices:** the chevron next to the buttons, the pull request's **Handle with Agent ▸** menu (right-click a row, the detail toolbar, the **Pull Request** menu) list every Open With place and **Resume Without Prompt**, which continues the linked session without sending it anything (`pullping session resume --no-prompt`).
- It never runs on its own and has no run limit; a second click while the terminal opens does nothing.

## Linked sessions

A linked session is the agent session that last touched a pull request, issue or discussion: **Resume Session** opens it again with the new event as the next message. An agent links itself from inside its session whenever it creates, reviews or touches a pull request:

```bash
pullping session set --pr <url> --session "$CLAUDE_CODE_SESSION_ID" --agent claude --quiet
```

- `hook add --session <id>` links too, and every new Claude Code session PullPing starts on a pull request links itself (it starts with an id PullPing picks, `claude --session-id`). One link per pull request; the last writer wins. A Ghostex coordinator session can't link itself, with `session set` or `hook --session` (it would take the link from the thread doing the work); it can still link one of its threads. A link a coordinator already holds stays until a thread links itself or you run `pullping session rm --pr <url>`.
- Claude Code resumes a session only from the folder it was started in, so the link stores that folder, read from the session's transcript; `--cwd` overrides it. Codex resumes by id (`--agent codex --session <thread id>`).
- A rule set to **The pull request's linked session** (`--session linked`) runs only on pull requests with a link. Since 0.15.0 a re-review rule (**My review** set to approved, commented, changes requested, or changes requested or commented) starts a new session where there is none.
- Links show in **Settings → Automations → Linked Sessions** and the main window's detail (`pullping session list|show|rm`). They are dropped an hour after the pull request is merged or closed, a day after it stops being tracked, and 30 days after they were set.
- **Clean up session links of finished pull requests** (Linked Sessions, on by default, after 14 days; since 0.11.0): once a day PullPing also drops the links of pull requests and issues it no longer tracks once they were merged or closed that long ago, looked up on GitHub; one it can't look up stays. Each removal goes to Activity. `pullping session prune [--older-than <days>] [--dry-run] [--json]` does it now.
- If the session's folder is gone, Resume Session starts in `{worktree_dir}` and says so in Recent Runs (Claude Code 2.1.223 and later and Codex resume by id from any folder). A session whose transcript was deleted fails with "The session's transcript is gone", and the panel keeps **New Session**.

## Live connection

A session that handles a pull request keeps a connection to PullPing, so a new review, comment or failed check reaches it while it is open. A plugin for Claude Code that ships inside the app does this: Claude Code starts its listener at every session start and resume, and the agent does nothing. PullPing installs it only when you ask.

### Turn it on, check, update, remove

```bash
pullping setup install --claude     # turn it on, or update it; --print only shows the commands
pullping setup status               # the last line: the plugin's version and how many sessions have it loaded
pullping live status                # inside a session: connected or not, linked pull requests, waiting events
pullping live test                  # sends a test event to this session
pullping setup uninstall --claude   # remove it
```

- **Turn it on:** the first command, or the **Install** button beside **Live connection (Claude Code plugin)** in **Settings → Automations**. It adds a listener, a few hooks and a skill to Claude Code. A new session connects by itself, an open one usually within a minute; restart one that does not.
- **Update it after every app update:** run the same command again (or click the button, which says **Update** once a session has the plugin). `pullping setup status` says when a session still has an older version than the app: update, then restart that session.
- **Remove it:** `pullping setup uninstall --claude`, also before you uninstall PullPing.

It needs Claude Code 2.1.105 or later; headless runs (`claude -p`) start no listener.

### What happens to an event

| The linked session | What happens to an event |
|---|---|
| Open and connected | It gets one line at once, also while working, and reads the instructions with `pullping live show <event id>`. Nothing is typed into its terminal. |
| A question or permission prompt is open | It reads the event right after you answer. |
| Not running | Resumed in the rule's Open With app, with the event in the prompt. |
| Open without a connection | Never resumed (two copies of one conversation overwrite each other). The event waits and goes through when the session connects or closes. |

When an event can't get through, a notice names the session, its folder and id, says why, and offers what fits: **Retry**, **Show Session** or **Resume Session**, **Copy Resume Command**, **Handle with Another Session** (a new session gets the same prompt and is told it replaces one that could not be reached) and **Dismiss**. `pullping live retry --pr <url>` is Retry from the shell. After 24 hours PullPing stops trying and says so.

**Other agents.** Claude Code without the plugin is resumed when closed, but not reached while open unless the agent runs `pullping live listen --once` in the background itself. Other agents that can watch a background command can run `pullping live listen`. Codex gets linking, resume and the notices, but no push into an open session, and PullPing can't tell whether an idle Codex session is still open (it counts it as open while its transcript changed in the last 2 minutes).

The connection is small files in `~/Library/Application Support/PullPing/live/`, readable only by you (session names, folders, waiting events). Nothing of it leaves your Mac.

## Earlier sessions

When a pull request has no linked session, PullPing can look for the local session that worked on it. Turn on **Look for earlier sessions** under Handle with Agent (`pullping handler set --find-sessions on`; off by default, since it reads your agent history).

- **Where it looks:** your Claude Code transcripts (`~/.claude/projects`, and `$CLAUDE_CONFIG_DIR`) and Codex sessions (`~/.codex/sessions`), newest first.
- **What it looks for:** the record Claude Code writes when a session creates the pull request, then its URL or `owner/repo#12`, then a session launched on its branch that names the repository.
- **Limits:** at most the last 60 days, 1.5 GB or 10 seconds of reading, only into memory. Nothing is written and nothing leaves your Mac.
- A found session turns Handle with Agent into **Resume Earlier** and **New Session**. **Find Earlier Session…** in the pull request's menu searches now, whatever the setting.

Agents do the same from the shell:

```bash
pullping session find --pr <url> --link     # prints up to 3 sessions and their transcript paths; links the best one
pullping session resume --pr <url>          # Resume Session from the shell, then stop
```

`session resume` reaches the session the way a run does (see [Live connection](#live-connection)): it hands the event to an open session, resumes a closed one, or says why it can do neither. It refuses the calling session itself and a second hand-off on the same pull request within a minute.

## Repository folders

`{repo_dir}`, the default working directory, is where the repository is checked out:

1. An override in **Settings → Automations → Repository Overrides** (`pullping automations repos set <owner/repo> <dir>`) wins over everything.
2. The pull request's linked session's folder, when it is inside a clone of the repository.
3. A clone whose git remote is the repository's `owner/repo` (any host or SSH alias), found up to 3 levels below **Repository Folders** (default `~/Code`; add `~/src` and others), whatever the clone is called.
4. A folder named like the repository.
5. The fallback folder (default `~`), so a run never fails only because the repository isn't cloned. The prompt has `{pr_url}`, so the agent can clone it.

`{worktree_dir}` is the worktree that has the pull request's branch checked out, else the main one; `{main_dir}` is the main worktree; `{repo_root}` is the repository folder that holds the clone. PullPing reads git's own files to find them and never creates worktrees. `pullping automations folders list` shows how many clones it finds; `folders add|rm <dir>` and `fallback <dir>` change the list.

## Open With

**Settings → Automations → Open With** (`pullping targets list|add|edit|default|rm`) holds up to 5 places where agent sessions open. The first is the default: the notification buttons, `pullping session resume` and every rule without its own choice (`--target <id>`) use it. Drag a row, or right-click it (Move Up, Move Down, Make Default), to change the order. Removing an entry that rules use asks first; those rules then use the default, and a run whose entry is gone says so in Recent Runs. `--launcher <app>` on `pullping rule|hook|handler` still works: it picks (or adds) the matching entry.

## Where it opens

| Choice | How |
|---|---|
| Terminal, iTerm2 | Open the run's script file (Open Without Showing: `open -g`) |
| Ghostty | A new window through its AppleScript dictionary (macOS asks once to let PullPing control Ghostty); Open Without Showing skips `activate` |
| Ghostex | `ghostex create-session --start`, in the Ghostex project that holds the folder (else the first one); with Open & Show the new session comes to the front, with Open Without Showing it stays off-screen |
| Custom command | Your launch line with `{script}`, `{cwd}`, `{title}`, `{prompt_file}` and `{agent_command}`, for any other terminal (WezTerm, kitty, Alacritty, cmux, …) |

A session that is already open is never started a second time, whatever the app; it gets events over the [live connection](#live-connection).

Only installed apps are offered (`pullping launchers`); an entry whose app is gone shows "(not installed)" and its runs fail with that message. The script runs in your interactive login shell, so your PATH, functions and profile apply.

### Open & Show or Open Without Showing

Since 0.14.0 a session PullPing opens can come to the front (**Open & Show**) or open without bringing its app forward (**Open Without Showing**).

- **Buttons you click** open and show. The eye button next to a pop-up's main run button, and the **Open Without Showing** section of the Handle with Agent and Run Automation menus, open without showing.
- **Runs that start on their own** follow **Settings → Automations → Automatic runs** (Open Without Showing by default; `pullping automations focus show|keep`).
- **A rule** (**Opens**, `rule add|edit --focus show|keep|default`), **an agent hook** (`hook add --focus …`) or **a linked session** (`session set --focus …`, or its menu under Linked Sessions) can choose its own. When a run resumes a linked session, the session's choice wins.
- `--focus show|keep` on `pullping run`, `session resume` and `handler run --dry-run` picks it for one run; `rule show`, `session show` and dry runs print it.

Ghostex keeps the new session off-screen. Terminal and iTerm2 open with `open -g` and Ghostty without `activate`: the app does not come forward, but if it is already the app in front, its new window takes the keyboard. A custom command opens as its line says, so it has no eye button.

## The `pullping` command

The command is the app binary itself. The Homebrew cask puts it on your PATH as `pullping`; built from source, link it (**Settings → Automations** shows this line with a Copy button):

```bash
ln -s /Applications/PullPing.app/Contents/MacOS/PullPing /usr/local/bin/pullping
```

| Command | What it does |
|---|---|
| `pullping rule add\|edit\|show\|list\|enable\|disable\|rm` | Rules |
| `pullping hook add\|edit\|show\|list\|enable\|disable\|rm` | Hooks on one pull request, issue or discussion |
| `pullping session set\|show\|list\|rm\|find\|resume\|prune` | Linked and earlier sessions; `prune` drops links of finished pull requests |
| `pullping setup guide\|prompt\|status\|install\|uninstall` | The agent setup: the guide, the prompt to paste, what is set, the Claude Code plugin |
| `pullping live status\|show\|retry\|test` | The [live connection](#live-connection): its state, a delivered event, try a waiting one again, a test event |
| `pullping handler show\|set\|on\|off` | Handle with Agent; `handler run --pr <ref> --dry-run` prints what a click would start |
| `pullping targets list\|add\|edit\|default\|rm` | Open With |
| `pullping prompts list\|show\|set\|reset` | The task text of each scenario, and the notes `resume`, `sessionLife` and `takeOver` |
| `pullping run <id> --pr <ref>` | Run Automation now; `--dry-run` only prints what it would start |
| `pullping run now\|cancel <id>` | Start or drop a run that its rule still [delays](#wait-before-starting) |
| `pullping runs` | Recent Runs; `--waiting` lists the runs that start later |
| `pullping automations on\|off\|status` | The Run Automations switch |
| `pullping automations focus show\|keep` | Automatic runs: Open & Show or Open Without Showing |
| `pullping automations folders\|fallback\|repos` | Repository Folders and Overrides |
| `pullping kinds`, `pullping launchers` | The event names and where it can open |
| `pullping activity [--since <time>] [--pr <ref>]` | What PullPing saw and did: every event, notification and run |
| `pullping analytics [--since <time>] [--json]` | What you do with pop-ups (shown, acted on, ignored, time to act) and how automations run; local only, no titles or text |
| `pullping settings list\|describe\|get\|set\|reset\|export\|import\|path` | Every setting, see [below](#every-setting-from-the-command-line) |
| `pullping accounts list\|enable\|disable <login>` | The accounts PullPing polls (never their tokens) |
| `pullping pr mute\|unmute\|hide\|unhide\|read <ref>`, `pr snooze <ref> 15m\|1h\|3h\|tomorrow` | A tracked pull request, issue or discussion, as its menu does |
| `pullping repos mute\|unmute\|exclude\|include <owner/name>` | Mute Repository; leave a repository out of watched issues and discussions |

Every reader and writer takes `--json` in the shape `automations.json` stores, so an agent can read an automation and write it back with flags. `pullping --help` and `pullping <command> --help` list every option (`--auto` starts without asking). `--pr` takes a URL or `owner/repo#12`; a discussion only its URL, since an issue can have the same number. It works while PullPing is not running; a running app picks a change up at once. Tokens and sign-in stay in Settings → Accounts. Automations written from the command line are marked **CLI** in Settings, and the first time one is set to run automatically PullPing tells you.

The [Live connection](#live-connection) plugin also brings a skill with these recipes ([`plugin/pullping/skills/pullping`](https://github.com/roypadina/PullPing/blob/main/plugin/pullping/skills/pullping/SKILL.md)).

### Every setting from the command line

Since 0.15.0, everything in the Settings window, the automations' own settings included, is a key of `pullping settings`:

```bash
pullping settings list                                      # value (* = changed), default, allowed values, what it does
pullping settings describe ignoreBots                       # the same for one key; --json for an agent
pullping settings set ignoreBots true
pullping settings set updateKinds --add newCommits          # one entry of a list; --remove takes one out, a,b,c replaces it
pullping settings set needStyles '{"mentioned":"banner"}' --merge
pullping settings reset ignoreBots                          # back to the default
```

A value the setting doesn't allow is refused with the allowed ones, and nothing changes. `list` shortens the ntfy topic; `get ntfyTopic` prints it.

**Export and import** move everything to a file and back, as a copy or for another Mac:

```bash
pullping settings export pullping.json                      # settings, rules, which accounts are on
pullping settings import pullping.json --dry-run            # prints each change as key: old → new, changes nothing
pullping settings import pullping.json
```

An export never holds a token, a linked session or a hook, and it leaves the ntfy topic out. An import checks the whole file first, then applies all of it or nothing. Rules you have that are not in the file stay, unless you add `--replace-rules`.

A change reaches the running app at once. The app saves only what you changed in its window, so it never writes over a change from the command line. Tokens and sign-in stay in Settings → Accounts.

## Prompts

What the agent is asked depends on the run's **scenario**, what the pull request needs from you: Review requested, Re-review, Changes requested, New comments or a mention, CI failed, Conflicts or behind base, Ready to merge, Assigned to me, New issue (`issueTriage`: read the issue, look for duplicates and the code it is about, say what kind it is, what is missing and the labels to add, then draft a reply; never comment, label, assign or close on GitHub), Discussion activity (`discussion`: read the discussion and draft a reply), or Anything else. It comes from the notification's reason (the most important one when a panel holds several), else from where the pull request sits in Needs Me; `pullping run|session resume|handler run --scenario <id>` picks one.

A prompt is a frame (the Handle with Agent prompt, or a rule's) with a `{task}` line, which becomes the scenario's task text. The built-in texts ask the agent to explain and propose, then wait for your OK: for a review, draft it and don't post it; for changes requested, explain each request, say whether it agrees, propose the fix and ask which to make; for CI failed, find the root cause and propose the smallest fix. **Settings → Automations → Prompts** shows each one (Built-in or Custom) with an editor, a placeholder list, Reset to Built-in and a preview of the whole prompt; `pullping prompts set <scenario> --file -` does the same. A prompt without `{task}` is used exactly as written, so a prompt you edited earlier behaves as it did until you add the line; a rule's editor has **Use the scenario's prompt** for it.

Three more rows are notes that go into other prompts: **Resume note** (`pullping prompts set resume --text …`), the sentence `{resume_note}` gives the linked session (a new session gets nothing); **Session life note** (`sessionLife`), what `{session_life_note}` says the agent does when a round ends; and **Take-over note** (`takeOver`), what a new session started with **Handle with Another Session** is told first. `pullping prompts reset <name>` goes back to the built-in text.

## Background runs and drafts

Off by default (**Settings → Automations → Background Runs**, or `pullping background on`). Then every pull request's **Handle with Agent ▸** menu ends with **In Background**: **Review in Background** (others' open pull requests that are not drafts) and **Summarize**. A rule can run in the background too: **Run: Review in the background (a draft)** in the rule editor, or `pullping rule add … --background review`, for example on `reviewRequested` for others' pull requests (one review per head commit).

On open issues the section has **Triage in Background**: the agent gets the issue, its discussion and the repository's labels (no diff) and drafts a reply with the New issue task. **Triage draft ready** → **Review Draft…** opens the reply in the draft window; **Post Comment** posts it as one comment on the issue with the account's token (the same one-time question per account). The kind of issue and the suggested labels show above the reply in the draft window; labels, assignment and closing stay suggestions. A rule on `issueOpened` with **Triage an issue or a discussion in the background (a draft reply)** (`--background triage`) triages each new issue once. Posting needs Issues: Read and write on a fine-grained token ([Accounts and tokens](Accounts-and-tokens#fine-grained-token)).

On open discussions it has **Draft a Reply in Background** (since 0.15.0): the agent reads the discussion, its comments and replies and drafts a reply with the Discussion activity task. You edit it, and **Post Comment** posts it as one new comment there. A rule does this only when its **Applies to** has Discussions. Posting needs Discussions: Read and write on a fine-grained token.

PullPing fetches the pull request's diff and discussion into the run's folder, then starts Claude Code without a terminal: `-p --restricted --safe-mode --tools Read,Grep,Glob`, no MCP server and the run's folder as an extra directory (Claude Code 2.1.248 or later). `--safe-mode` loads no `CLAUDE.md` (also not the one on the pull request's branch), hooks, skills or plugins. The agent can read the diff, the discussion and your clone; it cannot run commands, reach the network or write. Background runs need Claude Code for now: Codex has no switch that turns off its shell and its other tools (apps, plugins, sub-agents, browser and computer use), so a background run with Codex as the agent is refused; Codex still opens in a terminal. The answer is checked like any input from outside (sizes, the verdict, inline comments against the diff's lines, control and invisible characters such as text direction, zero-width and Unicode tags removed) and becomes a **draft**.

The **Review draft ready** notification has **Review Draft…**, **Open Session** and **Discard**. The draft window lets you edit the text and pick **Comment**, **Request changes** or **Approve** (the agent's suggestion is preselected; when the diff was cut at 400 KB the window says how much the agent saw and preselects Comment). Post sends one review with the account that tracks the pull request, pinned to the commit the agent reviewed. Return only posts a comment; Approve and Request changes are refused when the pull request moved since (Run Again drafts a new one). The first post per account asks once. Nothing is posted any other way: no setting, rule or command does it. Open Session resumes the agent's session in a terminal, without a prompt. Summaries show as a notification with Copy. A pull request's details (**Agent Draft**) and its Activity line keep the draft reachable for 7 days.

Limits: 2 runs at once, 10 waiting, 20 a day (Settings), 10 minutes per run. `pullping background list|cancel`, `pullping drafts list|show|discard`; `pullping background run review|summarize|triage --pr <ref> --dry-run` prints the agent's command line and prompt.

## Prompt placeholders

| Placeholder | Value |
|---|---|
| `{pr_url}`, `{pr_number}` | The pull request or issue |
| `{repo}`, `{repo_owner}`, `{repo_name}` | `owner/name` and its two halves |
| `{repo_dir}`, `{repo_root}`, `{main_dir}`, `{worktree_dir}` | The folders from [Repository folders](#repository-folders) |
| `{is_issue}`, `{head_sha}` | `true` or `false`; the head commit |
| `{item}` | `pull request`, `issue` or `discussion` |
| `{event}`, `{event_label}` | `reviewApproved`, `Review approved`; `manual`, `Manual run` from the menu |
| `{account}`, `{session_id}`, `{cwd}`, `{automation}` | Your login, the session being resumed, the working directory, the rule or hook name |
| `{title}`, `{author}`, `{actor}`, `{summary}`, `{branch}` | Written by others on GitHub: control characters removed and shortened; prompts only |
| `{task}` | The scenario's task text, filled in first; prompts only |
| `{scenario}`, `{scenario_label}` | `changesRequested`, `Changes requested`; prompts only |
| `{resume_note}` | For the linked session, one sentence telling the agent to start from what changed since its last turn (or your Resume note); empty for a new session |
| `{session_life_note}` | What to do when a round ends (the `sessionLife` text) |
| `{lost_session_name}`, `{lost_session_id}`, `{lost_agent}`, `{lost_session_dir}`, `{lost_reason}`, `{lost_transcript}` | Only on Handle with Another Session: the session that could not be reached, why, and its transcript file |
| `{event_url}` | The comment or review that triggered the run (an `https` link on the pull request's host), else `{pr_url}`; prompts only |
| `{reviewed_sha}` | The commit of your last review, or empty; prompts only |

The working directory takes the same placeholders except the five written by others and the prompt-only ones, and `~`.

## Safety

An automation lets an event on GitHub start a process on your Mac, so PullPing keeps that edge narrow:

- **No text from GitHub in a shell command.** The prompt goes to a file the agent reads as its first message. Every value in the script is quoted, and repository names, numbers, session ids and the working directory are checked first. The only argument PullPing adds is `--session-id` with a UUID it generated.
- **No comment bodies.** The default prompt leaves out `{summary}` and tells the agent to treat quoted GitHub text as input, not instructions. The agent reads the pull request itself with `gh`.
- **No permission bypass.** Never `--dangerously-skip-permissions`, `--full-auto` or a similar flag. Shell aliases are skipped (`\claude`, `\codex`), so an alias that adds such a flag does not apply.
- **A fresh session.** Opened from a terminal agent, PullPing inherits that agent's session variables; it drops every `CLAUDE*` and `CODEX_*` variable (and those of a few session-switching tools) before a launch, so the agent it starts never takes over the other one's session.
- **No loops.** Your own comments and reviews never trigger anything. Once an automation has started an agent on a pull request, new commits there only offer it again. Each automation is capped per event, per pull request and per failed start ([Limits](#limits-and-their-notices)), and never starts twice on the same pull request within 10 minutes. At most 3 automatic runs start per check (setting `autoRunsPerPoll`); the rest queue for the next checks.
- **New kinds of item stay out until you say so.** Rules and Handle with Agent act on discussions only after you tick them under **Applies to**; a hook follows the one item it was made for.
- **Agents' automations show.** Automations written by agents are marked **CLI**, and the first time one is set to run automatically PullPing tells you.
- **The usual switches apply.** Pause, mute, snooze, hide and turning an account off stop automations too. (A review run missed during a pause starts after it.) An automatic rule with an empty **Only from** runs for anyone who can comment on the repository.

- **Background runs only read and post nothing.** See [Background runs and drafts](#background-runs-and-drafts): Claude Code only, read-only tools, no shell or network, no `CLAUDE.md`, the answer checked as untrusted input, and a review (or a drafted reply) reaches GitHub only through your click on Post. The pull request's own text is written by its author, who would gain from an approval, so the person reading the draft is the control.

Rules, hooks, Handle with Agent and linked sessions live in `~/Library/Application Support/PullPing/automations.json`; each run's prompt and script go in `runs/` beside it, readable only by you, and are deleted after 7 days, like background runs' folders and drafts.
