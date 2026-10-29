# Accounts and tokens

PullPing talks to GitHub with a personal access token, one per account. Add as many accounts as you like: personal and work, for example, each with its own label.

![Settings: Accounts](https://raw.githubusercontent.com/roypadina/PullPing/main/docs/screenshots/settings-accounts.png)

## Add an account

1. **Settings → Accounts → Add Account…** (the Welcome window has the same button).
2. Paste a token and click **Verify**. PullPing checks it and shows who it belongs to before you add it.
3. Click **Add**. You can give the account a label (for example "Work") in the list. Pull requests show the account's `@login`, so you can always tell them apart.

Each account has an **Enabled** switch to stop checking it without removing it, and a **Remove…** button that deletes its token from your login keychain.

## Classic token (recommended)

Create it at GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic), with these scopes:

- `repo`: private repositories. Public repositories only: `public_repo` is enough.
- `read:org`: team review requests, so a request sent to your team shows up.

Organizations with SAML single sign-on: open the token in GitHub and click **Configure SSO**, then authorize each organization. Until you do, the account shows "Needs SSO".

If a classic token lacks both `repo` and `public_repo`, PullPing still adds the account and shows "Missing repo scope" next to it.

## Fine-grained token

- **Resource owner:** your user, or the organization (one token per organization).
- **Repository access:** All repositories, or select the ones you want.
- **Permissions:** Pull requests: Read, Issues: Read, Commit statuses: Read, Checks: Read. Metadata: Read is implied.

Organizations may require an admin to approve fine-grained tokens; until approved, the token sees only public data. CI status may be incomplete with fine-grained tokens (GitHub lists the Checks API as a gap), so use a classic token when CI matters.

## Sign in with GitHub

A **Sign in with GitHub** option (OAuth device flow) appears next to the token option once an OAuth client id is configured in the source (`GitHubOAuth.clientID`). It is empty in the public repository, so the option is hidden in the release build. With it you copy a short code, approve it on github.com, and PullPing gets a token without you creating one. Organizations that restrict OAuth apps block this token until an owner approves PullPing. Use a personal access token if a repository stays invisible.

## Account status

| Status | Meaning |
|---|---|
| Connected | Working |
| Token rejected | GitHub says the token is invalid, expired or revoked. Remove the account and add a new token. |
| Missing repo scope | Classic token without `repo` or `public_repo`. Edit the token's scopes on GitHub. |
| Needs SSO | Authorize the token for the organization on GitHub (Configure SSO). |
| Rate limited until … | The token used its hourly budget; PullPing waits until the limit resets. |
| Offline | No network or GitHub unreachable; the last known data stays visible. |

GitHub gives each token a budget of 5,000 API points per hour. PullPing uses a small fraction of it.

## Where tokens are stored

In your login keychain, one item per account (`com.padina.pullping.token.<id>`). They are sent only to GitHub and never written to a file or a log. See [Permissions](Permissions).
