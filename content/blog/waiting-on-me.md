+++
title = "Which of my agents is waiting on me?"
date = 2026-12-24
draft = true
description = "Running many coding-agent sessions at once, the hard part is knowing which one needs you. How herdr-queues answers that: queues of my own, one line per agent saying what it needs, and a nudge when one waits too long."
+++

I run a lot of coding-agent sessions at once, on several machines, in [herdr](https://herdr.dev). Most of the time
they don't need me. Then one stops to ask a question, or a permission, or it finishes and wants me to look. The
work isn't the hard part. Knowing which one is waiting is.

A list of sessions with a status dot doesn't answer it. I still have to open each one to find out what it wants, and
whether it matters now or can wait until tonight. Meanwhile the one that asked something an hour ago sits there.

I wrote [herdr-queues](https://github.com/Benjmhart/herdr-queues) for this. I [introduced it last
month](@/blog/agents-across-machines.md); this post is about the question it answers.

![herdr-queues: the popup over herdr, the sidebar grouped by queue](https://raw.githubusercontent.com/Benjmhart/herdr-queues/main/docs/screenshot.png)

## Waiting first, with what it needs

One key opens a popup listing every agent on every machine herdr knows. The waiting ones come first: blocked (it
asked me something), then done (it finished). Each has one line saying what it needs: the agent's own recap line when
Claude Code printed one, else the question on its screen (a permission prompt is named by its tool), else its last
line of output. Most of the time that line is enough to decide whether to go now.

Enter jumps straight to the agent, on whichever machine it's on.

## Queues of my own

Not every waiting agent matters the same. I file agents into queues I name myself (priority, work, personal), and
the popup has a tab for each, with a count of the ones waiting. When I'm working, the work tab is all I need to look at. The queues are the same on every machine, and an agent keeps its queue through a `/clear` or a restart.

Two agents on one repo look alike, so I can give each a short lane tag (`[urgent]`, `[chores]`) that shows next to
its name.

## Marks that mean something

herdr's sidebar can show the queue and a status mark on each agent's row. The marks I rely on:

- 🔴 blocked: it opened a permission or question dialog. herdr itself reports a Claude permission dialog as still
  working, so a Claude Code hook marks it the moment the dialog opens.
- ❓ stopped on a question to me, read from the end of its last reply.
- ✔ finished and I haven't looked yet; ✓ once I have.
- 📝 a prompt I typed into it and never sent.
- ⛔ stalled on an API error or a usage limit, so it sorts last and doesn't nag.

## A nudge when one waits too long

A watcher on my desk machine sends a desktop notification when an agent has waited on me too long: blocked for 10
minutes, or finished and unseen for 65. Finished waits longer because a looping agent sleeping until its next wakeup
looks finished too. Each wait is told once, and looking at the agent ends it. A reply I typed and forgot to send gets
its own notification after 5 minutes.

## Agents I'm not using right now

Some agents I want to keep but not see. Marking one inactive takes it off herdr's sidebar while the popup keeps it in
its queue, and the watcher stops notifying about it. With parking turned on, a Claude agent marked inactive is also
asked to save its work and exit cleanly; Enter on it later resumes the same session.

## Try it

It's a herdr plugin, Python 3 standard library only:

```sh
herdr plugin install Benjmhart/herdr-queues
```

Then bind a key to its popup (the [README](https://github.com/Benjmhart/herdr-queues) has the lines). On one machine
there is nothing else to run. Jumping to agents on other machines and the notifications need the watcher on the machine
you sit at; it runs on Linux (X11, sway, Hyprland, KDE Plasma, GNOME) and Windows 11, and a Mac works as a machine you
reach. The summaries are tuned on Claude Code; other agents show their last line. MIT licensed, and bug reports and
ideas are welcome on the repo.
