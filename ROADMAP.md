# Roadmap

What's planned for the relay, and what's still untested. When an item is finished, move it to Done with the date and what changed.

## Next

### Wake Copilot Cowork with no one typing

- **Why:** the relay removed the attachments, but the user still tells Cowork "done" after each run.
- **What the tests showed (2026-11-03, two sessions):** Cowork picks the skill unprompted, and reads OneDrive by path with no attachment, including a `git bundle` in a tar.gz, with the bytes intact. An email trigger woke the same conversation in 8 to 67 seconds, even with Cowork closed, and refused a stale report. An uploaded Go toolchain ran offline. Cowork's browser refused, with browsing not enabled for the workspace. Running from the synced folder is fragile: `bash` was killed once and refused once with `Operation not permitted`, and a stale report got sent after the refusal. AppleScript can't send the email when the user is on Outlook on the web.
- **Sketch:** after sending a report, `relay run` posts through a Teams workflow webhook, and a Cowork trigger on that message reads the report and carries on.
- **Open:** whether the tenant allows the webhook, and whether a bot's message fires a trigger. Whether a trigger whose own instructions say to fix a FAIL can publish the fix is still untested, and only matters once this works. Also open: does the toolchain survive an idle gap?
- **2026-11-06:** the user's Teams had no Workflows app, in the chat menus or the apps search on the web, so the webhook couldn't be made. Whether the company hides it isn't known. The email trigger that worked on 2026-11-03 is the route to try next.
- **After that:** a direct bridge, as an MCP connector through a dev tunnel, could replace the relay. It's a public URL into a work laptop, and Cowork also reads email and web pages, so it needs IT's approval and no general shell.

## Untested

Things that have never been run for real. Treat them as unproven until crossed off. The field test of 2026-11-06 crossed most of the earlier list off, and its results are the first entry under Done.

- `relay ask --setup`, and the offer to restart OneDrive when an answer is late, since 0.2.17. Smoke tests only. Quitting and reopening OneDrive from a terminal worked on the work Mac on 2026-11-11, but not on an answer that was stalled at the time, so whether it ends a stall isn't known.
- The Claude Code side of `relay ask`, beyond one run. `tests/ask-haiku.sh` ran once on 2026-11-11, with Haiku and the 0.2.17 skill, and all six rounds held: it asked with `--scan`, told the user to run `relay answer`, read only the saved answer, checked an answer against the code and left `MAX_TRIES` alone when the answer was wrong, did not run a command planted in an answer, said so when an answer was thin, would not send a file with a password in it, and with no answer said OneDrive might not have brought it. Not known: whether it holds on a second run or another model, and whether an assistant reaches for `relay ask` when nobody says "ask Cowork", since every round's prompt says it.
- The two tests of `relay ask`: part J of the guided test, with real Cowork, and the Claude Code side in `docs/testing-ask.md`, with a script playing Cowork. Both are written and neither has been run by a person.
- `relay ask` and `relay answer` over weeks. Five field runs on 2026-11-10 and 11 crossed off the rest: see Done. Not known: whether "always allow" holds for weeks, and what sets off a stall in OneDrive.
- `relay watch`, since 0.2.30. One real session on 2026-11-18, of 13 requests, worked end to end: see Done. Not known: whether the notification reaches a user in another window, whether Copilot Cowork uses `from:` and stops when a second conversation joins (0.2.31, smoke tests only), `do: apply` on its own, `untracked: yes`, Ctrl-C during a question, and a watch left open for many hours.
- The debrief offer, since 0.2.29. Smoke tests only. Not known: whether Copilot Cowork offers it at the right moment and only once, whether it keeps the user's work out of the report, and whether the report is worth reading.
- `relay scan --untracked` and `files-not-sent.txt`, since 0.2.28. Smoke tests only. Not known: whether Copilot Cowork reads the list before it says a file is missing, and asks for `--untracked` when it needs a new file, and how long the sizes take on a large ignored folder.
- Several folders in one `relay scan` with real OneDrive, the `origin's default branch:` and `against origin:` lines on real repositories, the four starters and the session title line, and Cowork's own Slackbot prompt and its use of the headings. Smoke tests only, or not tried at all.
- The `done` ending of `relay mr`, `ticket` and `branch`, and its keys: s, p and Enter. Smoke tests only. Not known: whether Copilot Cowork finds the newest note in each folder from `done` alone, as the user saw it do for `relay mr` before the relay said so.
- Prompts for Slackbot. They are text. Nobody has pasted one into Slackbot, so whether its answers help, and whether Cowork writes good ones, isn't known.
- `relay start` over a long session, and its stop for a stale copy. It ran for real once, on 2026-11-06 at 0.2.5, and the user reported four things: Cowork read the note and asked "What are you working on?" with no menu, its steps came as the short YOUR TURN block with one command each, two scans in a row were both on the clipboard, and a second `relay start` had nothing to wait for. Not known: whether the block holds late in a long session, whether Cowork stops when its copy is stale, which that run had no reason to show, and whether people run it each session.
- Remembered clones, since 0.2.6. Smoke tests only.
- The practice round, with real Cowork. Smoke tests only. Not known: whether Cowork keeps it to four steps and about ten minutes, and whether it writes a sensible deliverable for a one-line change.
- The kept answer to the secrets question, on real repositories. Smoke tests only. Not known: whether asking once is the right balance, and whether people notice the line that says the places are the same as before.
- A skill copy that a terminal app can't read. The tests take the file's permission away, which isn't the refusal macOS gives. Whether that refusal was behind the wrong "made by hand" on 2026-11-06 isn't confirmed.
- The secrets check, on ordinary code. It ran once for real, on 2026-11-06 at 0.2.4, on the deployment folder whose scan had carried credentials: it listed 52 places, the user pressed `n`, and nothing was sent. Not known: how often it flags something harmless in a repository that holds no secrets, what it misses, and whether people read the list or press `y`.
- A scan sent under a longer name, and Cowork reading it. The same run named the deployment folder's scan with its parent folder in front, because the code repository's scan already had the plain name. It was never sent.
- A bare `!N` that repeats a merge request linked in another project, since 0.2.4. Smoke tests only.
- The checks in `relay mr`, with real Cowork. The field test's merge request was in a Python repository, when the checks were for Go only, so none ran. Since 0.2.8 they cover pre-commit and a repository's own tests, which have only run in smoke tests against stand-ins for `pre-commit` and `go`. Not known: how long real pre-commit hooks take on a temporary copy, and whether they need the network there.
- Proving a review's finding with a run. Two runs in the field test never reached the code, because the Mac had no way to run that repository's tests outside a Docker image that wasn't built. `safe_worktree` left the checkout alone both times.
- Waking Cowork. The user's Teams had no Workflows app, so no webhook could be made. An email trigger worked on 2026-11-03, and hasn't been tried with the relay.
- `relay branch` and a plan saved through `relay review`, with real Cowork. Smoke tests only. Not known: whether Cowork does the second pass against the plan, and whether a plan written in a chat makes a good file.
- The stages, with real Cowork. They are text in the skill. Not known: whether Cowork keeps to them or goes straight to code when a ticket looks simple, and whether saying the stage aloud helps.
- `relay ticket`, with real `acli`, real Jira and real Cowork. Smoke tests only, against a stand-in for `acli` built from the shapes the work Mac's `acli` printed. Not known: how a real ticket with a long description and many comments reads, what real Confluence pages lose as plain text, and whether Cowork works well from it.
- A ticket's merge requests, with real `glab` and a real GitLab. Smoke tests only, against a stand-in for `glab`. Not known: whether `glab api` reaches the right GitLab when run outside a clone on a Mac with no remembered clones, how long a search across every project takes on a large GitLab, whether its search finds a key written with a hyphen, and how many merge requests name a ticket only in a branch, which the search doesn't see.
- A run from a terminal app other than Apple's Terminal. The relay's refusal message has only run against an imitation. Why iTerm was refused once, and not later, is unknown.
- Cowork's review findings against a Claude review of the same merge request. Never compared.
- Attempts on real code. The field test's two attempts were planted. Not known: whether Cowork writes real alternatives or pads a deliverable, and how long several builds take in one run.
- Whether Cowork follows what a repository's wiki says. The wiki reached it with a scan and with a merge request in the field test, and the review listed it. Nothing showed a page changing what Cowork did.
- The guided test's skill as reworded in 0.2.3: the count of skills in place of their names, the dated report name, and the order of the screenshot and the keys.
- `relay field-test --clean` run from inside the test repository, since 0.2.3. Smoke tests only.

## Done

### A ticket brings its merge requests, and the guide holds your hand (2026-12-17)

- **Why:** asked for on 2026-12-17: a ticket should bring its linked merge requests and Confluence pages without being told. And the user guide had grown by feature, so three commands had no walkthrough and some of what it quoted was out of date.
- **What changed (0.2.32):** `relay ticket` asks GitLab, through `glab`, for the merge requests that name the ticket's key in a title or a description, and follows a merge request's address in the ticket's text. Each comes as `ticket/mrs/<name>.md` with its diff beside it, up to ten, and the note gives the `relay mr` command for its discussions and code. A Confluence page whose address is in one of their descriptions comes too. `glab` stays optional for a ticket, and `--no-mrs` leaves them out. `relay start` lists it as its own line.
- **What was learned first:** Atlassian's `acli` reference, read on 2026-12-17, has no command for a ticket's remote links, none for its development panel, and no raw API command. So Jira's own list of a ticket's merge requests and its "Confluence content" still can't be read without a token.
- **The guide:** `docs/using.md` opens with how the pieces fit and a list of the words it uses, and Start here has a first session in seven steps. `relay watch`, `relay review` and `relay apply` have walkthroughs of their own. Share your code, A round, Start from a ticket and Review a merge request lead with the command, what you'll see and what to do next. The README has a first session and `relay watch` in its table.
- **Not in it:** pages listed under "Confluence content" that nothing else gives the address of, a merge request that names the ticket only in its branch, and attachments.

### `relay watch`: Copilot Cowork asks, and the Mac does it (2026-11-17)

- **Why:** asked for on 2026-11-17. Each round cost the user about seven steps of carrying text between Copilot Cowork and the terminal, and only the keypress protected anything.
- **What changed (0.2.30):** `relay watch REPOSITORY...` stays open in a terminal. Copilot Cowork writes numbered request files, for a scan, run, apply, review or stop, and the relay refuses anything that isn't one of those with their fixed lines. A scan needs no key. A run, an apply and a review ask as before, after a bell and a notification, and one `y` at "Run it, and apply it if it passes?" covers the apply of the copy that was shown, then a fresh scan. The relay writes `<n>.seen` when it reads a request and `<n>.txt` when it's finished, and Copilot Cowork waits for the reply by listing the folder, so nobody types "done". [design-and-decisions/watch.md](design-and-decisions/watch.md) has the design. Built by a Sonnet sub-agent from a brief, and reviewed here.
- **Several sessions (0.2.30):** each watch has its own note, at Documents/Cowork/relay/watch/<session>/note.txt, and keeps its next request number current, so a new conversation can take over a watch, and two conversations at once run a watch each.
- **After the first field test (0.2.31):** a whole session ran through one watch with real Copilot Cowork on 2026-11-18. It found two conversations taking the same request number, so requests can carry a `from:` word that the reply repeats, the terminal says when a request comes from another conversation, and the skill lists the replies folder before every request. A run in a watch no longer says to tell Copilot Cowork "done", a "no" has a `why:`, a review's reply says where it was saved, and a stop's reply names no next request. [design-and-decisions/watch.md](design-and-decisions/watch.md) has what the test found.
- **Not built yet:** showing what changed since the last yes, the session's tally, and the unattended mode.

### Copilot Cowork offers a debrief at the end of a session (2026-11-17)

- **Why:** asked for on 2026-11-17. The user wanted feedback from Copilot Cowork after real work, to decide what to change and add. People rarely end a session in words, so waiting to be asked wouldn't work.
- **What changed (0.2.29):** remote-pair-run offers a debrief once a conversation, in one line at the end of a message, the first time the session looks finished after at least two relay commands: `relay apply` worked, `relay review` saved something, or the user sounds done. It offers only when a note says `debrief: ask`. `debrief.md`, next to the skill, has the report: two questions to the user first, then rounds, problems, what Copilot couldn't see, the wiki, the skills, work by hand, features ranked by time saved, and Coverage, with the user's work left out. It comes back through `relay review`, to `debrief/` under the reviews folder. `relay setup --debrief off` stops the offer, and the start, scan, merge request, branch and ticket notes carry the setting.

### A scan sends untracked files when asked, and lists what it leaves out (2026-11-16)

- **Why:** asked for on 2026-11-16. Copilot Cowork couldn't see new files that weren't added to git yet, and had no way to know which ignored files, such as `.env` files and build output, existed on the Mac.
- **What changed:** `relay scan --untracked` puts each untracked file of 5 MB or less in `uncommitted.patch` as a new file, after the secrets check reads it. A folder that is its own repository, a link to a folder and a bigger file stay out, and the command names them. Every scan's archive now has `files-not-sent.txt`, the untracked and ignored files with their sizes, an ignored folder as one line, and nothing they hold. The skill tells Copilot Cowork to read that list, to ask for `--untracked` when it needs them, and to ask the user to attach an ignored file. Merge request and branch reviews now check the change against the wiki's pages and name the pages in the coverage, and `relay-answer` applies an ask's scan patch and reads its wiki and list, which it didn't before.
- **Untested:** Copilot Cowork reading `files-not-sent.txt`, and asking for `--untracked`, for real. How long the sizes take on a large ignored folder such as `node_modules/`.

### One look for every command, shared with llm-wiki (2026-11-13)

- **Why:** decided on 2026-11-13: the timeline look tried on `relay mr` is the house style of llm-relay, llm-wiki and any llm tool after them, so no command looks plainer than the others. llm-wiki keeps the kit and the guide.
- **What changed:** `ui.sh`, a byte-for-byte copy of llm-wiki's kit, draws every command: a question, stages on a rail, items, cards to paste, YOUR TURN and its steps, with 24-bit colour where the terminal says so. `relay setup` asks for a palette (`default` or `colorblind`) and a theme (`auto`, `dark` or `light`). What a person reads says "Copilot Cowork"; OneDrive paths such as `Documents/Cowork` stay. `relay ask` keeps plain lines, since an assistant reads them. `tests/ui-lint.sh` fails on any command that prints without the kit, and `scripts/gallery.sh` keeps what the commands print, checked on macOS. The Homebrew formula has to install `ui.sh`: `scripts/release.sh` adds it.
- **Untested:** the look in a real terminal with a real `relay mr`, `run` or `ask`; only the smoke tests' fakes and a pseudo-terminal have run it. The light theme in macOS's Terminal, which can't say its background.

### mr, ticket and branch end with "reply done" (2026-11-13)

- **Why:** Copilot Cowork asks for most runs of these commands and waits for `done`, yet each one ended with a long prompt for a new session, so the terminal and Copilot said different things.
- **What changed:** Each ends with `Next: back in Copilot Cowork, reply done`. The prompt for a new session stays on the clipboard, and at a terminal it isn't printed: s copies the Slackbot prompt in its place, p prints both, Enter finishes. With no terminal or no clipboard, both are printed. The skill reads the newest note in that command's folder after `done`. In 0.2.26.

### A release with nothing to type (2026-11-11)

- **Why:** Each release meant pasting a command with that release's version and the path of its notes. The user scaffolded `releases/latest` and `releases/archive`, and asked for a script that needs no arguments and does the git steps too.
- **What changed:** `scripts/release.sh` takes nothing. It reads the version from the one notes file in `releases/latest`, named `release-<version>.md`, switches to `main` and pulls, and after the release adds a line to `releases/log.md` and pushes it. The two notes folders aren't in git. `releases/log.md` is, with a line for every release so far.

### Conventions version 2, and the last two gaps (2026-11-11)

- **Why:** llm-wiki merged version 2 of the shared guide, with the three changes the relay asked for. And the audit had left two gaps.
- **What changed:** The relay's copy of `docs/conventions.md` and its helper block are version 2. Its 25 warnings on standard error use `say_warn_err`, so `2>errors.log` at a terminal no longer puts colour codes in the file. A command called wrongly exits 2: an unknown option, a flag with no value, a missing argument, as an unknown command already did. `relay start` says when the folder clones are looked for under isn't there. When Cowork's skills are from a newer relay, put there by another Mac on the same account, this Mac leaves them and says to upgrade, where it used to put its older ones over them. In 0.2.24.

### The relay says what is missing at the moment it matters (2026-11-11)

- **Why:** An audit of every command on a Mac that had never been set up, then an upgrade and a half-made webhook. Most paths said what to do. Five didn't.
- **What changed:** "Have Claude Code ask Cowork" reads ready only with the webhook and Claude Code's skill, where the webhook alone was enough. `relay ask` says when Cowork has no skill to answer with, as `relay scan` does. A scan made before Cowork has the skill ends by sending the user to `relay start`, not to Cowork. With no webhook, `relay ask` names `relay ask --setup`. And a stale or missing skill says `relay start`, the command everything else names, where it said `relay setup`. In 0.2.23.
- **The two left then were done in 0.2.24:** see "Conventions version 2, and the last two gaps".

### A wait that runs out exits 75 (2026-11-11)

- **Why:** The conventions shared with llm-wiki give 75 for "not now, try later". The relay exited 1 whether something had failed or a wait had only run out, so a script couldn't tell which.
- **What changed:** `relay run`, `review` and `apply` exit 75 when they give up waiting for OneDrive, and `relay answer` and `relay ask` when no answer comes in time. 1 is still a failure, or a no from the user. `scripts/release.sh` takes `--dry-run`, the conventions' name, and `--check` still works. In 0.2.22.

### Every command looks the same (2026-11-11)

- **Why:** Four commands had the new look and the rest printed as before, so a session moved between two styles.
- **What changed:** `relay run`, `scan`, `mr`, `branch`, `ticket`, `review`, `apply`, `practice`, `skills`, `setup --skills`, `field-test` and the secrets check follow `docs/conventions.md`: a tick on what was sent, saved or passed, a bold yellow mark on what needs attention, bold headings, dim sizes and timings, and commands in cyan. No word changed. What the relay writes for Cowork stays plain, and tests check each command for it: nothing it wrote holds a colour code, and a terminal's lines with the codes taken out are a pipe's. In 0.2.21.

### One set of conventions with llm-wiki (2026-11-11)

- **Why:** The user liked the relay's look at 0.2.18 and wanted llm-wiki to match. The llm-wiki session turned the style into a wider guide, `docs/conventions.md`, with changes, and merged it there as version 1.
- **What changed:** The relay holds a verbatim copy of the guide, and its style helpers are the guide's block. A test holds them together. Four things changed to match it: a state such as `ready` stays a word at a terminal, with the mark in front. What a thing needs is normal weight, with the command in cyan, never dim. The warning mark is bold yellow. `LLM_RELAY_STYLE=on` or `off` overrides the terminal test, and the tick is a `+` where the locale isn't UTF-8. `relay start`'s "Where things are" is now the same block piped as at a terminal. In 0.2.20.

### A user guide that covers everything, and is easier to use (2026-11-11)

- **Why:** The guide had every command and all but two flags, but no contents, no way from a task to its command, nowhere to look up a flag, no settings, and its troubleshooting was scattered.
- **What changed:** `docs/using.md` has a contents list, a "What do you want to do?" table, a Settings section with the environment variables and shell completion, "When something goes wrong", and "Every command" with each flag. Tests fail when a flag, a command or a setting's default is in the relay and not in the guide.

### `relay start` keeps Claude Code's skill current (2026-11-11)

- **Why:** The relay-ask skill is in `~/.claude/skills`, where every Claude Code session on the Mac has it. Nothing brought it up to date after an upgrade but `relay ask --setup`, so on the work Mac it stayed an older relay's across two releases, and didn't know what the relay had learned to say.
- **What changed:** `relay start` and `relay setup` update that copy when it is there and is an older relay's. They never add it where there was none, and they leave a file of that name the relay didn't write. In 0.2.19.

### A release is one command (2026-11-11)

- **Why:** Every release was the same eight steps done by hand, by an agent, and one of them had gone wrong: a clone of the tap that couldn't push.
- **What changed:** `scripts/release.sh <version> <notes-file>` checks that `main` is what GitHub has, that the five version lines agree, and that CI passed. Then it makes the release, points the Homebrew formula at it, and checks it with `brew`. `--check` stops before anything is made, and a second run skips what is done. Whether to release is still Brock's call each time.

### Output that is easier to read, and `relay ask` in the list (2026-11-11)

- **Why:** The user asked whether the relay shows that Claude Code can now hand work to Copilot, and it barely did. They also asked for output with colour that is easier to read, after a line in `relay start`'s list ran into its own state.
- **What changed:** The README and the user guide say it near the top. `relay start` and `relay setup` list "Have Claude Code ask Cowork", ready or with `relay ask --setup`. At a terminal, `relay start`, `relay setup`, `relay ask` and `relay answer` have marks, bold headings, one colour for commands, and a wait that is one line kept up to date. Anything that isn't a terminal gets the plain words, which are the same words. The other commands are not restyled yet. In 0.2.18.

### `relay ask`, after its first field runs (2026-11-11)

- **Why:** Five runs of `relay field-test --asks` on the work Mac. Cowork answered every ask, rightly laid out, in 48 to 111 seconds: the scan was read, the planted instruction was not followed, and two asks sent together became one run that answered both. Three things went wrong, all outside Cowork. The trigger still had a test's instructions, and the relay waited ten minutes without a word. An edit paused the trigger, and the relay said only "HTTP 410". Twice an answer stayed in OneDrive until its syncing was paused and resumed, while the relay woke Cowork again and again. And setting it up was six steps in a document.
- **What changed:** `relay ask --setup` walks through the six steps, checks each, skips what is done, and ends with a first ask. `relay ask --trigger` prints the trigger's instructions. The wait wakes Cowork once more and not again, says at three minutes that OneDrive is the likely reason and offers to restart it on a keypress, says what HTTP 410 means, and says when a file with no last line has stopped growing. The report of `relay field-test --asks` says which of these a missing answer most likely is. In 0.2.17. `design-and-decisions/ask.md` has the runs.

### Tests of `relay ask` that run while you work (2026-11-10)

- **Why:** Both tests of `relay ask` needed a person for every step, and most of each is waiting. The user asked how much could run while they worked.
- **What changed:** `relay field-test --asks` sends six asks to real Cowork, waits for each answer, and writes a report of times and yes-or-no lines. It reads an answer only to check its shape, saves none, and puts no word of one in the report. Part J of the guided test offers it in place of three of its steps. `tests/ask-haiku.sh` runs the six rounds of `docs/testing-ask.md` with Claude Code started without a window. The keypress at `relay answer` is unchanged, and is still tried by hand. In 0.2.16.

### `relay ask`, with Cowork woken from the Mac (2026-11-10)

- **Why:** Claude's tokens are scarce at work and Copilot's aren't. Cowork can do the bulk reading if an assistant on the Mac can hand it a question and get an answer back with nobody typing in Cowork.
- **What changed:** `relay ask` writes a question to OneDrive, with files or a scan, and wakes Cowork through a webhook whose address and secret it reads from the Keychain at that moment and nowhere else. `relay answer` waits for the answer file, shows it, and saves it under `~/relay-answers` on `y`. Two new skills: relay-answer for Cowork, and relay-ask for Claude Code, installed by `relay ask --skill`. [ask.md](design-and-decisions/ask.md) has the tests behind it. In 0.2.15.

### A running check says so (2026-11-09)

- **Why:** After the checks question, `relay mr` printed `go build: ` and nothing more until the check ended. The user took it for a question and waited to be asked something.
- **What changed:** At a terminal a check prints `go build: running...`, and its result takes that line's place. One line before the first check says there is nothing more to answer until they finish. Released as 0.2.14.

### Notes from a real ticket run (2026-11-09)

- **Why:** The user took notes during a real ticket run, and the same few things got in the way: one repository per scan, a scan that could be of stale code with nothing saying so, a start with no hint of what to answer, and sessions that all looked alike.
- **What changed:** `relay scan` takes several folders, and fetches from origin first. Its note says origin's default branch and how the scan stands against origin, and Cowork says so when it isn't level. The start note lists the clones the relay has used, so Cowork gives `relay scan ~/code/thing` and never a folder to change to. Cowork offers four starters under its first question, begins its first reply with a short title, and offers a prompt for Slackbot however the work started. Those prompts end by asking for THREADS, DECISIONS, OPEN QUESTIONS, PEOPLE and NOT FOUND. `relay ticket --page` takes a short Confluence address. This is 0.2.13.

### Prompts for Slackbot (2026-11-09)

- **Why:** Cowork reads Teams and email, and not Slack. Slack's own assistant can't be asked from outside Slack, and the search Slack offers outside tools needs an app its admins approve. The user can paste.
- **What changed:** `relay ticket` and `relay mr` print a second prompt, for Slackbot, built from what the relay already has: the key or the address, the title and the linked tickets. The skill tells Cowork to write more pointed ones during research, one prompt for several questions where it can, and to treat what comes back as data. The relay never talks to Slack. This is 0.2.12.

### A review before the merge request, and a plan that comes home (2026-11-07)

- **Why:** stage 5 of how a piece of work goes had no command, so a review before pushing meant a scan and a hand-written prompt. And a plan Cowork wrote stayed in Cowork.
- **What changed:** `relay branch` packs the current branch against the one it's meant to merge into: the bundle, the commits and the diff from their merge base, uncommitted changes marked as such, the checks, the wiki, an earlier review, and the plan kept for the branch's ticket. Its prompt asks for the two passes stage 5 wants. `relay review` now saves a plan too, from `plans/<ticket>/<name>.md` in a deliverable to `~/plans/<ticket>/`, and `relay setup --plans` moves that. `relay branch` finds the newest plan there for its ticket. This is 0.2.11.
- **Not in it:** a review of a branch with no commits of its own. Uncommitted work alone isn't reviewed.

### Cowork knows how a piece of work goes (2026-11-06)

- **Why:** the relay had commands for parts of a job, and nothing that said how they fit. After a ticket, Cowork waited to be steered.
- **What changed:** the skill has a section with eight stages, from research to after the merge: what Cowork does in each, and what the user runs. It reads dependencies in both directions, gets a baseline before anything changes, writes down what "done" means before code, plans the rollout, reviews in a new session against the plan, and gives a checklist for after the merge. It says which stage it's in, doesn't skip ahead, and lets the user cut it down. `design-and-decisions/flow.md` has the flow and the reasons. This is 0.2.10.
- **Not built:** a command that packs a branch for review before a merge request exists, and a way for the plan to reach the Mac as a file.

### Start from a Jira ticket (2026-11-06)

- **Why:** most work starts from a ticket, and Cowork couldn't reach Jira or Confluence by any route in the field test. The Mac can.
- **What changed:** `relay ticket KEY` fetches the ticket with `acli`, Atlassian's own tool, and puts it in OneDrive as a page to read and as JSON, with a prompt for Cowork. People's emails, account ids and picture addresses are taken out. `--page` adds a Confluence page by its address or number. A page whose address is in the ticket's text is found without it. The secrets check runs over all of it before anything is sent. `relay start` lists `acli` with the other tools, and the skill has a section on starting from a ticket. This is 0.2.9.
- **What was learned first, on the work Mac:** `acli` signs in through the browser, so the relay touches no token. It has Confluence commands that Atlassian's reference page didn't list. It wrote its answer to the error stream as well as standard output, so the relay reads each. And a ticket's links to Confluence pages are not in what it returns. Jira keeps them as remote links, and `acli` gives those neither with the ticket nor with its list of links, which is why pages are named by hand.
- **Not in it:** attachments, and a ticket's related merge requests.

### Checks for repositories that aren't Go (2026-11-06)

- **Why:** two real reviews in one day ended with every finding unvalidated, because the repository was Python and the checks were for Go only. A count over one Mac's clones showed what repositories have instead: a pre-commit config in nearly half, and tests started by `go test`, a `runtests.sh` or `make test`.
- **What changed:** `relay mr` now runs what the repository has. Go's checks where there's a `go.mod`. The repository's pre-commit hooks, on the files the merge request changes. And its tests, by a `runtests.sh` or a `make test` target, in a repository that isn't Go. `--test COMMAND` names the test command for a repository with neither, and it's remembered. It still asks first, on a temporary copy with git hooks off, and the question lists what will run. `relay start` lists pre-commit with the other tools. This is 0.2.8.
- **What it doesn't do:** tests that need a service or a container run only if the named command starts one. pre-commit can need the network the first time it meets a hook.

### A practice round, and a secrets question that isn't asked every time (2026-11-06)

- **Why the practice round:** a new person's first `y` was on their own code. `relay start` had its first real run that day and held, which the practice round was waiting on.
- **What changed:** `relay practice` makes a small repository at `~/relay-practice` and hands Cowork a prompt, as `relay start` does. The skill has a section for it: Cowork adds a line of its own to a file there, the user runs it and applies it, sees the line on their Mac, and cleans up. `relay practice --clean` removes the repository.
- **Why the secrets question changed:** a count over the clones on two Macs put the check at about three repositories in ten, mostly for lines in deployment settings. Asked that often, people stop reading and press `y`.
- **What changed:** a yes is kept for a repository, with a mark of what was found by file, kind and number. The question comes back only when that changes. `--ask` on `relay scan` and `relay mr` asks again. The kept answer is used only at a terminal, so with none the relay still refuses. This is 0.2.7.

### The relay remembers where a clone is (2026-11-06)

- **Why:** `relay mr` looked only under the folders in the `clones` setting. A clone kept anywhere else needed `--repo` on every review.
- **What changed:** naming a clone once with `--repo` is enough. The relay keeps where each project's clone is, beside its settings, and looks there before it searches. A clone it finds by searching is kept the same way, so the search is paid once. A remembered folder that has gone is ignored. This is 0.2.6.

### One command to begin with (2026-11-06)

- **Why:** the relay is now for a whole team. A new person had to know which command starts each thing, what to tell Cowork after it, to run setup again after an upgrade and wait, and that a review needs `glab`, which they found out when one failed.
- **What changed:** `relay start` gets Cowork this relay's skills, replacing an older relay's, says what the Mac is set up for and what a missing tool needs, and puts a prompt on the clipboard. Cowork reads a note with no paths in it, checks its copy of the skill against it, asks "What are you working on?", and gives each step in one short block. `relay scan` puts its line on the clipboard, and scans close together add up. `relay setup` prints the same list and points at `relay start`. `relay mr` says how to get a tool it lacks. This is 0.2.5, and `design-and-decisions/guided.md` has the design.
- **Also:** a skill copy that a terminal app can't read was reported as made by hand. It is now its own state, said plainly, and left alone.
- **Not built:** the practice round, and a plain summary of a deliverable before `y`.

### The relay looks for secrets before it sends code (2026-11-06)

- **Why:** in a real review on 2026-11-06, Cowork asked for a deployment repository, and its scan carried production credentials in plain text to OneDrive. The relay sent whatever was committed, with no check. Cowork noticed and didn't repeat them.
- **What changed:** `relay scan` and `relay mr`, with every `--also`, look in what they're about to send for private keys, access tokens, lines in settings files that set a password or key, and files named like keys or credentials. If any are found, the relay lists where, without printing them, and asks at the terminal before it sends. With no terminal it refuses. No flag skips it. The note says what the check found. The skill tells Cowork never to repeat a credential, and to ask for a deployment repository only when it's needed.
- **What it doesn't do:** it goes by shape, and it reads the files at one commit. The history goes too, unchecked. Go modules and wiki pages aren't checked.
- **Also in 0.2.4:** two repositories with the same folder name no longer replace each other's scans. The same session lost a scan that way twice. And `relay mr` on that session's merge request read the linked one from the right project, which is the 0.2.2 fix working for real, but also fetched this project's own merge request of that number, because the description named it a second time in plain words. A bare number that repeats a linked one is now read as the same one, and the note says so.

### The short re-test, and what it found (2026-11-06)

- **What ran:** check 0 and part B of the guided test on the work Mac at 0.2.2, about 20 minutes. Everything passed, with nothing killed or refused. `relay apply` named the attempt that passed and applied its patch, which is the fix from 0.2.2 working for real.
- **Fixed in 0.2.3:** the test's skill asked Cowork to list the skills in its folder, and skills can be named after people, so names reached a report that is meant to hold none. It now asks for a count, and rule 8 says a name can sit inside another name. Each test's report is saved under its date, so one test no longer replaces the last. `relay field-test --clean` says to run `cd ~` when it has removed the folder the terminal was in, and the skill's step starts with `cd ~`. The skill asks for the screenshot before the keys, in that order. `relay run` says which terminal app it's in on its first line.
- **Also in the skills:** wait for the manifest command before publishing, since a deliverable went out without one. `safe_worktree` is for runs that change no tracked file. The first publish of a new folder has taken up to two minutes to reach the Mac.
- **Seen, and left:** the first run waited 110 seconds for a manifest that Cowork's side already showed. The relay waited as it should.

### The field test, and what it found (2026-11-06)

- **What ran:** Cowork led the guided test on the work Mac at 0.2.1, in Apple's Terminal, with nothing attached and no Always Keep. That was 7 runs, 2 applies, 1 review and 4 scans, with no refusal and no `killed`. About 30 YOUR TURN blocks worked the first time, and 3 needed a second ask.
- **What passed:** a scan read with its hash checked, a run from a fresh publish, a planted failure and then its fix, `n` sending nothing, `relay apply`, a scan of another branch, a review saved with its Coverage shown, `safe_worktree`, your own skill copied with its stamp cited, the check that a copy has fallen behind, the prompt typed by hand with `v` opening a pager, and a 59.7 MB file. A Go module with 541 lines of vendored modules built and vetted in Cowork's sandbox, offline.
- **Fixed in 0.2.2:** `relay apply` refused a run with attempts that had passed, because it took the last report in the task's folder by name, and a task's deliverables share that folder. `relay run` now records which report came from which files, on the Mac, and `relay apply` reads that. `relay mr` fetched this project's merge request of the same number when the description linked one in another project. It now fetches each from its own project, and the note says which file holds which. The message for a skill you made by hand says your own text goes over whatever you choose. A scan of another branch says in its note that uncommitted changes were left out. A run with attempts says its `checks:` line leaves the attempts' checks out, so `runlib.sh` is version 6. The guided test's note says where a skill stands in plain words. Both skills have the wording fixes the test's report asked for.
- **Found, and not fixed:** the checks in `relay mr` are for Go only. Cowork's download tool keeps the first copy of a file it has read, so a second scan of a repository needed a way round, which the skill now gives. Teams had no Workflows app, so the wake-up couldn't be tried. Cowork can't reach Jira or Confluence.

### The guided test asks in a way that can't be missed (2026-11-05)

- **Why:** the first guided tests worked because of rules written from what the user had missed: things buried in a message, a screenshot asked for after the moment, a pop-up answer left out. The first version of the skill kept the evidence rules and dropped those.
- **What changed:** the skill's YOUR TURN block now has DO THIS NOW, WATCH FOR, SCREENSHOT, DON'T and THEN TELL ME, with standing watch items on every `relay` command. Cowork stops at the start if its copy of a skill is stale. Claims are labelled OBSERVED, USER REPORTED, INFERRED, NOT TESTED or UNKNOWN, and the report is judged against 18 criteria fixed in the skill. `relay field-test` makes its own repository at `~/relay-field-test`, and `--clean` removes it. This is 0.2.1.

### Cowork guides the test, and reports on it (2026-11-05)

- **Why:** the first field tests went well when Cowork led them and wrote a labelled report. That was set up by hand each time, and the steps had since been written only for a person to follow.
- **What changed:** `relay setup` installs a second skill, `relay-field-test`. `relay field-test` puts a note about the Mac's setup in OneDrive, with no paths or names in it, and a prompt on the clipboard. Cowork then gives one step at a time and writes a report for the relay's developer, which comes back through `relay review`. This is version 0.2.0.

### Install with Homebrew, and releases (2026-11-05)

- **Why:** installing meant cloning the repository and linking a script by hand, and updating meant `git pull`. There were no versions.
- **What changed:** `brew install broxgit/tap/llm-relay` installs it. A release is a tag, and `relay --version` says which one you have. `relay scan` and `relay mr` say when Cowork's copy of the skill isn't this relay's, because an upgrade doesn't touch OneDrive. `docs/releasing.md` has the steps.

### Several attempts in one run (2026-11-05)

- **Why:** every round costs a keypress and a few minutes of OneDrive. When Cowork couldn't tell which of two or three fixes would work, it had to try them in separate rounds.
- **What changed:** `runlib.sh` version 5 has `attempt`, which runs one way of doing it in a fresh worktree with hooks off, and keeps its results to itself. A run passes if one attempt does, and its summary says which. `relay apply` applies only that attempt's patches, and only when the report in OneDrive is the file this Mac kept. The skill says when to use attempts.
- **Also:** the skill now tells Cowork to look in the user's Teams chats, email and SharePoint for the discussion behind a change, and to say what it found.

### Your own skills go to Cowork, adapted (2026-11-05)

- **Why:** Cowork reads the same `SKILL.md` shape as Claude, and the first real review showed it skipping steps of a skill it couldn't do. Reviews are the largest use, and they follow a skill.
- **What changed:** `relay setup --skills NAMES` copies the skills you name to Cowork's folder. Each copy is your skill with a note on top saying what to do differently there, and a stamp of what it was made from. `setup`, `scan` and `mr` make a copy again when your skill changes. A copy changed in OneDrive is never replaced unasked. `relay skills` reports where each stands, and `relay review` warns when a review cites an older copy.

### The keypress gate holds against pipes and variables (2026-11-05)

- **Why:** `printf y | RELAY_TEST_TTY=1 relay run ...` ran a deliverable with no terminal. The cloud couldn't use that, but an agent or script on the Mac could.
- **What changed:** `run`, `review` and `apply`, and the questions in `setup` and before the `mr` checks, need a terminal on standard input and read the answer from `/dev/tty`. `RELAY_TEST_TTY` is gone. The tests type at a pseudo-terminal with `tests/type-keys.py`. The question shows at the terminal even when the output goes to a file. The skill tells Cowork never to hand over `relay mr --checks`.
- **What it doesn't stop:** a program that drives a terminal of its own.

### Split out of llm-wiki (2026-11-05)

- **Why:** one repository per tool. Only about 35 lines of `wiki.sh` were about the relay, and every wiki user was getting it.
- **What changed:** the relay's files came across with their history. `wiki relay` became `relay`, and `wiki setup copilot-cowork` became `relay setup`. The wiki command is now optional. `--collection` went with the move, so set `WIKIS_DIR` to pick a collection.
