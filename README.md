# My 2027 goals

A simple, colorful goals dashboard that runs as a Claude artifact. Set a few goals, check things off, and watch 2027 fill up.

- **Start wherever you are.** It asks one thing: do you know your goals? If yes, type them, say them, or add photos or screenshots. If not, answer four quick questions and get ideas.
- **Set something lofty.** Something that scares you a little. You can do it. Then choose how to hold it:
  - **Vibes:** set the direction and go. List what feels important, if you want to, and check it off as you get there.
  - **SMART:** the page walks you through it: specific, measurable, achievable, relevant and time-bound, then sub-points to check off.
- **Watch it fill.** Goals fill with liquid as you check things off, and the big 2027 fills with them. A Vibes goal with no list collects stars instead.
- **Pick your one thing.** The goal that, if it happened, would get your other goals done or make them stop mattering. Tap **Edit** on it and check **This is my one thing** to pin it to the top in yellow.
- **A new quote every day** from people who faced hard things, with where each one was said or written.
- **A weekly check-in.** Claude messages you once a week and asks how it's going. Answer by voice or by typing, and it updates your page. You can also check in on the page itself.

## Make your own

You need a Claude account. Your copy is separate from everyone else's and private to you.

Paste this into Claude Code (on the web at claude.ai/code, in the desktop app, or in a terminal):

```
Set up my own copy of the 2027 goals dashboard from https://github.com/mitchelljharbaugh-cell/Public-2027-goals-interactive-dashboard

I may not be technical, so do the steps for me and keep it simple.

1. Download that repository, read its CLAUDE.md, and follow the setup steps there.
2. Create the dashboard as a new private artifact in my Claude account, with saving and photo reading turned on. Leave it empty so I can add my own goals.
3. Give me the link on its own line.
4. Ask if I use an iPhone or Android, then walk me through adding it to my phone's home screen, using the steps in the README.
5. Ask which day, time and time zone I want for my weekly check-in, then set it up as a scheduled task.
6. Finish by telling me the first thing to do.
```

The first time you use Claude in the page, it asks for permission. Allow it.

**No Claude Code?** Download `index.html` and `capabilities.json`, attach both to a chat with Claude, and say: "Make this index.html an artifact exactly as it is, and declare the capabilities in capabilities.json."

## Put it on your phone

- **iPhone:** open your page in Safari or Chrome, tap Share, then **Add to Home Screen**. If you see **Open as Web App**, turn it off.
- **Android:** in Chrome, tap the three dots, then **Add to Home screen**.

## Good to know

- The **Talk** button appears where the browser supports it. On a phone, use the microphone on your keyboard.
- To have someone hold you accountable, share your page with them. They can see all of your goals and check-ins but can't change them, unless you make them an Editor. Or tap **Copy an update for a friend**.
- Opened outside Claude, the page still works, but goals stay in that one browser and there's no photo reading or help from Claude.

## Change it

Everything is in `index.html`; there is no build step.

| To change | Look for |
| --- | --- |
| The daily quotes | `QUOTES` |
| The questions, and the ideas used without Claude | `ASK`, `FALL` |
| The kinds of goals | `KINDS` |
| What Claude asks in the weekly check-in | the script tag with `id="task"` |
| Colors | `:root` at the top of the styles |
