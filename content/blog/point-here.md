+++
title = "point-here: Claude points at the button instead of describing it"
date = 2026-12-24
draft = true
description = "When Claude in Chrome needs me to click or read something myself, it now draws a big numbered box and an arrow on the page, instead of telling me where to look."
+++

I let Claude drive my browser (Claude in Chrome) for a lot of small jobs. Some steps it can't or shouldn't do: a
sign-in, a 2FA code, a setting only I should change, a confirmation only I should click. So it stops and tells me
what to do, and that's where it went slow. "Click the blue button under Settings, top right." I'd read it, look at
the page, and hunt for the button.

So I wrote [point-here](https://github.com/Benjmhart/point-here), a small skill for Claude Code. When I have to read or
click something myself, Claude points at it: a big numbered box round it and an arrow with Claude's words ("click
here", "then type the code here").

![point-here on example.com: a yellow numbered box round a paragraph ("1 read this first") and round a link ("2 then click here"), each with an arrow](https://raw.githubusercontent.com/Benjmhart/point-here/main/docs/example.jpg)

There's a [20-second demo](https://youtube.com/shorts/_9-Snujm2a4) on a sign-in and 2FA page.

## What the marks do

- **They stand out on any page.** The box is 5 px wide with a black and white edge, in whichever loud colour
  (magenta, yellow, cyan, lime, orange, red, blue, violet) has the most contrast with what the target sits on.
- **They never get in the way.** Clicks go straight through them. The × on a label hides that mark, Esc clears them
  all. They follow scrolling and resizing, and the first target is scrolled into view.
- **Several at once.** They're numbered 1, 2, 3 for "this, then this".
- **They go when the target does.** A mark hides when its target is removed, hidden, covered or scrolled away, and
  comes back with it.

Pointing changes nothing on the page. I still do the step myself, so every rule about what Claude may not click or
type still holds.

## "An agent is using this tab"

A browser tab Claude is working in looks like any other tab, and it's easy to close one mid-task. So while Claude
works in one of my tabs, it marks it busy: a slim yellow banner across the top ("An agent is using this tab: please leave it open", and what
it's doing) and a 🤖 at the start of the tab's title. Clicks pass through the banner and the page doesn't move.
Claude takes it away when it's done or hands the tab back to me.

There's no "leave page?" dialog. That would block Claude's own navigation too.

## How it works

It's one script, `point.js`, about 230 lines, with no dependencies. Nothing is installed in the browser and nothing is
sent anywhere. Claude runs it on the page with its JavaScript tool and passes the targets, by the text I can see (a
button's words, a placeholder, an aria-label) or by CSS selector, in same-origin iframes too. It tells Claude what it
found, so Claude can say when something wasn't there instead of pointing at nothing.

It works under a strict Content Security Policy, and the page's own CSS can't move or hide it. If your system asks
for reduced motion, the marks don't pulse. The tests open pages in headless Chromium (light, dark, busy, an iframe, a
page whose CSS attacks the overlay, a strict-CSP page) and check each target is found, the contrast is high enough and
clicks pass through. CI runs them on every push.

## Try it

It needs [Claude in Chrome](https://code.claude.com/docs/en/chrome). In Claude Code:

```
/plugin marketplace add Benjmhart/point-here
/plugin install point-here@point-here
```

The skill tells Claude when to point. You can also just ask: "show me where", "point to it". It's MIT licensed, and
bug reports and ideas are welcome on the [repo](https://github.com/Benjmhart/point-here).
