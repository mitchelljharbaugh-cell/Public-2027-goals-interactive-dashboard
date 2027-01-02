# My 2027 goals

A single-file Claude artifact (`index.html`, no build step) and the capabilities it declares (`capabilities.json`).

## When someone asks to set up their own copy

They may not be technical: do the steps yourself, and keep explanations short.

1. Get this repository's files if you don't have them (a plain `git clone` of the public address; no GitHub account needed). Publish `index.html` from disk as a new, private artifact titled "My 2027 goals", unchanged unless they ask for changes. Do not push anything to this repository.
2. Declare the capabilities exactly as in `capabilities.json`. Without `db` nothing is saved to the account; without `sample` Claude can't read photos or suggest goals. If you have no tool that publishes artifacts, say so and point them to "No Claude Code?" in the README.
3. Give them the link on a line of its own. Ask if they use an iPhone or Android, and give them the matching steps from "Put it on your phone" in the README.
4. Set up the weekly check-in. Suggest Sunday evening, and ask which day, time and time zone suit them. Use the text in `<script id="task">` in `index.html`: its first paragraph says how to set it up, and the rest is the scheduled task's prompt. Put the artifact's slug in the prompt. The scheduled runs need tools that read and write the artifact's database. New sessions often lack them, so have the task come back to the current session unless you know a new one would have them. If you can't create scheduled tasks, say so: the check-in on the page works without one.
5. Suggest one first thing to do: open the page and answer its first question.

Leave the database empty. The page helps them add goals.

## Data

- `goals/<id>`: `title`, `kind` (`vibes`, `smart`), `why`, `what`, `how`, `by`, `target`, `now`, `unit`, `steps: [{t, done}]`, `stars: [dates]`, `came`, `next`, `nextDone`, `created`. A goal fills by its steps. A SMART goal with a `target` fills by number, or by the average of both if it also has steps. A Vibes goal with no steps collects `stars` and doesn't count toward the total until it's marked done (`came`).
- `checkins/<the week's Monday>`: `week`, `text`, `win`, `changes`, `at`.
- `settings/main`: `reminder: {day, time}`. It only changes what the page says; the scheduled task itself lives in the person's account.
  `top`: the id of the one goal pinned in yellow at the top ("my one thing"), or empty. Set it from the goal's Edit window.

## When changing the page

- Keep the database fields and localStorage keys: people have data under them.
- Never write to the database on load.
- Goals, check-ins and Claude's answers are untrusted text: `esc` before they join HTML.
- Everything must still work without Claude, by typing.
- The microphone's `start()` must run straight from a tap, with nothing awaited before it.
- Only add a quote after checking the original source, and name it.
- If you change a field, change the `task` text and the Data section too.
- No one's real goals belong in this repository.
- Check at 360px wide and on desktop, in light and dark.
