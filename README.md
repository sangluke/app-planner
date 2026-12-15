# Planner

A personal planner in a single `index.html` file. It has no build step, no dependencies and no backend.

- **Today**: the routines to tick off today, today's tasks, the day's schedule, and your weekly and monthly goals.
- **Week**: weekly goals, a grid of this week's routines, and a column for each day with its tasks and events.
- **Month**: monthly goals, a few stats, and a heatmap of your routines for the month.
- **Calendar**: a month grid. Click a day to see its agenda and tasks, or double-click it to add an event. Events can repeat daily, on weekdays, weekly or monthly.
- **Routines**: set up the things you repeat, choose which days each one applies to, and see your streaks.
- **Notes**: pinned and color-coded notes, plus a day note on the Today screen. Start a line with `[ ]` to make a checklist item.
- **Reminders**: things due on a specific date or at a time, and they can repeat. Overdue reminders stay on Today until you tick them off. If you turn on alerts, a notification fires when one comes due, but **only while Planner is open or was used recently**. There's no server, so it can't send push notifications on its own.
- **Search** covers everything above, and the **+** button adds any type of item.

Unfinished tasks carry forward. A banner offers to move them into the current day, week or month. Any task can be pushed to the next period (→) or scheduled on the calendar (📅).

## Deploy on GitHub Pages

1. Create a repo, for example `planner`, and commit `index.html` at its root.
2. In the repo, go to **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch** and Branch to `main` with the folder `/ (root)`.
3. Within about a minute the app will be live at `https://<your-username>.github.io/planner/`.

## Where your data lives

Everything is saved in your browser's `localStorage` for that URL. **It doesn't sync between devices or browsers.** Use **Settings → Export backup** and **Import backup** to move your data or back it up. If you clear your site data, your planner data is deleted with it.

## Keyboard shortcuts

`1`–`5` switch views · `←` `→` go to the previous or next period · `T` jumps to today · `N` adds a task · `E` adds an event

## Install on iPhone

1. Commit **every file in this folder**, including `icons/`, `manifest.webmanifest` and `sw.js`, then open the GitHub Pages URL in **Safari**.
2. Tap Share, then **Add to Home Screen**.
3. Open Planner from its home-screen icon. It runs full-screen with its own icon and works offline after the first load.

The home-screen app keeps its data separately from Safari. Start adding tasks only after you've installed it, or move existing data over with Export and Import.
