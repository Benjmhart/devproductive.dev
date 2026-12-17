+++
title = "Handoff and clear, instead of auto-compact"
date = 2026-12-17
draft = false
description = "Why my long-running Claude Code agents write their own handoff and start fresh at 60% context, what goes in the handoff, and the small tool that does it for them."
+++

I keep a lot of Claude Code sessions running for days. Auto-compaction kept losing the details that mattered, so I
started doing it by hand: ask the agent to write down where it is, `/clear`, tell the new session to read that and
carry on. Then I wrote [agent-refresh](https://github.com/Benjmhart/agent-refresh) to do it for me. Its first real run
refreshed 11 agents on one machine, and all of them picked up where they left off.

![agent-refresh: an agent at 34% saves its handoff, replies CONTEXT-READY, is cleared and carries on](https://raw.githubusercontent.com/Benjmhart/agent-refresh/main/docs/demo.gif)

## Isn't that just compaction?

That was the most common question when I posted it, and it's a fair one. Compaction is also a summary followed by a
fresh start. The difference is when it happens and who writes it.

Compaction fires when the window is full, often in the middle of a task, and Claude summarises the whole conversation
however it sees fit. The summary lives inside the session. I find out what it dropped when the agent forgets it.

A handoff is written by the agent itself, at a quiet moment, with 40% of the window still free. It goes into a file in
the repo that I can read, correct and commit, and that other agents can read too. It can lose things as well, but I
can see what it kept.

Some people moved auto-compact later (to 400k tokens) and report little difference in quality. If that works for you,
keep it. What I wanted was the timing and the file.

## What agent-refresh does

Every 10 minutes (a systemd user timer) it looks at each Claude Code session running in a herdr or tmux pane. When one
has less than 60% of its context left, it waits until the agent is idle with an empty input box, then asks it to write
a short handoff and reply `CONTEXT-READY:` with the file's path. On a later pass, with the agent idle again, it types
`/clear`, checks the session really is new, and submits "Continue from your handoff: <path>".

It never interrupts a turn and never types over something I'm writing. A session showing a question is left until the
next pass. An interval `/loop` survives the `/clear` on its own; a self-paced one is typed back in.

## What goes in a handoff

The agent decides, but my CLAUDE.md tells it what a handoff is:

- One file per project, in the repo, **rewritten each time, not appended**, and short: mine are capped at 40 lines.
- What's done, with commit ids. Files changed come from git, so the new session reads the commits, not a list.
- Decisions made and why, and what failed.
- Who is waiting on whom, and the exact next step.

Anything that stays true for good goes into CLAUDE.md instead, so it's never asked again. History goes into task
files, lessons into memory; the handoff points to them rather than copying them.

The best tip from the thread: **put a date on every fact that came off a screen or a tool**, not just on the task
state. A summary has no idea which of its facts are stale. One commenter's handoff carried the time of a scheduled
job for a month after the job moved, and the next session sat waiting for a run that never came. A "checked on" date
tells the new session what to look at again before it acts on it. Another suggestion I like: put the last commit, any
uncommitted files and the last test result at the top, so the new session can check them against the working tree
first.

## Where it works

It drives the Claude Code CLI in a terminal, because it has to type `/clear` and the next prompt into a running
session. The chat panels of the VS Code extension and the desktop app can't be driven from outside. In VS Code, run
`tmux` in the integrated terminal and `claude` inside it. It's Linux only for now (it reads `/proc`), and Python 3
standard library, MIT licensed.

Setup is in the [README](https://github.com/Benjmhart/agent-refresh): one command writes the systemd timer, and a few
lines of status-line script give it Claude Code's own context figure instead of an estimate. Bug reports and ideas are
welcome on the repo.
