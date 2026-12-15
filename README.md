# Agent Office

**See and drive all your parallel Claude Code sessions at a glance — as a living pixel-art office.**

![Agent Office — the pixel office scene](assets/screenshot.png)

Agent Office is a desktop app for Windows and macOS that turns your running Claude Code
sessions into little robots at desks in a pixel-art office. See what every agent is
doing, get pulled in the moment one needs approval, and spawn, answer, or jump
to any session without hunting through terminal tabs.

It rides your existing Claude subscription — sessions run through the real
`claude` CLI you're already signed in to. **No API keys, no per-token billing.**

## Download

**[⬇ Download the latest release](https://github.com/evanx9/agent-office-release/releases/latest)**

- **Installer (recommended):** `agent-office-<version>-setup.exe` (per-user,
  one click, no admin). It starts in under a second (0.3–0.9 s to app-ready on
  1.7.3 and 1.8.0), and it is the only build that tells you when an update is
  out.
- **Portable:** `agent-office-<version>-portable.exe` runs without installing,
  but it unpacks itself on every launch (several seconds, more with antivirus
  scanning), and it never checks for updates, so you re-download it by hand.

Builds are code-signed (publisher **Evan Wee**). As a new publisher, Windows
SmartScreen may still show a "More info → Run anyway" prompt on early downloads
until reputation builds — this is expected and goes away over time.

### macOS

There is no download for the Mac. Install from npm in a terminal, then start it:

```sh
npm i -g @evanx9/agent-office
agent-office
```

You need Node.js 18 or later and Claude Code, installed and signed in. The
first start downloads Electron once (about 100 MB). macOS shows no Gatekeeper
prompt, because files npm installs carry no quarantine flag. The app tells you
when an update is out; on a Homebrew Node, **update now** reinstalls it and
restarts the app. Details: [the npm page](https://www.npmjs.com/package/@evanx9/agent-office).

The Dock, menu bar and Cmd-Tab show **Agent Office**, with its own icon. Keep
in Dock and Open at Login work, and the pinned icon survives updates.

## Watch the office come alive

Agent Office isn't a dashboard of rows and percentages. Every session is a
robot with a desk, and what Claude is actually doing shows up as something
you can watch. You can read the room from across your monitor, and the small
stuff makes it fun to leave open.

### A session calls in helpers

![A lead robot builds helper robots that walk to their own desks](assets/spawn-subagents.gif)

When Claude hands work to subagents, a fabricator next to the desk builds
each helper robot, and they walk over to a bench of mini desks. Each helper
wears a small copy of its lead's hat, so you can see whose helpers are whose.
Hover one to see the job it was given. When it's done it walks the result
back to the lead's in-tray and powers down.

### Helpers sharing a file

![Two helper robots working on the same file at a shared table](assets/same-file.gif)

Two helpers editing the same file meet at a shared table in the team's room.
That's teamwork and it's drawn in calm teal. When two separate *sessions*
touch the same file (even from different git worktrees), it's a clash
instead: both desks are flagged in gold and you get one notification, before
it turns into a merge conflict.

### Sessions passing notes

![A paper airplane flies from one room to another](assets/messages.gif)

When one session messages another, even in a different repo, a paper
airplane flies from the sender's room to the receiver's. The landing bubble
says who it's from, and the two robots trade a line ("airmail!" / "nice
landing").

### One whiteboard, many streams

![A whiteboard fills with tasks that move from to-do to done](assets/whiteboard.gif)

A session with a task list gets a whiteboard beside its desk. Items move from
to-do to doing to done as the work happens, so you can follow several streams
of work at once without opening a terminal. When the list is finished the room tidies up
a few minutes later.

### Office chatter, with a dish on the roof

![Robots chat in speech bubbles; a satellite dish sits on the roof](assets/chatter-remote.gif)

Now and then a robot says what it's up to: "grep grep grep" while
searching, "fingers crossed" while tests run, "brb, coffee" during a
compaction. Leads and helpers talk to each other ("a job for you!" /
"ooh, a job!"). The lines are built into the app, so chatter costs no tokens,
and it never covers a robot that needs you. Driving a session from claude.ai
or your phone with `/remote-control`? Its room gets a satellite dish on the
roof.

### And the little things

- **A cat on the floor.** The office cat wanders between desks while
  anyone's working, and curls up for a nap when everyone's idle.
- **Day and night.** The clock in the corner shows a sunrise, sun, sunset or
  moon, and the desk lamps come on in the evening.
- **Seasonal visitors.** Mascots drop by with greetings on New Year's,
  Easter, Halloween and Christmas. April Fools brings a swarm of Claude
  Buddies.
- **Celebrations and treats.** A robot celebrates when it finishes a job.
  Give it a treat with a note, and the note can be saved to the project's
  `CLAUDE.md` so the praise sticks.
- **Hard-to-miss signals.** A robot that needs your approval says so over
  its desk. A session going in circles shows `?! stuck`. A background command
  still running leaves a small blinking terminal on the desk.

## Meet the crew

![The robot wardrobe: every hat and accessory](assets/wardrobe.gif)

Every session gets its own robot, with an accent colour and one item from the
wardrobe: party hat, antenna, halo, pointy ears, top hat, headphones, hard hat,
cowboy hat, flat-top, ponytail, propeller beanie (it spins), a crown, a wizard
hat, a chef's hat, a top hat with a monocle, sunglasses, a motorcycle helmet,
a big twirly moustache, or nothing at all. The look comes from the session,
so a robot keeps it for as long as the session lives, including across app
restarts.

![Seasonal costumes for seven holidays](assets/seasonal.gif)

**Dressed for the season.** Around seven holidays (Valentine's, St
Patrick's, Easter, Halloween, December, Lunar New Year and Diwali) about half
the robots put on a costume instead of their everyday hat: a pumpkin head, a
Santa hat, bunny ears, a dragon mask and more. Each costume appears at most
once in the office at a time, and a robot keeps its costume for the whole
session.

![Rare robots: the rainbow robot, the human and the Cat Agent](assets/rare.gif)

**Rare robots.** About one robot in twenty comes out **rainbow**, and about
one in thirty is a **Cat Agent**: a cat at the keyboard, too dignified for
hats. They talk like it, too: "hmm… teal? magenta?", "a box! I love boxes".

**And one in twenty-five isn't a robot at all.** A **human** office worker
sits among them, quietly baffled ("wait, are you all robots?", "is it 5pm
yet?"). Its helpers are interns who beam in on a teleporter, name-tag
stickers and all. Start a session and see who turns up.

![Model badges: Fable, Opus, Sonnet and Haiku](assets/badges.gif)

**A badge for each model** sits on the robot's chest: a "v" for Fable, two
bars for Opus, a white middle bar for Sonnet and a dot for Haiku.

![Helper robots wear a mini copy of their lead's hat](assets/helpers.gif)

Helpers wear a mini copy of their lead's hat, and the badge of the model they
run on, which can differ from their lead's.

## New in 1.9.3

- **The approval prompt names the right command.** When a command had failed
  earlier in the turn, the prompt could show that one instead of the command
  waiting for you.
- **Windows: an old toast can't answer a new prompt.** Approve and Deny on a
  notification only answer the prompt they were shown for. A click on an older
  one just opens the session.
- **A laptop that slept no longer marks a session stuck.** Time spent asleep
  doesn't count.
- **Agent Office no longer types `/model` into your sessions**, so it can't
  undo a model switch you made yourself.
- **One-time Claude Code notices are left for you to answer.** The first prompt
  you give a new session waits until the session is ready.
- **See which sessions run an older Claude Code.** After `claude update`,
  sessions that are still on the old version say so.

## New in 1.9.2

- **A session stays yours after `/clear`.** It keeps its terminal, name and
  done-criteria. Before, the app lost its connection to the session and you
  could not reply to it, rename it or kill it.
- **Links in the terminal pane open in your browser.**

## New in 1.9.1

- **Mac users: update now.** In 1.9.0 installed from npm, starting a session
  from the app failed with "terminal host stopped". 1.9.1 fixes that. Update
  from the banner, or run `npm i -g @evanx9/agent-office@latest`.
- **A proper Mac app.** The Dock, menu bar and Cmd-Tab say Agent Office, the
  About box shows the app's version, and Keep in Dock and Open at Login work.
- **Take over a Terminal session.** A `claude` you started in Terminal can be
  adopted into the app and carry on in the same conversation, and "Focus
  terminal window" brings Terminal to the front on the right tab. The first
  time, macOS may ask to let Agent Office control Terminal.
- **Closing the terminal you started `agent-office` from quits cleanly**, like
  Cmd-Q.
- **Windows:** "Focus terminal window" says why when it can't, and a small
  quota-forecast fix on a brand-new profile.

## New in 1.9.0

- **Agent Office runs on macOS.** 1.9.0 is the first release with a Mac
  version. It installs from npm (`npm i -g @evanx9/agent-office`) and updates
  itself from the app's banner.
- **Windows:** one small fix to the quota forecast's status-line command, with
  no visible change.

## New in 1.8.1

- **A safer hook server.** Agent Office now refuses hook messages that don't
  come from the sessions it launched, including anything a web page sends.
  Before, a page open in your browser could make a session's robot look busy,
  idle or waiting for you.
- **The installer is the recommended download**: it starts fast and tells you
  when an update is out.

## New in 1.8.0

- **Give a worker its own worktree.** When the folder is a git repo, the spawn
  dialog can start the session in a fresh git worktree on its own branch, so
  parallel workers stop sharing one checkout. Unmerged work is never deleted.
- **Rooms group by repo:** worktrees and subfolders of one repo share a room.
- **Done-criteria on the whiteboard.** Pin a few lines saying what "done"
  means for a session; they show as a DONE WHEN checklist, and "check against
  done" asks the session to check its own work against them.
- **A changes tab** beside the terminal lists the files a worker edited and
  shows what changed in each, with a label when another session edited the
  same file.
- **No more orphaned sessions after a crash.** If Agent Office is
  force-closed, the Claude sessions it was hosting now end with it instead of
  running on unseen. A normal quit is faster too.
- A first prompt is no longer left unsent when Claude Code is slow to start,
  and long first prompts arrive in full.

## New in 1.7.3

- **Long replies arrive whole again.** On Claude Code 2.1.311, a long reply
  typed into the quick-reply box reached Claude as only its last 160
  characters. Replies longer than that are now sent as a paste, which arrives
  in full.
- **Paper airplanes you can see:** white paper with a drop shadow, flying above
  everything, and a little slower.
- Signing in to Claude Code no longer makes a session read as waiting for you.

## New in 1.7.2

- **A human joins the office.** About one session in twenty-five is a human
  office worker, with its own lines and interns who beam in on a teleporter.
- **Rarer rare robots:** rainbow 5%, Cat Agent 3%. A few sessions change look.
- **The Cat Agent has much more to say**, and says it more often.
- **Diwali** has a sparkler.

## New in 1.7.1

- **Finished helpers walk back and leave again.** On Claude Code 2.1.285 and
  later, a helper of a session in auto mode (the default) stayed seated after
  handing back its report, and vanished about 15 minutes later without
  walking back. It now walks back the moment its report arrives.
- **Checked on Claude Code 2.1.302.**

## New in 1.7.0

- **Weather in detail:** flurries to heavy snow, light to heavy rain,
  freezing rain, blizzards and hail. Settings names the weather.
- **Six new hats:** wizard, chef, top hat with monocle, sunglasses,
  motorcycle helmet and a big twirly moustache.
- **A badge for each model** on the robot's chest.
- **Seasonal costumes** for seven holidays, starting with Halloween
  (Oct 17-31): about half the robots dress up, one of each costume at a time.

## New in 1.6.3

- **Finished helpers no longer show as busy after a restart** on Claude Code
  2.1.300 and later.
- **The performance review counts your prompts again**, so it finds the
  sessions you actually worked in.

## New in 1.6.2

- **A safer kill.** Killing a session while it asks for permission now
  refuses the command instead of running it. Please update if you are on
  1.6.1 or earlier.
- **"Usage limit reset" no longer shows as waiting for you**, since Claude
  carries on by itself.

## New in 1.6.1

- **A steadier terminal.** Resizing the window, dragging the divider or
  maximising no longer repeats or loses lines in the terminal's history,
  whether the session is idle, an answer is arriving, or Claude is running a
  tool.
- **Banners stay out of the way.** Update and error banners lie over the
  office scene and no longer change the terminal's size.
- **The office scene keeps to its own area** when the terminal takes most of
  the window.

## New in 1.6.0

- **Queued messages on the desk.** Messages you type while a session is busy
  show as small notes by its desk lamp until the turn picks them up.
- **"Recap waiting" note.** When Claude Code has written a "while you were
  away" recap, a sticky note appears on that desk's monitor.
- **Helpers show their model.** Hover a helper robot to see which model it
  runs on.
- **Local weather, if you want it.** Turn it on in Settings and type a city,
  and the office shows clouds, rain, snow, fog or wind. It is off by default,
  and nothing is sent until you turn it on.
- **Steadier terminal.** Resizing the window while Claude is writing no
  longer leaves repeated lines, and clicking a session while it starts keeps
  the terminal on it.

## New in 1.5.4

- **Rooms stay apart too.** Drag a robot into another room and it stops at
  that room's edge, so the room outlines never overlap. The rooms after it
  move along to make space.

## New in 1.5.3

- **Robots never overlap.** Drop a robot onto another and it moves to the
  nearest free spot, with its helpers and whiteboard. The rest of the room
  makes way, in every room and at any window size.

## New in 1.5.2

- **Safer approvals for helpers' commands.** When a session's helper asks
  permission to run a command, the approval card now shows which one it is,
  and a risky command (deleting files, a force push) needs the usual two
  clicks. If the office can't tell which command a prompt is for, it plays
  safe.

## New in 1.5.1

- **Auto by default, "ask" when you want it.** Claude Code now starts new
  sessions in auto mode, so the spawn dialog starts on **auto (default)**.
  Pick **ask** and the session asks before it runs a command. Checked against
  Claude Code 2.1.284.

## New in 1.5.0

- **See what's still running.** A session can finish its turn while helpers
  or a background command keep working, and pick up again by itself when they
  are done. An idle robot now says so, for example **"idle · 2 helpers
  running"**. If it asks for your input while a background command still
  runs, you'll see **"waiting for your input · 1 shell running"**, so you can
  tell a pause from a real question.
- **Rare robots have their own lines.** Rainbow robots and Cat Agents mix in
  lines of their own about one time in three. A rainbow robot's helpers join
  in.
- **Drag a robot, its team comes along.** Moving a robot to a new spot takes
  its helpers, the machine that builds them and its whiteboard with it.

## New in 1.4.0

- **Your robot stays your robot.** When you start a session from the app, the
  robot that walks in (hat, colour, and a rare rainbow or Cat Agent) is the
  one you keep. Before, it could turn into a different robot once the session
  finished loading. It also keeps that look after you restart the app.
- **Pixel art only.** The ASCII office is gone, along with the look switch in
  Settings. If you had it selected, the app opens in pixel art and keeps the
  rest of your settings. Every robot keeps the hat and colour it had before.

## New in 1.3.1

- **Drag the approval card.** The card that opens under a waiting session's
  desk can be dragged by its title bar, and it stops at the edge of the office
  so it can't get lost off-screen.
- **Long speech bubbles wrap.** A long line, like a message from another
  session, wraps to fit its room instead of running off the screen.
- **Small fixes.** The scroll bar no longer cuts into the clock, and the
  lead's ponytail hangs to the less crowded side of the desk.

## New in 1.3

- **Office chatter.** Now and then a worker says something about what it's
  doing in a speech bubble ("fingers crossed" while tests run, "brb, coffee"
  during a compaction), and helper robots answer their lead. It's occasional,
  never covers a "need you!", and costs no tokens: the lines are built in.
  Settings → office → **office chatter** → **off** silences it.
- **A bigger wardrobe.** New hats, from a hard hat and a cowboy hat to a crown
  and a propeller beanie whose propeller spins. Helper robots wear a mini copy
  of their lead's hat, so you can tell whose helpers are whose, and headphones
  give off the odd music note.
- **Rare robots.** About one worker in ten is a rainbow robot, and one in
  twenty is a Cat Agent: a cat at the keyboard, too dignified for hats.
- **And more.** The desk is longer, so the night lamp stands on it, and
  Settings is split into office, sessions and data tabs.
- **The ASCII office is deprecated.** New looks come to the pixel office only.
  (It was removed in 1.4.0.)

## New in 1.2

- **Paper airplanes between sessions.** When one session messages another,
  even in a different repo, a paper airplane flies from the sender's room to
  the receiver's, and the landing bubble says who it's from.
- **Rooms tidy up after themselves.** A room widens for helper robots and task
  boards, and now gives the space back: a minute after the last helper leaves,
  and five minutes after a task list is finished, so you have time to read it.
- **A pixel-art clock.** The top-right clock is drawn in the pixel font, with a
  sunrise, sun, sunset or moon for the time of day.

## New in 1.1

- **See background work.** When Claude starts a command in the background (a
  dev server, a long build), a small terminal with a blinking cursor sits by
  that desk until it finishes, so a session that looks idle but isn't is easy
  to spot.
- **A satellite dish for Remote Control.** Driving a session from claude.ai or
  your phone with `/remote-control`? Its room gets a dish on the roof. Hover it
  to see which session.
- **Permission mode for every session.** The ticker now shows `auto`,
  `acceptEdits`, `plan` or `default` for sessions you started in your own
  terminal too, which explains a session that ran something without asking.
- **Know what each helper is doing.** Hovering a subagent robot shows the task
  it was given, not just its type.

## New in 1.0

- **A new pixel-art look.** Phosphor-lit robots in labelled rooms, and a
  system theme that follows your Windows accent colour. (The original ASCII
  office stayed available as a setting until 1.4.0.)
- **Watch teams work.** Subagents appear as small copies of their session's
  robot and walk their results back. Sessions with a task list get a
  whiteboard.
- **Catch file clashes.** Two sessions editing the same file, even from
  different git worktrees, get flagged on both desks with one notification.
- **Spot stuck sessions.** A session re-running a failing command or going in
  circles is marked `?! stuck`, and clears as soon as it moves again.
- **Know what it costs.** A fleet total in the ticker (tokens/hour and
  API-equivalent $/hour), today / yesterday / last 7 days, and on Pro/Max a
  forecast of when your 5-hour window runs out.

## What it does

- **Never miss an approval.** A session waiting on you surfaces a quick-reply
  right in the scene — approve, deny, or type a response, with a guard on
  destructive commands. Drag it aside if it's in the way.
- **See every session at once.** Each Claude Code session becomes a worker;
  agents on the same repo share a labeled room. Watch them think, read, edit,
  run commands, or wait.
- **Read the room at a glance.** Context-window pressure, subagent fan-out
  (minions!), idle vs. busy, and completion celebrations — all visible without
  opening a single terminal.
- **A calm one-line ticker.** Every session in a strip under the office, the
  ones that need you first. It stays still until something changes; select a
  worker to see its model, context, tokens and elapsed time.
- **Drive from one window.** Spawn new sessions (folder, model, permission
  mode), jump into an embedded terminal with full history, rename workers, and
  kill sessions.
- **Reward good work.** Give a worker a "treat" — optionally saving the note to
  the project's CLAUDE.md so praise becomes a durable preference.
- **Made to delight.** An office that feels alive: an ambient cat, day-night
  ambience, seasonal visitors, themes, and CRT scanlines if you want them.

## Free

Agent Office is **free** — watching and driving (spawning, replying, adopting,
reviews) alike. No licence key, account or sign-up.

## Requirements

- **Windows 10 (1809 / build 17763) or Windows 11, 64-bit**, or **macOS** (Apple
  silicon or Intel) with **Node.js 18 or later**, installed through npm (see
  [macOS](#macos) above).
- **[Claude Code](https://claude.com/claude-code) installed and signed in**, with
  `claude` on your `PATH`. Agent Office is a dashboard *over* your existing
  sessions — it never touches the Anthropic API.
- *Optional, Windows:* [PowerShell 7](https://learn.microsoft.com/powershell/)
  for a nicer embedded terminal (falls back to the Windows PowerShell you already
  have). On macOS the embedded terminal uses your login shell.

---

*Agent Office is a desktop app for Windows and macOS in the spirit of Claude
Code's "Claude Buddy" easter egg. Windows binaries are published here, and the
macOS build on [npm](https://www.npmjs.com/package/@evanx9/agent-office); the
source is maintained privately.*
