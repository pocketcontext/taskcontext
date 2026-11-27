# Workflows

Sign in with `taskcontext login --url https://tasks.pocketcontext.com --email you@pocketcontext.com`. For password authentication use `login --password` with `TASKCONTEXT_USER_PASSWORD` supplied privately in the environment. URL and email options may appear before or after the command. Resolution is CLI options, then `TASKCONTEXT_URL` / `TASKCONTEXT_USER_EMAIL`, then saved defaults. Successful explicit login saves the URL and email in `default.json` beside the private per-account token file; ordinary commands and refreshes do not change the default. The directory is `TASKCONTEXT_SESSION_DIR`, otherwise `$XDG_STATE_HOME/taskcontext/` (default `~/.local/state/taskcontext/`). Files use mode 0600 and the directory 0700. `logout` removes the selected token and retains settings; `logout --forget` also removes matching defaults. Legacy cache sessions are not imported; sign in again. Passwords are never saved.


## Authentication

Use bare `taskcontext login --url https://tasks.pocketcontext.com --email you@pocketcontext.com`
for shared hosted identity. A valid session is reused; otherwise open the hosted
URL and enter its single-use code in the initiating terminal. This works over SSH
without forwarding. Commands reuse the saved app token until two minutes before
its expiry, then renew without browser prompts and never
automatically fall back. See [hosted identity login](../SKILL.md#hosted-identity-login)
for expiry, logout and offboarding.

### Explicit direct Google fallback

Use login options `--url URL --email EMAIL` on first sign-in. For Google OAuth, run `taskcontext login --google`. Let the user complete any account selection, authentication, or consent. Process one application at a time and verify completion with `taskcontext whoami` before starting another application's login. The operator must configure Google's Internal audience, register `http://127.0.0.1:8765/callback`, enable the provider, and enable JIT for the Workspace domain or provision the matching user email. With JIT, the first valid Google login creates the account; a disabled account cannot sign in or be recreated. The Google client secret stays on the TaskContext server.

`login --google` prints a private sign-in URL, opens it in the default browser and waits up to `--timeout` seconds (default 180) for the callback on `127.0.0.1:--port` (default 8765). Start it in the background, or with a tool timeout longer than the CLI timeout. If the output says `Browser not opened`, open the printed URL in the user's default browser with the OS opener (`open` on macOS, `xdg-open` on Linux), passing it as one quoted argument; never drive or automate the browser. The user completes account selection and consent. Wait for the command to finish, then run `whoami`. Over SSH, forward the printed port from the browser computer (`ssh -L 8765:127.0.0.1:8765 user@ssh-host`), run `taskcontext login --google --no-browser` and open the URL on that computer.

For a remote SSH client, establish `ssh -L 8765:127.0.0.1:8765 user@ssh-host` from the laptop first. Run the login command on the remote host and open the URL in the laptop browser. The callback reaches the remote loopback listener through the tunnel. Local client use needs no tunnel. Login waits 180 seconds by default (`--timeout` accepts 1–600 seconds). A different `--port` requires a matching registered Google redirect URI and SSH forwarding port. Login validates state, uses PKCE, and verifies the returned email; a different account must not replace the configured identity.

For Google sessions, authenticated commands refresh a still-valid saved PocketBase token after five minutes or when it is within 60 seconds of expiry, then save the replacement. `whoami` always refreshes. The default lifetime is seven days, with no background refresh. An expired or rejected OAuth session requires another interactive login. Do not repeatedly retry business writes to repair authentication. Password login remains available with `TASKCONTEXT_USER_PASSWORD`; do not search for it if absent. `logout` removes the local session file, not other copies of the session. Google consent revocation or account suspension does not automatically revoke an existing PocketBase token; contact the operator to disable the TaskContext account too. A disabled-account error requires operator review; do not try to bypass it by changing identity or login method.

## Triage and assignment

Resolve the project by key, and search for existing issues before recording a new report. Read matching issues and ask for clarification only when ambiguity affects the requested change. Resolve assignee IDs through `user_directory`; a name is not necessarily unique. Put supplied facts in the description, distinguish unknowns, and avoid inventing acceptance criteria. Create an issue with its project and title; set type, priority, assignee, and `due_date` (`YYYY-MM-DD`) when the request establishes them. Clear a due date with `""`. TaskContext sends no reminders; report overdue or upcoming issues by querying them.

## Payment reminders

One convention for bills to pay: a dedicated project (for example key `PAY`), one task per invoice, assignee = the person who pays, `due_date` = the payment due date. Put amount, currency, supplier and invoice number in the description. Never record bank details, card numbers or credentials: every user can read every record. Agents never make payments. Set `status=done` with resolution `completed` only after a human confirms payment, and add a comment recording the payment reference.

## Start, review, complete, reopen

Read the issue including revision and dependencies. Move work through `backlog`, `ready`, `in_progress`, `review`, `done` as supported by current server rules. Use the user's meaning of completion. A merged PR alone does not prove acceptance or deployment. Record evidence in `references`, and set `status=done` with the appropriate resolution only when requested or established by the task. Reopening clears resolution and sets an active status. Include `expected_revision` in every update.

## Related records and dependencies

Use a single batch for an issue plus its initial comment or references when they must succeed together. Generate a client ID before composing a batch, use it in the issue create, and refer to it in subsequent requests. A batch contains at most 20 POST/PATCH requests. For dependencies, `source` is the blocker and `target` is the blocked issue. A link does not authorize updating either issue. Retire an obsolete link with `active=false` and its expected revision; filter current dependencies by `active=1`. Query blockers explicitly before reporting an issue as ready; stored relationships are evidence, not a promise of automatic scheduling.

## Conflicts and uncertain outcomes

Exit 4 means a revision changed. Re-read the record and compare the relevant fields with the earlier state. Reapply only the still-valid requested change using that new revision. Do not silently overwrite another user's decision. A batch conflict rolls back the entire batch; inspect each record before retrying.

After a timeout or disconnection during a write, the result is uncertain. Look up the preselected ID, issue key, or exact distinguishing fields before repeating it. Never repeat a whole successful batch to repair a later unrelated failure. HTTP 400 describes invalid data, 403/404 may indicate inaccessible records; fix the request or explain the limitation instead of seeking elevated credentials.

## Corrections and history

Correct the requested fields with a revision-checked update. For a withdrawn comment, preserve its issue and replace the body with a clear retraction when authorized. Cancel a mistaken issue with resolution `cancelled`; archive a project when requested. Do not attempt deletion. Query `audit_log` for actor, time, and changes when explaining record history.

## Linking records for humans

Use the configured application origin followed by `/#/<collection>/<record-id>` when referencing a record in wiki content. The reader requires the recipient’s own authorized account. Links show the current record, not an immutable historical snapshot; retain cited evidence in WikiContext when a fixed historical claim is needed. Do not include tokens, protected download URLs, or private record text in link labels intended for a broader audience.
