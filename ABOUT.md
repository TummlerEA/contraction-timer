# About Contraction Timer

A free, private contraction timer for labor — one tap to start, one tap to stop.

**Live app:** https://tummlerea.github.io/contraction-timer/

## The problem

During labor you need two numbers, quickly and repeatedly: **how long** a
contraction lasted, and **how far apart** they are. Phone stopwatches don't
keep a history, paper gets lost, and most app-store timers want an account,
a subscription, or your data on someone else's server — at a moment when
nobody wants to be creating an account.

## What it does

- **One-button timing** — tap *Start Contraction* when one begins, tap again
  when it ends. The start time, duration, and interval since the previous
  contraction are recorded automatically.
- **Past-hour stats** — average duration, contraction count, and average
  interval over the trailing 60 minutes, so you can see a 5-1-1 pattern
  forming while it happens.
- **1h / 3h / 6h history** — choose how much of the timeline the table shows.
- **Edit any record** — tap a row to correct a start or end time, tag
  intensity (Mild / Moderate / Strong / Severe, always optional), or delete
  it. Changing a time re-sorts the history and recalculates the affected
  intervals, so "interval since previous contraction" stays correct even
  after a hand-edit.
- **Labor notes** — a free-text log for everything that isn't a contraction:
  admission, medication, cervical checks. An *Insert time* button stamps the
  current time onto a new line.
- **Built-in instructions** — a collapsible guide at the top of the app,
  including the **5-1-1 rule** (contractions about 5 minutes apart, each
  lasting about 1 minute, for at least 1 hour), with a plain note that this
  is general guidance rather than medical advice.
- **Export** — download the full history plus notes as **JSON** (full
  fidelity, the format restore reads), **CSV** (spreadsheets), or
  **Markdown** (easy to read or hand to a provider). Exports always cover the
  whole history; the 1h/3h/6h tabs only filter the on-screen table.
- **Restore from a file** — load a JSON export to recover a backup or move to
  another phone. *Merge* combines both devices' records — each record carries
  an id derived from its start time, so the same contraction saved on two
  phones collides and is kept once — and *Replace* overwrites. Malformed
  entries are dropped rather than imported.
- **Survives a refresh** — an in-progress contraction and all past entries
  come back if you reload or reopen the page.

## Privacy

There is no backend, no account, and no analytics. Every record lives in your
browser's `localStorage`, on your own device, and is never transmitted
anywhere. That is also why export exists: a file you move yourself is the only
way data ever leaves the device.

## How it's built

A deliberately boring static site: plain HTML, CSS, and vanilla JavaScript —
no framework, no build step, no dependencies, about 2,000 lines in total.
Open `index.html` in a browser and it works. GitHub Pages publishes it on
every push to `main` via GitHub Actions.

Shared logic lives in small IIFE modules (`js/utils.js` for formatting,
`js/intensity.js` for the intensity scale) used by both pages, which keeps the
timer page and the edit page from drifting apart.

## Disclaimer

This is a personal tracking convenience, not a medical device. Always follow
your healthcare provider's guidance about when to seek care, and don't wait on
any rule of thumb if something feels wrong.

## License

MIT — see [LICENSE](LICENSE). Free to use, modify, and share.
