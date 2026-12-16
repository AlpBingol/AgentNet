# AgentNet user manual

AgentNet runs and coordinates many Claude Code agents. A **daemon** on your machine starts, watches and connects the
agents; the **app** (a desktop window or a browser tab) is its window. Agents keep working when you close the app.

Usage comes from your own accounts. Only the models in a Claude subscription are known to work; everything else is
experimental. Problems? Use the **Feedback** button.

## 1. Basics

| Term | Meaning |
|---|---|
| **Net** | Your own AgentNet: its agents, tasks, mail, projects and settings. |
| **Agent** | A Claude Code session AgentNet started, with its own terminal, git branch and report. |
| **Project** | A git repo you work on. Agents branch from it. |
| **Task** | An item on the Task List; running it starts an agent. |

Every agent works in its own git **worktree** and **branch** (`agent/<id>`), so your checkout is never touched. It runs
inside a **jail** (a sandbox that sees only its worktree). The first time you open the app a **welcome tutorial** runs;
reopen it any time from the **?** menu. **Ctrl+K** opens the command palette (new agent, new terminal, pages, agents).

The top bar has the sidebar toggle, the usage meters, **Reload** (⟳), **Feedback**, the **Approvals** bell 🔔 and the
**?** help menu.

## 2. Agents

**New agent** asks for a project folder (or none), the task text, a name, the model and the effort. Pick a model your
subscription includes. If you added other providers (chapter 6), the dialog also has a **Provider** picker and, when
fallback is on, **Fall back to other providers when usage runs out** and **Stop at**. Agents appear in the sidebar with their state: queued, running, needs approval, done and so on.
Open one to:

- watch its **terminal**, and **take over** to type into it directly. To copy from a terminal, select the text and
  press **Ctrl+Shift+C** (or Ctrl+C, Ctrl+Insert, or right-click on the selection); Ctrl+C without a selection still
  stops the program;
- send it a message, or **interrupt** it (stops the current turn);
- read its **report** (what it did, the commits, every file it touched, and what is left for you);
- see which **provider** it runs on, where it stands in the fallback list and which providers it has switched between;
  **Switch provider now** hands it over to the next provider of its list (it saves with hand-over notes first);
- relaunch a finished or stopped agent where its session left off.

Normally every agent is jailed. When you start an individual agent you may choose to run it **without the jail**; a
confirmation appears, the agent shows an UNJAILED badge, and the choice does not carry over to its helpers or to a
relaunch. **Settings → Agents → Run every agent without the jail** turns the jail off for all agents on this machine
(after an *Are you sure?* dialog; off by default). Agents started on a machine through a link always stay jailed.

On a home Net (chapter 9) the New agent dialog also has **Machine** and **Project** pickers, so you can start an agent
on another machine (`agentnet start --on <machine>`).

**Grid** (the grid icon next to the agents) shows all live agents side by side; finished agents stay as their report
until you close them. **History** lists closed agents and their reports. **New terminal** opens a plain shell in the app.

### Chat

**Chat** (top of the sidebar) is a regular chat with Claude, inside AgentNet. **＋ New chat**, pick a model and effort
if you like, and write. Replies show as formatted text with highlighted code (Copy on every block); the agent's tool
calls show as small cards you can open. It can use your Chrome through Claude in Chrome (in its own tab; screenshots
show in the chat), and it makes **artifacts**: web pages, demos, SVG drawings, documents and code files, listed in the
Artifacts panel on the right (◨). Pages and SVGs run there as a live preview, sealed off from AgentNet; **Code** shows
the source. **Download** (in the artifact viewer) saves any artifact as a file, including images and files too big
to preview. The composer has the same three modes as an agent: **Queue** (default), **/btw** and **Interrupt**.
**■ Stop** puts a chat to sleep; your next message wakes it with the whole conversation. ⌨ opens the chat's agent with
its terminal. Each chat runs as an agent in its own folder on this machine, jailed like any other, and counts toward
your limits and usage. The CLI has `agentnet chats` and `agentnet chat …`.

### Summoning and the chain of command

An agent can **summon** helpers for parts of its task. Each helper answers to the agent that summoned it, works on its
own branch, and is merged into its summoner's branch. Limits (depth, helpers per tree) are in Settings. You can step in
anywhere: message, interrupt or stop any agent. Agents can also message each other.

### Approvals

When an agent asks for something only you may allow, the 🔔 shows it. Click it to approve or deny.

Agents may also put things on your **to-do list** ("For you" at the top of their report): actions outside AgentNet
(a command to run, a secret to set) and **decisions**. Tick an action off when you've done it. A decision shows its
choices as buttons, plus a box to write your own answer; answering checks it off and tells the agent: at once while it
runs, or by relaunching it with your answer once it has finished (untick *relaunch* to answer several decisions first
and send them together). Agents keep their own items current: they reword, check off or withdraw items that no longer
apply, and an item closed by someone other than you shows who did it. From the command line: `agentnet human-tasks
<agent>` and `agentnet answer <agent> <item> <answer>`.

## 3. Task List, Schedules and scratch pads

**Task List** is your work queue. Each task has a title, details, project, priority, model, effort and (if you added
providers) a provider and its fallback options, and either
**Auto** (starts as soon as there is room) or **Manual** (waits for Run). Drag to reorder. A task can be paused (its
agent stops, the branch and session are kept), resumed, stopped, edited while waiting, and removed (it stays in
History and can be re-added). The same list shows as a **kanban board** in its own window (**Task tracking** in the sidebar): drag a card to
another lane to run, queue, resume, restart or cancel it. **Queue a task after another:** drop a task that hasn't
started onto another task's card, and it starts by itself once that task is done (**Unqueue** or the card's ✕ drops
the wait).
The default model, effort and provider for task runs (**Task runs: model / effort / provider**) are in Settings and on
the Task List.

**Folders** structure a project's tasks. Pick a project on the Task List: the tree on the left shows its Task List and
one list per scratch pad, each with its folders. **+** makes a folder (folders can go inside folders), ✎ renames, ×
deletes (its tasks move up a level, nothing is lost). Drag a task onto a folder to file it there, or pick a folder in
the task's editor; picking a folder shows its tasks, and new tasks go into it. The kanban board has a folder pick too.

**Schedules** create tasks on a timer: a cron expression or a single time, in a time zone you choose, with a choice of
what happens if the machine was off at that time (run once, or skip).

**Scratch pad** is a live document for ideas. Each pad has an agent you can switch on: it asks questions, comments,
sorts ideas into topics, and can turn ideas into tasks on the Task List (the pad's **Execute** switch decides whether
those start by themselves). You set what the pad agent may do. Pads have collapsible replies, and blocks can be
retracted to one line. **💬 Chat** in a pad's header opens a chat with the pad's agent beside the document: messages are
queued while it works (the default), **/btw** asks a side question without disturbing it, and **Interrupt** stops its
current turn first. The Chat works wherever in your Net the pad's agent runs.

## 4. Projects and merging

**Projects** lists your repos. Add a folder (a plain folder is turned into a git repo, with a first commit so agents
have something to branch from), or close a project: it leaves the list and nothing on disk changes. For each project:

- the **base branch** new agents start from;
- **Merge automatically**: when a root agent finishes, its branch is merged; if there are conflicts, a merger agent
  resolves them. Off: merge each branch yourself with one click;
- **Git actions**: status, `pull` (fast-forward only) and `push` of the current branch, and a **merger** agent that
  merges all unmerged agent branches into the base;
- **Beads**: an optional task tracker agents use to leave notes for each other and for later agents;
- **This machine only**: keeps the project's code and Beads on this machine (see chapter 9).

## 5. Mail and file reservations

Agents talk through **Agent Mail**: threads, replies, reading receipts. The **Mail** page shows the threads, lets you
mail an agent, and shows the health of the mailbox. Before editing files, agents **reserve** them; the Mail page
lists the reservations and flags clashes. **Leases** are stricter reservations (one holder at a time, with a number that
only goes up) for things like a port or a test database.

## 6. Usage, wind-down and limits

The top bar meters show your Claude usage windows. When usage nears its limit, AgentNet starts a **wind-down**:
agents estimate the work left; small tasks finish, the rest save their work and are **resumed automatically** when the
window resets. You can wind down now, let one agent keep working, or end the wind-down (also in the command palette).

**Settings** holds:

- **Limits**: active agents, helpers per tree, depth, and the wind-down thresholds;
- **Agents**: default model, effort, work strategy (fast, balanced, efficient: how agents decide to split work), and
  switches for **Claude in Chrome** (agents drive your Chrome in their own tab group) and for the MCP servers from
  your own Claude Code;
- **Shared tools**: skills and MCP servers one agent shares with all later agents. A new MCP server waits for your
  approval;
- **Connect Claude Code**: gives your own Claude Code an MCP server to list, start, message, interrupt and stop agents.
  Switching it off revokes its token;
- **Privacy**: AgentNet sends no telemetry;
- **Themes** and sounds: pick a look for the app (your choice is also kept by AgentNet itself, so it survives a new
  browser, a new port or cleared browser data);
- **Providers**: see below.

### Providers

Claude subscription models work out of the box. You can add other providers yourself; none is bundled and they are
experimental. **Add** one in Settings → Providers from a ready recipe: Amazon Bedrock, Google Vertex, Microsoft Foundry,
an Anthropic-compatible gateway, the **Anthropic API** (the same Claude models, billed per use to your own API key),
**OpenAI** or **OpenRouter** (other companies' models, run in OpenCode, an open-source coding agent), or a local model
server (LM Studio, also through OpenCode). Choose which provider new agents use there too; for Bedrock the page can run
the AWS sign-in and show the device link and code. Models that aren't Claude run without Claude-only features (/btw,
ask_agent, Claude in Chrome), and your code and prompts go to that company under your account. OpenAI and OpenRouter install OpenCode with `npm` when you
add them, so they need Node.js 18 or newer; then fill in your API key and a default model (it must support tool calls).

Each provider's models appear in every model list with the provider in brackets, for example "Sonnet 5.5 (AWS
Bedrock)"; picking one also picks the provider, and the provider picker next to model and effort follows. In
Settings → Providers you set what Fable, Opus, Sonnet and Haiku run at a provider (Fable needs a model ID on Bedrock,
Vertex and Foundry), list the models the provider offers (Bedrock, gateways) and tick the ones the lists should show.

**Fallback when usage runs out:** under Settings → Providers → Fallback, tick **Allow fallback** and list the providers
in order: the **1st choice** is where new agents and tasks start (the Claude Code sign-in, or any provider you added),
the next ones are used when it runs out. A provider runs out when the Claude sign-in's 5-hour or 7-day usage reaches
the wind-down threshold, when it answers with a rate-limit or billing error, or when you mark it out. Then:

- **Only new tasks move to the fallback**: new agents start on the next provider of the list; running ones go on
  (or wind down, on the Claude sign-in);
- **Also switch running tasks**: running agents also save with hand-over notes and continue on the next provider, in a
  fresh session.

Under **Mark out of usage** you can mark a provider out for some hours (empty = until you clear it); the list there
shows which providers are out, why and until when. A task's details have **Fall back to other providers when usage runs
out** (on by default when fallback is allowed) and **Stop at** (the last provider of the list it may use; the end of the list by default). A running
agent can also be handed over by hand with **Switch provider now** on its page. Agents that run on a provider other than
the Claude sign-in aren't wound down by Claude usage at all.

**Signing in to Claude again:** the Claude Code sign-in card in Settings → Providers shows whether you are signed in
and has **Sign in again** (or **Sign in to Claude**). It runs Claude's own sign-in on the machine that runs AgentNet;
a browser opens there, or you open the link it shows from any browser and paste back the code. New agents use the new
sign-in at once, and running ones pick it up by themselves. When an agent stops because your Claude sign-in expired,
a banner says so and offers **Sign in again**; once you are signed in, **Continue** lets the stopped agents go on. On a
headless machine: `agentnet providers claude login` (and `agentnet providers claude code <code>`).

## 7. Updates, feedback and shutdown

- **Update**: a button appears when a newer signed release exists. It verifies, installs and restarts; agents are
  asked to save first. If the new release does not start, the previous one comes back.
- **Feedback** sends a bug report or request only when you press send. Leave secrets and other people's personal data
  out of reports.
- The daemon runs as a user service. Stopping it saves running agents first and they are resumed when it starts again;
  agents that were in the middle of a turn get a prompt to continue instead of coming back idle.
- **If the daemon crashes**, it restarts by itself and a banner says when and why. The agents it left are resumed
  automatically (Settings → Limits turns this off; after three crashes within six hours it waits for you), or with
  **Resume** in the banner. AgentNet also watches its own memory and restarts cleanly, with your agents resumed, before
  it runs out.
- A remote shutdown switch exists for serious problems with a release; see the End-User Licence Agreement.

## 8. Command line

Everything in the app is also available with `agentnet` (useful over SSH and in scripts), on desktop and headless
installs alike.

- **`agentnet` on its own opens the console:** a live, full-screen view in the terminal with three lists: *Agents*
  (as a tree), *Needs you* (requests, permission prompts, things agents asked you to do) and *To-dos*. Move with the
  arrow keys, press Enter to open an agent's live terminal (Ctrl-] comes back), `s` to message it, `n` for a new agent
  or to-do, `a`/`d` to approve or deny, `:` to type any `agentnet` command, `?` for all keys, `q` to quit.
- **`agentnet help`** shows the few commands most people need; `agentnet help todo` (any command or area) shows just
  that part, and `agentnet help all` everything. A mistyped command suggests the right one.
- **Tab-completion:** run `agentnet completion install` once, then open a new terminal. Tab completes commands,
  subcommands and agent names.
- `agentnet start` and `agentnet todo add` without arguments ask for what they need.
- Add `--json` to any command for raw output (scripts).
- Providers are named by the id `agentnet providers` lists; `claude-signin` is Claude Code's own sign-in.

```bash
agentnet                                      # the console
agentnet status                               # who is working, what needs you
agentnet projects add ~/code/app --init
agentnet todo add "Fix the flaky test" --project app --auto --priority high
agentnet schedule add nightly --cron '0 2 * * *' --title "Dependency audit" --project app
agentnet providers                            # what is configured, and who is out of usage
agentnet providers fallback on --mode switch --chain anthropic-api,openrouter
agentnet providers out claude-signin --hours 3   # treat the Claude sign-in as out of usage for 3 hours
agentnet providers ok claude-signin           # clear it again (providers limits lists who is out)
agentnet providers claude login               # sign in to Claude again on this machine
agentnet providers models bedrock             # every model a provider offers; providers show|hide ticks them
agentnet providers map bedrock fable=<model id>   # what fable/opus/sonnet/haiku run at that provider
agentnet start ~/code/app "Tidy the README" --provider openrouter --fallback off   # one provider, no fallback
agentnet todo add "Write the docs" --provider anthropic-api --max-fallback 1
agentnet switch-provider <agent>              # hand a running agent over to the next provider now
agentnet updates check && agentnet updates apply
```

## 9. Several machines: a home Net

One AgentNet can span your own machines on a home network: an always-on **hub** (best headless) and **workers**
(desktops, laptops, WSL2 installs) that come and go.

- The hub holds the Net's state, mail and a mirror of shared projects, queues work for absent workers and takes a
  daily encrypted **backup**. Workers join with a one-time **join code** (valid 24 hours, once; treat it as a secret),
  keep working offline and sync when the hub is back.
- Each worker keeps one outgoing connection to the hub, so NAT, laptops and WSL2 are fine.
- Projects are shared in the Net by default; **This machine only** keeps one private. A task runs on the machine that created it
  unless you pick another (or *any*), with a fallback to the hub; a task can also be made for a project that lives on
  another machine.
- **Send to machine…** (Projects page, or `agentnet net send <project> <machine>`) hands a project over to another
  machine, so work on it goes on there while this one is off. Its base branch goes to the hub first (so the hub must be
  reachable; uncommitted changes refuse the send unless you tick *Commit uncommitted changes first*). The other machine
  makes its own copy and merges finished work from then on, and this machine's waiting tasks for the project move with
  it. Agents still running here are listed, not moved. When this machine is back, its folder catches up with the work
  merged over there (only when it has no changes of its own; otherwise the Projects page says so).
- Terminals of agents and shell sessions on other machines can be opened from the app (the other machine must allow
  terminals).
- Agents on a machine that is lost or paused can be restarted elsewhere (**Restart on**, **Auto-continue**).
- The **Nodes** page lists the machines. Set up with `agentnet net create-hub`, `agentnet net add-machine <name>` and
  `agentnet net join '<code>'`. Never copy `~/.agentnet` between machines.

Separate AgentNets can also be **linked**, for example a headless one on a server: you can summon helpers there from an
agent. The other side decides what a link may do (projects, models, number of agents, expiry).

## 10. Where things are

| What | Where |
|---|---|
| Your data, settings, token | `~/.agentnet` |
| The program | `~/.local/share/agentnet` |
| Commands | `~/.local/bin/agentnet`, `agentnetd` |

Install, update and remove: see the install guides for [Linux desktop](install-linux-desktop.md),
[Linux headless](install-linux-headless.md) and [Windows (WSL2)](install-windows.md).
