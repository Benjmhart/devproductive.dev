+++
title = "What I released in 2026"
date = 2026-12-31
draft = true
description = "A command palette for the Linux desktop, a set of tools for running many coding agents at once, a smaller cal.diy image and a dozen small C libraries ported to safe Rust: everything I put out this year, with links."
+++

Everything I released this year came out between late October and the end of December, so here it is in one list. All
of it is on [my GitHub](https://github.com/Benjmhart).

## keybind-find

[keybind-find](https://github.com/Benjmhart/keybind-find) is a command palette for the whole desktop. One hotkey
searches everything you can do where you are: the window manager's actions, the focused program's, and your text
snippets. Pick one and it presses the keys for you, and shows you which ones they were.

- **1.0** came out on October 31.
- **1.2** (November 19) added WezTerm, zellij, Konsole, niri, awesome and sxhkd.
- **1.4** (November 23) added lazygit, qutebrowser, Openbox, GIMP, Inkscape and LibreOffice, among others.
- **1.5** came out on December 7.
- **1.6** (December 29) added Claude Code's own keys, with your `keybindings.json` on top.

I wrote more about it in [its own post](@/blog/keybind-find.md).

## Tools for running many coding agents

I keep a lot of Claude Code sessions going, on several machines. Most of what I released this year fixes something
that annoyed me while doing that.

- [agent-refresh](https://github.com/Benjmhart/agent-refresh): an agent low on context saves a handoff, gets a fresh
  context and carries on. [Why I do that instead of auto-compact](@/blog/agent-refresh.md).
- [agent-decide](https://github.com/Benjmhart/agent-decide): every decision my agents are waiting on, answered from one
  screen, and a second screen for what only I can do by hand.
- [agent-next](https://github.com/Benjmhart/agent-next): what each agent means to do next.
- [agent-upgrade](https://github.com/Benjmhart/agent-upgrade): restarts running sessions onto a new Claude Code version
  without cutting off their work.
- [point-here](https://github.com/Benjmhart/point-here): Claude draws a numbered box and an arrow on the web page,
  instead of telling me to "click the button at the top right".
- [browser-steering](https://github.com/Benjmhart/browser-steering): how to have an agent drive a browser on far fewer
  tokens, with the measurements.

Four more are plugins for [herdr](https://herdr.dev), the terminal multiplexer I run the agents in:
[herdr-queues](https://github.com/Benjmhart/herdr-queues) (who is waiting on me, on every machine),
[herdr-inandout](https://github.com/Benjmhart/herdr-inandout) (vim's jump list, across machines),
[herdr-folders](https://github.com/Benjmhart/herdr-folders) and
[herdr-machine-icons](https://github.com/Benjmhart/herdr-machine-icons). I introduced three of them in
[Running coding agents on several machines with herdr](@/blog/agents-across-machines.md).

## A smaller cal.diy image

[cal-diy-image](https://github.com/Benjmhart/cal-diy-image) packages [cal.diy](https://github.com/calcom/cal.diy), the
community fork of Cal.com, which publishes no image of its own. Mine is about 400 MB compressed instead of 1.24 GB, and
doesn't run as root.

## Small C libraries in safe Rust

In December I published a dozen ports of small C libraries, with no `unsafe` in the library code. Each is tested by
running it against the original C and comparing the results.

- **Parsers:** [cJSON](https://github.com/Benjmhart/cjson-rs), [jsmn](https://github.com/Benjmhart/jsmn-rs),
  [tomlc99](https://github.com/Benjmhart/tomlc99-rs), [inih](https://github.com/Benjmhart/inih-rs),
  [libucl](https://github.com/Benjmhart/libucl-rs), [md4c](https://github.com/Benjmhart/md4c-rs) (Markdown),
  [picohttpparser](https://github.com/Benjmhart/picohttpparser-rs) and
  [tinyexpr](https://github.com/Benjmhart/tinyexpr-rs).
- **Images:** [stb_image](https://github.com/Benjmhart/stb-image-rs)'s decoders and
  [nanosvg](https://github.com/Benjmhart/nanosvg-rs).
- **Strings:** [sds](https://github.com/Benjmhart/sds-rs).
- **Cryptography, for study only:** [Monocypher](https://github.com/Benjmhart/monocypher-rs). Nobody has audited it, so
  don't use it in production.

## How it was built

AI coding agents wrote much of the code in these projects, and the C ports are their work: each port's README says how
it was made and checked. That is also why so many of the tools are about working with
agents: I was using them to build the rest.

If you use one of these and something is wrong or missing, open an issue on its repository.
