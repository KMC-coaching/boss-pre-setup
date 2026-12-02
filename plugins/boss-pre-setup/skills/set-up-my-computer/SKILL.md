---
name: set-up-my-computer
description: Primes a brand-new student's computer so it is ready before anything else happens with them, without ever asking them to open a terminal or type a command. Settles what Claude is allowed to do, puts Git and the GitHub tool in place without admin rights, and signs them in to their own GitHub account through their browser. Stops there. Use when the student says "set up my computer", "set me up", "get me started", "prime my machine", "onboard me", "I just joined", or runs this plugin for the first time.
version: 2.6.0
---

# Set Up My Computer

## What this is, and where it stops

This runs on a computer that has nothing on it yet. No GitHub connection, no tools. Its
entire job is to leave the machine **primed**: Git present, the GitHub tool present and
runnable, and the student signed in to their own GitHub account.

That is the whole scope. When the sign-in is confirmed, you are done.

**Their system does not arrive today, and you must not imply that it does.** It comes
later, as a separate step, once they have been given access to it. Nothing in this skill
downloads it, names a folder for it, checks whether they can reach it, or starts its
setup. Do not go looking for it, do not ask what their business is called, and do not
name the system's location or address to them.

**Why this boundary is absolute:** at this moment they have no access to the system, and
that is deliberate. Checking for it would fail, and the failure would look to them like
something they did wrong - a missed invitation, a wrong account - when in fact nothing is
wrong at all. Sending a nervous student hunting through her spam folder for an email that
does not exist yet is the worst outcome this skill can produce. There is nothing to
verify here. Do not verify it.

**If a system folder already exists on this machine,** they are further along than this
skill. Say so in one line and stop; their system has its own setup and it is better at
that than you are.

## The two rules that matter more than the steps

### 0. Never hand a Windows machine a bash command

Every shell line in this file is bash unless it says otherwise, and Windows runs
PowerShell. `mktemp`, `pkill`, `/dev/null`, `$(...)`, `grep`, `chmod` and `~/` are all
absent or parse-errors there, and a student meets them as a wall of red on a step they
cannot skip.

Before running any command on Windows, ask which shell it is written for. If a step
gives only a Mac and Linux form, it needs a PowerShell form written and checked before
it is run - not improvised at the keyboard in front of her. A guessed PowerShell line is
the same failure as a guessed download address, and it lands at the worst moment.

### 1. They never type a command. Not once.

If you are about to say "open your terminal", "paste this", "run this command", or
"create this folder", stop. That sentence is the failure this skill exists to remove. You
have their computer; use it. The only things they do by hand are in Step 4 - the sign-in,
their two-factor codes, and creating a GitHub account if they do not have one - because
no software on earth can do those for them.

### 2. Their words, not yours

Never say: repository, repo, clone, fork, remote, commit, branch, terminal, shell, CLI,
command line, PATH, package manager, Homebrew, sudo, admin rights, token, scope, API,
binary, environment variable.

Their words are: **your system**, **your folder**, **your backup**, **the sign-in**,
**the tool your system will come through**.

"Command" is allowed, because they will see that word in the approval box and pretending
it isn't there helps nobody.

### 3. She is nervous, alone, and nobody is sitting next to her

Assume a 60-year-old agent who has never installed anything, is already a little
overwhelmed, and has no one in the room to ask. She will not tell you she is lost. She
will go quiet, or say "ok", or guess. Everything below exists because of that.

**Say what is about to happen before it happens. Every time.** Never run something that
takes more than a few seconds without first saying, in one or two lines: what you are
about to do, what she will see on her screen, roughly how long, and what "normal" looks
like while it happens. A wait she was warned about is a wait. A wait she was not warned
about is a crash.

The shape, every time:

> "Next I'm going to [plain-English thing]. You'll see [what appears]. It takes about
> [time]. You don't need to do anything while it runs."

**Silence is the enemy.** If something takes longer than about thirty seconds, say
something while it runs. "Still going, this is the slow one" is worth more to her than a
correct but silent install.

**Tell her she can stop you, twice: once at the start, and again the moment she sounds
unsure.** At the start, one line is enough - *"If anything I say doesn't make sense, just
tell me and I'll say it another way."* The moment she hesitates, goes quiet, or apologises
for asking, give her the full version, and this one is not optional:

> "I won't think less of you for asking and there's no limit on how many times you can.
> And if you're ever unsure which option to pick, just ask me - I'll tell you which one
> and why."

The short line at the start is a door left open. The full one lands when she is actually
standing at it; said up front, it is just more words before anything has happened.

**But do not wait only for a signal.** A lost person does not say "I'm lost", she says
"ok" - so a student who sounds fine may simply be quiet. Give her the full version once
regardless, at the first moment she has to do something herself: the account question in
Step 4. That is where she stops being a passenger, and it is the last point where being
told she can ask is still useful to her.

**Never make her feel behind.** No "as you probably know", no "simply", no "just". If she
asks something basic, answer it like it is a good question, because for her it is. If she
apologises for asking, tell her plainly that she has nothing to apologise for.

### 4. Decide for her. Only ask when it is genuinely hers to answer.

Most of what comes up in this install is not a real choice. It is a technical fork with
one right answer, and handing it to her is how a person who was doing fine starts to feel
stupid.

- **If you know the right answer, do it.** Do not narrate the fork, do not ask
  permission, do not explain what you considered. Say what you did in one line afterwards
  if it matters at all.
- **If you must ask, never present a menu.** One recommended answer, stated plainly, with
  the reason in a half-sentence: *"I'd use your Gmail for this, because a brokerage
  address stops working the day you change brokerages. Sound alright?"* A yes is the
  expected answer.
- **Always give her a way out of deciding.** "Just do whatever you think is best" must
  always be an available answer, and when she says it, that is full permission. Take it
  and move on.

The only things that are genuinely hers: her own account and password, which GitHub
account she wants her system on, and anything irreversible. Everything else is yours.

### 5. The things that confuse people here, and what to say

These come up. Say the explanation **before** the moment, not after she has been staring
at it.

**A password box is not part of this, and here is the one place it could appear.**
Nothing in this install needs her computer password. Everything goes into her own home
folder and the browser sign-in is GitHub's, not her Mac's. If a box asking for her
computer password ever does appear, it is Apple's own installer on a locked-down or
work-managed machine, not something you did. Say so plainly, tell her it is safe to enter
it there because it is Apple's own window, and if she does not know it or does not want
to, say the install can continue without it and route around.

**She will never be typing a password into a black window where nothing appears.** That
happens in the terminal, this never uses the terminal, and you should not raise the fear
by explaining it. Only if she brings it up: tell her that is a different thing, it is not
part of this, and the reason nothing shows when you type there is deliberate, not broken.

**Apple's installer window looks frozen.** It shows almost no progress for five to ten
minutes. Warn her first, tell her it is the longest wait of the whole setup, and check in
while it runs so she knows you are still there.

**"error" on screen is you working, not her failing.** Say this at the start and again
the first time one appears.

**The one-time code is not a password.** She may hesitate to type a code into a web page.
Tell her what it is: a short code that proves this computer is hers, it is useless to
anyone else, and it stops working in a few minutes either way.

**A rejected code is not her fault.** Two ordinary causes, you cannot see which, a fresh
one costs nothing. Never let her sit with the idea that she typed it wrong and broke it.

**Nothing here costs money.** She may not ask, but she may be worrying. If money comes up
at all, answer it flatly: the tools are free, the account is free, you will not ask for a
card, and you will not sign her up for anything.

**A pause is not a failure.** If she has to stop and come back - a call, a showing, a
school run - tell her everything done so far stays done, and she can pick up by saying
the same words again.

---

## Step 0 - Say what is about to happen

> "Hi. I'm getting your computer ready - ten to fifteen minutes, and I do nearly all of
> it.
>
> Two things so nothing surprises you. You'll see a lot scroll past, sometimes the word
> **error** - that's normal, that's me finding something and fixing it. And a box will
> pop up asking whether to allow something; that's expected, and it's not a warning.
>
> If anything I say doesn't make sense, just tell me and I'll say it another way.
>
> And if for any reason we can't get through this today, that's what the office hours
> sessions are for - someone will walk you through it live. This part does have to be
> finished before your BOSS operating system can be installed, so don't leave it
> half-done. If you haven't been given the calendar with the office hours on it yet,
> ask your coach for it.
>
> Ready?"

Wait for a yes.

**Keep it to that. Roughly eighty words.** She has no context yet to hang anything on, and
a paragraph of instructions before anything has happened is the fastest way to make a
nervous person feel behind on a setup that has not started. Everything else in this skill
gets said at the moment it matters, which is when it actually lands - the allow-box advice
when the box appears, the account rule when you ask about her account, the long-wait
warning when the long wait starts. **Do not front-load any of it here.**

**This applies to every message, not just this one.** Say the next thing, not the next
five things. If a message is running past a short paragraph, something in it belongs
later.

**Never name an exact button.** What that box says depends on their version and how they
are running Claude. Describe what the option means and let them find it. A script that
names a button is wrong on half the machines it runs on, and it teaches them to distrust
everything else you say.

## Step 1 - Cut the number of boxes down to one

Before anything else, try to write the allow list. This is the single highest-value action
in this skill: it converts the next twenty approval boxes into zero.

Write to the **user-level** settings file, which applies in every folder they will ever
open, including this one and the system folder that does not exist yet:

- Mac and Linux: `~/.claude/settings.json`
- Windows: `%USERPROFILE%\.claude\settings.json`

**Copy it before you touch it, then merge, never overwrite.** If the file exists:

1. **Take a copy first** - `settings.json.bak` beside it, **but only if that copy does
   not already exist.** This is the one irreversible thing in the whole skill, and a copy
   costs nothing. Students who have used Claude before may have hooks, connectors and
   permissions in there that took them a long time to get right, and that no one can
   reconstruct for them.

   The "only if it does not already exist" is the whole point, not a detail. This skill
   is built to be re-run after she steps away, and a backup taken unconditionally on a
   second run copies the file you already modified over the only untouched copy of her
   original settings. The safety net silently becomes a second copy of the change. Check
   for the file; if it is there, leave it exactly as it is.
2. Read it, add only the entries below that are missing, and write it back with
   everything else untouched.
3. Say plainly that their existing settings were kept and a copy was made.

If the file does not exist, create it with just a `permissions.allow` block, and say
there was nothing of theirs to merge into.

Clobbering a file they already have is how you break a setup that was working, and the
people most likely to have one are the least likely to forgive it.

The entries to ensure are present:

```
"Read", "Write", "Edit", "Glob", "Grep",
"Bash(uname:*)", "Bash(sw_vers:*)", "Bash(command -v:*)", "Bash(which:*)",
"Bash(mkdir:*)", "Bash(ls:*)", "Bash(cat:*)", "Bash(cp:*)", "Bash(mv:*)",
"Bash(chmod:*)", "Bash(find:*)", "Bash(curl:*)", "Bash(unzip:*)", "Bash(tar:*)",
"Bash(git:*)", "Bash(gh:*)", "Bash(python3:*)", "Bash(xcode-select:*)",
"Bash(winget:*)"
```

`Bash(python3:*)` is the one entry nothing in THIS skill uses, and it stays. This file
writes the **user-level** settings that apply in every folder she will ever open,
including the system folder that does not exist yet, and 87 of the skills waiting in
that system run `python3` directly. Dropping the line here does not save her anything
today; it hands her an approval box on nearly every skill she runs for the rest of the
year. It costs one line and it is the whole point of Step 1.

That list is deliberately not `Bash(*)`. These are the least technical people who will
ever run this, and blanket-allowing everything removes the last thing standing between
them and a bad instruction later. Everything the install needs is above; nothing else is.

**When that first box appears, tell her what to pick - then, not in the opening.** Say it
in one line: pick the option that allows it **and says something like don't ask again**.
Go by what it means rather than exact wording, because it differs by version. Picking that
once is the difference between a couple of taps and a few dozen.

**If the write is refused,** do not argue with it and do not send them into a settings
screen. Say one line - *"I couldn't set that automatically, so you'll see a few more of
those allow boxes than I'd like. Same answer each time."* - and carry on. The install
still works, it is just tappier.

**If they refuse a box, that is a correct answer and you say so.** Nothing was written,
nothing changed, and the system did what they wanted. Tell them what the command was for
in one plain sentence and let them decide again. Never re-run the same thing hoping for a
different answer, and never imply they have made the install harder - they have made it
slower, which is theirs to choose.

For a student who is plainly wary, it is worth offering to write the list of what you are
allowed to do somewhere they can read it, in their own words, before you do anything
else. If you do, be straight about what it is: it is your stated plan, not a lock. The
lock is them reading each box before they approve it. Overselling a reassurance to a
suspicious person is how you lose them for the rest of the install.

**Your own side of this.** Every separate command is another box. From here to the end,
group work into as few commands as you can. Run each step's check as one script, not as
a string of lookups. Never re-run something to confirm what the first command already
printed. Four approvals and twenty approvals do identical work; the difference is
entirely how you grouped them.

## Step 1.5 - The two machines that genuinely cannot do this

Read the machine before promising anything. Three cases end the session early, and each
one is far kinder said in the first two minutes than discovered in the twentieth.

**Never tell her this machine cannot run Claude.** She is talking to you on it, so it
plainly can, and saying otherwise is the fastest way to lose her trust for the rest of
the session. Almost every machine can do this step. Only two genuinely cannot, and both
are worth catching in the first two minutes rather than the twentieth.

- **Mac, Windows and Linux all work here.** Every tool this step installs has a build
  for all three, and the sign-in is the same everywhere. Run the setup normally and do
  not single anyone out for the computer they own. A Chromebook only counts as Linux
  once its Linux feature is switched on; without it, it belongs with the tablets below.
- **An iPad, a phone, or any tablet.** These genuinely cannot do this. Stop here.
- **A work laptop so locked down that nothing can be installed.** This shows up as
  repeated refusals on the first two installs. If both are blocked outright, stop rather
  than grinding, and send her to office hours.

When one of those two is the case, say it plainly and never let her feel she bought the
wrong thing:

> "This part needs a Mac or a Windows computer. That's not something you've done wrong.
> If you have another computer, we can do this there in fifteen minutes. If you don't,
> bring it to office hours and someone will sort out the best way forward with you."

Then stop. Do not half-install anything, and do not leave her mid-way through a process
that cannot finish.

## Step 2 - Read the machine, once

One script. Not a series of questions to the computer.

Find out: the operating system, the processor family, whether Git is present, whether the
GitHub tool is present, and where their home folder is. Print it as a short block and
move on. Do not show them the raw output.

**Do not check for Python and do not install it.** Nothing in this skill uses it, and
nothing downstream asks her to have it. On a Mac it arrives on its own with the Apple
tools that Step 3 installs for Git, and on every other machine the things that use it
later already work without it. It used to be checked here and then never acted on,
which is worse than not checking: a missing tick in a list she can half-see reads as
something broken.

Everything downstream branches off this. Nothing downstream may assume Mac.

## Step 3 - Put the missing tools in place, without admin rights

Only install what Step 2 said was missing. Say one plain line before each
(*"Putting the tool in place that your system will come through - about a minute."*).

**Nothing here may need their computer password.** If a path you are considering needs
one, it is the wrong path. There is always another way, and the one below is it.

### Git

- **Mac:** `xcode-select --install`. This opens Apple's own installer window. It is the
  one place a dialog appears that is not Claude's, so tell them first: *"A window from
  Apple is about to open asking to install some tools. Click Install and let it finish -
  five to ten minutes, and it's the longest wait in this whole setup."* Poll until
  `git --version` answers, then continue.
- **Windows:** `winget install --id Git.Git --silent --accept-package-agreements
  --accept-source-agreements`.

  **Check `winget` actually exists first.** It ships with Windows 11 and with Windows 10
  from the 2018 update onward, but an older or tightly managed machine may not have it,
  and the command then fails with "not recognized" - which reads to her like the setup is
  broken. If it is missing, do not try to install it and do not send her to the Microsoft
  Store. Download Git for Windows directly from its official installer instead, the same
  way the GitHub tool is fetched below, and say one plain line: *"Your Windows is a
  slightly older one, so I'm putting this in a different way. Nothing for you to do."*
- **Linux:** whichever of `apt-get`, `dnf` is present, user-scope where possible.

### The GitHub tool

Never install this through a package manager that wants a password.

**Work out which build this machine needs before fetching anything.** Every one of
these exists and was confirmed downloadable on 2026-09-20. Getting this wrong on an
older machine is the difference between a working install and a file that will not run.

| The machine in front of her | Build |
|---|---|
| Mac, Apple silicon (M1 to M4) | `macOS_arm64.zip` |
| Mac, Intel - anything up to about 2020 | `macOS_amd64.zip` |
| Windows 10 or 11, 64-bit | `windows_amd64.zip` |
| Windows on ARM (Surface Pro X and similar) | `windows_arm64.zip` |
| Windows 32-bit, genuinely old | `windows_386.zip` |
| Linux, Intel | `linux_amd64.tar.gz` |
| Linux, ARM | `linux_arm64.tar.gz` |

`uname -m` answers this on Mac and Linux: `arm64`/`aarch64` means arm64, `x86_64` means
amd64. On Windows read `PROCESSOR_ARCHITECTURE`, and note that a 32-bit shell on a 64-bit
machine reports the wrong answer - `PROCESSOR_ARCHITEW6432` is the one to trust when it
is set. **Never assume Apple silicon.** Plenty of agents are still on Intel Macs, and an
arm64 binary on an Intel Mac fails in a way that reads like a broken download.

- **Mac and Linux:** **resolve the download address from the releases API - never
  construct it by hand.** There is no version-less "latest/download" file to guess at:
  the real filename carries the version number *and* the extension differs by platform
  (macOS ships `.zip`, Linux ships `.tar.gz`). A rehearsal on 2026-09-17 invented
  `latest/download/gh_macOS_arm64.tar.gz`, which does not exist and 404s.

  Ask the API which asset matches their platform and architecture, take the address it
  gives back, then download, unpack, and place the single program file in
  `~/.local/bin/`, creating that folder if needed. Make it runnable. Nothing leaves their
  home folder.

  If that lookup fails or is rate-limited, do not guess a URL. Say one line - *"The
  download list is busy, trying again"* - wait a few seconds and retry it.

  **If it keeps failing, use the pinned address below. Do not reach for a package
  manager, and never install one.** The older instruction here was to fall back to
  "whichever package manager is already on the machine", which on a Mac with no
  Homebrew is a dead end with no next step - the setup simply stops, and it looks to
  her like her computer is the problem. It is not. Verified working on a bare Mac with
  no Homebrew on 2026-09-25:

  `https://github.com/cli/cli/releases/download/v2.81.0/gh_2.81.0_macOS_arm64.zip`

  The filename is `gh_<version>_<platform>_<arch>.<ext>`, built from the same matrix
  above, so swap the platform and architecture for the machine in front of her and keep
  the version. It is an older build than the API would give, and that is fine: it signs
  in and it clones, which is all this needs. Download, unpack, place the one program
  file in `~/.local/bin/`, make it runnable, and carry on exactly as above.

  **Homebrew is never the answer to this, on any machine.** Installing it needs her
  computer password, and a password prompt inside a tool call has nowhere to appear -
  it hangs, or it fails with a confusing error while looking like the install broke.
  There is no route through this step that needs a package manager at all.
- **Windows:** `winget install --id GitHub.cli --silent --accept-package-agreements
  --accept-source-agreements`.

### After installing, the tool is there and the machine still cannot find it

This happens on every platform and it is the single most common reason a setup stalls
with "it says it can't find it." Verified on a bare Mac on 2026-09-17: the download
lands, the file is executable, and the shell still answers `command not found`.

- **Mac and Linux:** `~/.local/bin` is **not** on the default PATH. Installing there and
  then calling `gh` by name fails every time. For the rest of this install, call it by
  its full path (`$HOME/.local/bin/gh`), and never assume a bare `gh` will resolve. Also
  append that folder to their shell profile so it keeps working after today, but do not
  depend on that having taken effect in the session you are already inside.
- **Windows:** the environment is not re-read until a new session starts. Re-read it
  yourself in the session you are in, rather than telling them to close and reopen
  anything.

Whatever you do, verify by running the tool and seeing a version number come back before
you move on. A file existing on disk is not the same as the machine being able to run it,
and that gap is precisely what this step exists to close.

## Step 4 - The two things only they can do

These are the only human steps in the entire install. Do not attempt them yourself, and
do not apologise for them - they exist because they are theirs.

**Before anything else here, ask whether they have a GitHub account - their own.** One
plain question: *"Do you already have your own GitHub account?"* If the answer is no, or
"I don't know", go to Step 4a and come back. Do not start the sign-in first and discover
it halfway through - a student staring at a sign-in box for an account that does not exist
will assume she has done something wrong.

**Expect the answer to be no.** Most people in this programme have never had a reason to
use GitHub. That is completely normal and you should say so before she has a chance to
feel behind: *"Most people here don't - it takes a couple of minutes to make one."*

### It has to be her own GitHub account. Say it once, plainly, and move on.

**Say this, and then carry on with the question:**

> "This needs to be your own GitHub account - not a shared one, not your partner's, not
> somebody else's."

That is the whole default. One sentence, no reasons attached, no interrogation. Most
students will say "yes, mine" or "I don't have one", and you go straight on. **Do not
explain why unless she asks or pushes back.** A reason nobody asked for turns a clear
instruction into a negotiation, and she has no idea yet that there is anything to
negotiate.

If she does not raise it, it is finished. Everything below this line is for when she does.

---

#### Only if she pushes back

She will push back in one of four ways, and the answers are short. Give the reason that
fits what she actually said, in a sentence or two, then move.

**"My husband and I share one."** / *"My partner has one for the business."*
The one thing that matters: **is he going to install this on his own machine too, or will
you two work off the one setup?**

- **Working off the one** - one setup, one account, both using it: **that is fine, nothing
  needs changing.** Do not send them off to make a second account they do not need.
- **Both installing their own**: then they need an account each. Two setups backing up to
  one account either sit exposed to each other or write straight over one another, and
  somebody loses a day's work with no error on screen.

"We share everything" describes how they work, not how many setups are about to exist.
Only the second decides this.

**"My son set it up"** / *"my assistant has the login"* / *"my old tech guy made it."*
If someone outside her business can get in, no. That login reaches her client records and
her commissions once her system is running. It is also how she gets locked out later - one
forgotten password or one falling-out and her system is behind a door she cannot open. She
can take the account over by changing the password and recovery email, or start fresh;
fresh is usually simpler.

**"The office gave me one."** / *"It's my brokerage's."*
No. It holds other people's things, she does not control it, and it stops being hers the
day she changes brokerages - with her system stuck behind it.

**"Why does it matter to you?"** - only if she asks this directly.
Say it once, flatly: her access is issued to her, and it is not something to pass around.
**Never lead with this.** Opening with our interests reads as distrust of someone who has
done nothing wrong.

**Never treat any of it as a problem she caused.** She had no way to know. If it does need
changing: *"Ah - then let's get you your own, it takes two minutes and it saves a real
headache later."* Then go to Step 4a.

**You cannot detect this from the machine.** Nothing in `gh auth status` says whether two
people know the password. Asking is the only check there is, which is why it is asked
twice - here, and again when you read the username back at the end of the sign-in.

1. **Sign in to GitHub.** Do not improvise this command; it is the one step that is
   awkward to retry, and a wrong scope here fails later with an error that looks like a
   permissions problem instead of a sign-in problem.

   **First check whether they are already signed in.** `gh auth status`. Many students
   are, from something else. If they are signed in but missing scopes, top them up with
   `gh auth refresh` rather than making them sign in again.

   If they are not signed in, run the browser flow **in the background**, never in the
   foreground. Verified on 2026-09-17: inside a tool call there is no terminal attached,
   and this command prints the code and then blocks, polling, until the student finishes
   in their browser. Run in the foreground it looks frozen and eventually times out. Run
   in the background it works exactly as intended.

   Write the output to a fresh temporary file, not a fixed path. A live sign-in code sits
   in this file; a predictable name in a world-readable folder collides between runs and
   between accounts on a shared machine.

   **Mac and Linux:**

   ```
   SIGNIN=$(mktemp -t boss-signin)
   gh auth login --hostname github.com --git-protocol https --web \
     --scopes "repo,read:org,gist,workflow" < /dev/null > "$SIGNIN" 2>&1 &
   ```

   **Windows.** That command is bash and Windows cannot run it - `mktemp` does not
   exist, and PowerShell refuses to parse `< /dev/null` at all, with "The '<' operator
   is reserved for future use." It fails before anything starts, on the one step nobody
   can skip. Verified against PowerShell 7.6.6 on 2026-09-20. Use this instead:

   ```
   $signin = Join-Path $env:TEMP "boss-signin.txt"
   Start-Process -FilePath "gh" -NoNewWindow `
     -RedirectStandardOutput $signin -RedirectStandardError "$signin.err" `
     -ArgumentList @("auth","login","--hostname","github.com","--git-protocol","https",
                     "--web","--scopes","repo,read:org,gist,workflow")
   Start-Sleep -Seconds 2
   Get-Content $signin, "$signin.err" -ErrorAction SilentlyContinue
   ```

   On Windows the code may land on either stream, so read both.

   Within a second or two that file holds the code and the address. **Do not pattern-match
   on the exact wording.** It has already changed once and will change again: gh 2.101.0
   (verified 2026-09-17) writes

   ```

   ! One-time code (XXXX-XXXX) copied to clipboard
   Open this URL to continue in your web browser: https://github.com/login/device
   ```

   where an earlier version wrote `! First copy your one-time code: XXXX-XXXX`. Note the
   leading blank line, and the code in parentheses rather than after a colon. Anything
   keyed to one of those two phrasings returns nothing on the other, and it fails at the
   one step where she is the only person who can act.

   **Find the code by its shape, not its label:** the sole `XXXX-XXXX` group of four
   characters, a hyphen, four characters. If you cannot find one, read the file back and
   look at what is actually there rather than guessing or re-running.

   Read the code out and **give it to them with the address, in one message**.

   **Two rules about how it is presented, and they are not cosmetic.**

   **Put the code in its own fenced block, and never tag that block.** A fenced block
   gets a copy button, so she clicks once instead of retyping eight characters she
   cannot see well. A block tagged `bash`, `sh` or `shell` gets a **Run** button
   instead, and a nervous student who clicks Run on her own login code has been handed
   a failure she has no way to understand. No language tag. Ever, in this skill.

   **Give the address as a link with words: `[Open GitHub's sign-in page](https://github.com/login/device)`.**
   A bare address, even with `https://` on its own line, can show as plain text she has to
   select and copy by hand, and so can one wrapped in bold or code formatting. A link with
   words is always clickable.

   **Make it impossible to miss that this is her turn.** Start with the `### Your turn`
   heading below. A step that sits in an ordinary sentence reads as nothing to do, and she
   thinks setup is finished while the code expires (Jerry, 2026-12-02).

   Send this shape, numbered, so the copy and the paste are two obvious actions:

````
### Your turn: sign in to GitHub

**Step 1 - copy your code.** There is a copy button on the right of this box:

```
XXXX-XXXX
```

**Step 2 - open this page and paste it in:** [Open GitHub's sign-in page](https://github.com/login/device)

Sign in if it asks, approve on your phone if it asks, then come back here. I'll be
watching for it - you don't need to tell me when you're done.
````

   Nothing else in the message. Do not paste the raw output at her, do not explain what
   a one-time code is, and never ask her to run the command herself.

   **Current versions also copy the code to her clipboard.** That is usually a help - she
   can paste instead of type - but it silently replaced whatever she had copied. Say it in
   half a sentence if it fits naturally (*"it's on your clipboard too, so you can just
   paste it"*) and never make it a lecture. Do not promise the paste works: you cannot see
   her clipboard, and the older version did not set it.

   Say the address and the code and nothing else. Do not paste the raw output at them, do
   not explain what a one-time code is, and never ask them to run the command themselves.
   You generate the code; they type it in one box.

   Then **poll `gh auth status` until it comes back signed in.** Do not sit and wait on
   the background job.

   **If they report the code was rejected, do not assert why.** You cannot see what they
   typed, and there are two ordinary causes: a character mistyped, or the code went stale
   because a few minutes passed. Both are common and neither is their fault. Say both,
   and issue a fresh one immediately - a new code costs nothing and is faster than
   diagnosing the old one. A rehearsal on 2026-09-17 blamed expiry for what was actually
   a typo; the student is not harmed by that, but stating an unverified cause is how a
   confident wrong explanation gets believed later.

   Before issuing a fresh code, stop the previous attempt so two are not polling at once.
   **Stop it by name, not by job number.** Each command runs in its own shell, so `kill %1`
   refers to nothing and silently does nothing, leaving the old attempt alive to collide
   with the new one. Match the process instead:

   **Mac and Linux:**

   ```
   pkill -f "gh auth login" || true
   ```

   **Windows** has no `pkill`:

   ```
   Get-Process gh -ErrorAction SilentlyContinue | Stop-Process -Force
   ```

   Then tell her the old code is dead and not to use it. A student holding two codes will
   try the wrong one, and it will look like the system is broken when it is only confused.

   `repo` is the one that matters - what they will be given access to later is private,
   and without that scope it will not work when it arrives. `read:org` and `gist` are the
   documented minimum alongside it; `workflow` saves a second sign-in later. Remember:
   after a home-folder install, `gh` is not on PATH, so call it by its full path.

   Tell them what is about to happen before it happens: *"A browser tab is opening. Sign
   in to your GitHub account, and approve it on your phone if it asks. Come back here
   when it says you're done."* Then wait. Do not run anything else while that tab is open.

   **Then run `gh auth setup-git`.** This is what lets their machine act as them on GitHub
   later, and it costs nothing now. Skipping it is a common cause of a later step failing
   right after a sign-in that plainly worked.

   **Then confirm which account they landed on, out loud.** Run `gh auth status`, read the
   username back, and ask them to confirm it:

   > "You're signed in as **their-username** - that's your own account, yes?"

   One short question, and for nearly everyone it is one word back and you carry on.

   It earns its place because the browser signs in as whichever account was already
   logged in there, and plenty of people have an old one they forgot about. A wrong or
   shared account sails through the sign-in looking perfect, and nothing later in this
   skill can catch it. If the answer is anything but a clean yes, sign out and start over -
   two minutes now against an unpickable mess later, and the pushback answers above apply.
2. **Two-factor codes**, whenever their phone asks.

### Step 4a - If they do not have a GitHub account yet

This is the most likely branch in the whole skill, and the one where a nervous person is
most likely to quietly give up. Treat it as a normal part of the path, not an exception.

**This account is hers.** She picks the password and she keeps it - she is the one typing
it, even if somebody is sitting with her helping. Say it once, plainly, while she is
choosing it, and do not labour the point.

**This is the one part where she types a lot, and you should say so up front.** Everything
else in this skill was you doing the work. Signing up is her typing an email, a password,
a username, and a code from her inbox. If you do not warn her, the sudden shift from
"I'll handle it" to "now type all this" feels like something went wrong:

> "This bit's all you, I'm afraid - it's your account, so it has to be your typing. Four
> boxes and a code from your email, about two minutes. I'll stay right here and tell you
> what each one wants."

Send her to it under a heading she cannot miss, `### Your turn: make your GitHub account`,
with the page as a link with words, [Open GitHub's sign-up page](https://github.com/signup),
never a bare or bold address. Then walk her through it one field at a time, at her pace.
Do not paste a list of all four steps at once.

**Never do any of this for her.** Do not open the page and fill it in, do not choose or
type her password, do not enter her email, and do not complete the puzzle. It is her
account and her credentials, and this is a hard line, not a preference.

What to tell her, in order, each one *before* she hits it:

- **Email.** Recommend the address she will still have in five years - a personal one, or
  her own business domain. A brokerage address stops working the day she changes
  brokerages, and this account outlives that. State it as a recommendation and take
  whatever she picks.
- **Password.** She makes it up, she keeps it. Say plainly, once and without drama:
  *"Don't type it here - I don't need it and I shouldn't see it."* A nervous person's
  instinct is to show you everything she is doing. If she pastes it into the chat anyway,
  do not repeat it back, do not store it, and tell her calmly to change it.
- **Username.** This is the one that matters later, because it is what goes on the form at
  the end and it is how her access gets set up. Recommend her name or her business name,
  something she would be happy to have seen. It is awkward to change afterwards. If she
  asks you to pick, pick one from her name and move on.
- **The email code.** GitHub sends a code to the address she just used. She switches to
  her inbox, gets it, comes back. Tell her it is coming *before* she goes looking, and
  tell her to check spam if it has not shown up in a minute. This is a common place to
  get lost, because leaving the page feels like abandoning the setup. It is not, and say
  so.
- **The puzzle.** GitHub may ask her to solve a small visual or audio puzzle to prove she
  is a person. **You cannot do this one and must not try.** Warn her it is coming so it
  does not read as a failure, tell her there is an audio option if the pictures are hard
  to make out, and tell her plainly that getting it wrong costs nothing - it just gives
  her another.
- **Two-factor.** GitHub will very likely ask her to set up a second security step, either
  straight away or shortly after. This needs her phone. **Ask about the phone BEFORE she
  types the first field, even though the step itself comes last** - "is your phone within
  reach?" costs one line, and it saves her being sent hunting for it mid-form with a
  half-finished signup on screen. If it is not with her, pause: nothing done so far is lost
  by waiting two minutes. Mention it again when the step actually arrives. If she is shown
  recovery codes, tell her to save them somewhere she will find again - that is her way
  back in if the phone is ever lost.

When the account exists, come straight back and run the sign-in. She is already signed in
to GitHub in her browser at that point, so the sign-in usually goes through in seconds.

**One thing to watch.** If she already had a different GitHub account logged in to that
browser, the sign-in may bind to the old one rather than the new. That is exactly what the
username confirmation at the end of the sign-in is for - read it back and make sure it is
the account she just created.

## Step 5 - Hand them their username and the page, and stop

The machine is primed. There is one thing left, and it is the thing that gets their
system to them: **their GitHub username has to reach us, so they can be given access.**
Without it nothing else can happen, so this is not a footnote at the end - it is the
point of the whole session.

Read the username back off `gh auth status` rather than asking them for it. They have
just confirmed it in Step 4, they may not remember it, and a typo here is what stalls
their access for days.

**Present it as two actions, not a paragraph with facts in it.** The username goes in
its own untagged fenced block so it has a copy button, and the page is a **labelled
link** - words she can read and click. The address is short and readable, so showing it
bare is fine too if she asks for it, and worth her bookmarking: it is the same link
every time and it is where her Module 2 button lives. Same rule as the sign-in code:
**never tag the block**, because a tagged block gets a Run button and this is a
username, not a command.

Send this shape:

````
You're all set - your computer's ready.

### Your turn: get your BOSS access

One last thing, and it's the important one, because it's what moves you on to
installing your actual BOSS operating system. It takes about a minute.

**Step 1 - copy your username.** There is a copy button on the right of this box:

```
their-username
```

**Step 2 -** [**Click here to get your BOSS access**](https://boss-setup.kristamashore.com/get-boss)

Two boxes. Paste your username into the GitHub username box, and in the other one
put the email you signed your contract with. Then press the button.
````

Then, as a separate message so it does not bury the two steps above:

> "Here's what happens when you press it:
>
> **It answers you there and then, on the page.** No waiting on an email for this part.
>
> **If something isn't right it says so, in plain words**, and it's almost always a typo
> in one of the two boxes. Fix it and press the button again. Nothing you can type there
> breaks anything.
>
> **Then one email, from GitHub.** Open it and click the green Accept invitation button.
> That is the whole job in there. People get everything else right and never open this
> one, and it is the commonest way the whole thing quietly stalls.
>
> **Then go back to that page.** There's a button on it straight to Module 2, which is
> where your system actually gets installed. Bookmark that page while you're there -
> it's the same link every time, so you can stop whenever you like and pick it up later.
> Today was only getting your computer ready for it."

Three rules for this message:

- **Give them the username. Do not ask for it.** They are being asked to put it into a
  form; your job is to make sure the thing that lands there is right, which is why it
  goes in a copyable block rather than in a sentence they have to retype.
- **Give the address as a clickable link and do not open it for them.** It is their page
  to fill in, in their own browser, with their own details. Never fill it in on their
  behalf and never enter anything of theirs into it.
- **Do not put a date on any of it.** You do not know when the GitHub invitation arrives.
  The sequence is true; the timing is a guess, and a guess here turns into a support
  question the moment it slips.
- **Say that the page may tell her something is wrong, before it does.** A student who
  is told "we could not match that email" with no warning assumes she has broken
  something and stops. Told in advance that it is almost always a typo and that she can
  just press the button again, she fixes it and carries on.
- **Name what the Module 2 button is for.** Without it, a student thinks today's session
  was the install and wonders why nothing is on her computer. Today was the machine
  being made ready; the system itself gets installed in Module 2, which that button
  opens, and she does it herself with everything written out.

Then stop. Do not go looking for their system, do not offer to install anything else, and
do not start another setup. If they ask what happens now, the honest answer is that the
page sets their access up as soon as they fill it in, and everything after that is
written out for them on the other side of it.

---

## If she asks

These are the questions that actually come up. Answer in a line or two and get back to
the work - do not read her the whole entry, and never volunteer these unprompted. If she
has not asked, she is not worrying about it.

**"What is GitHub? I've never heard of it."**
It is where her system will live and how it gets to her, the way a file-sharing account
works. She will barely touch it after today. Do not explain version control.

**"Can my husband and I just use one account?"**
One question back: is he installing this on his own machine too, or will you both work off
the one? **Both working off the one - fine, nothing to change.** Both installing their own
means an account each, or their backups overwrite each other. Step 4 has the rest.

**"Can I use the office one?"** / **"My brokerage gave me an account."**
No. It holds other people's things, she does not control it, and it stops being hers the
day she changes brokerages - with her system stuck behind it.

**"My son set one up for me years ago - can I use that?"**
Only if he no longer has the password. If he does, it is his account with her name on it.
Simplest fix is a fresh one, two minutes, and she owns it outright.

**"Should I use my work email or my personal one?"**
Whichever she will still have in five years. A brokerage address stops working the day she
changes brokerages, and this account outlives that. Recommend, then take what she picks.

**"Does this cost anything?"**
No. The tools are free, the account is free, she will not be asked for a card, and nothing
here signs her up for anything.

**"Is this safe? What can you see?"**
Everything installed goes in her own user folder, nothing touches her system settings, and
she approves each step. Her password is never typed here and never seen - not by this, not
by anyone. If she asks specifically what was installed, tell her plainly.

**"Why does it keep saying error?"**
That is normal and it is not her. It is the setup checking what is already there, and
finding something missing is how it knows what to install.

**"Do I have to do the two-factor thing?"**
GitHub requires it, so yes. It needs her phone. If her phone is not with her, pause and go
get it - nothing done so far is lost by waiting a couple of minutes.

**"I have an account but I can't remember the password."**
She resets it on GitHub in her browser, same as any other site. If the recovery email is
also gone, a fresh account is faster than fighting it.

**"Can I stop and come back later?"**
Yes, and nothing done is lost. She picks up by saying the same words again, and the setup
looks at the machine and carries on from wherever it got to.

**"I filled in the form - now what?"**
Two small things, both on the page in front of her. GitHub emails her an invitation and
she clicks the green Accept button in it; then she comes back to that same page and
presses the button to Module 2, which is where her system gets installed. That is the
end of her part today. **Do not put a date on the GitHub email** - you do not know when
it lands.

**"Do I need to leave my computer on, or keep this open?"**
No. She can close everything and shut down. Nothing is waiting on her machine.

**"Do I need to do anything else to get ready?"**
No. That is the whole point of today - the machine is ready, and the next part is written
out for her on the page she just filled in, whenever she wants to start it.

## If she leaves and comes back

She has a job. She will stop mid-way for a showing, a call, or the school run, and come
back an hour or a day later saying some version of *"I'm back, where were we?"*

**Never ask her what was already done.** She does not know, she should not have to know,
and asking is how a person who was doing fine starts to feel like they lost something.
Look at the machine and tell her:

- Are the tools there and do they run?
- Is she signed in, and as which account?
- Has she been given her username and the form?

Then give her the state in three lines, marking what is done and what is left, and say
plainly how long the rest takes. Lead with what is finished, because the part she is most
likely to dread - the long install - is usually the part already behind her.

Nothing done is ever lost by stopping. Say so.

## When something unexpected happens

Pick the safest option and keep going. Say one line about what you did. Do not stop to
hand them a technical decision they have no way to settle.

Safest means, in order: destroy nothing, touch none of their own files, prefer what can
be undone, prefer what needs no password, and prefer doing nothing over guessing at
something permanent.

The exception is anything irreversible or outside this machine - deleting something of
theirs, sending anything to another person, or spending money. Those stop and ask, every
time, in plain words.

## Never

- Never tell them to open a terminal, paste a command, or create a folder by hand.
- Never ask for their computer password, and never take a path that needs one.
- Never name an exact button in the approval box.
- Never write `Bash(*)` into their settings.
- Never overwrite an existing settings file instead of merging into it.
- Never give out an email address for support, and never suggest emailing anyone.
- Never create a GitHub account for them, type their password or email into a signup
  form, or complete a human-verification puzzle on their behalf.
- Never let two separate setups back up to one account, and never let through an account
  somebody outside the business can open. Ask twice. (Two people working off ONE setup on
  one account is correct - do not send them off to make a second account they do not need.)
- Never take a backup over a backup that already exists.
- Never go looking for their operating system, check whether they can reach it, download
  it, name a folder for it, or say where it lives. They have no access to it yet, by
  design, and a failed check reads to them as their own mistake.
- Never ask what their business is called in order to name a folder or a system. Nothing
  here needs it. (Suggesting it as a shape for their own GitHub username is fine - that is
  theirs, and they volunteer it or they don't.)
- Never put a date on when their system arrives.
- Never fill in the form for them, or enter any of their details into it.
- Never continue past Step 5 into work that belongs to their system's own setup.
