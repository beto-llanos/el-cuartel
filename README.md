# El Cuartel — one battle a day, not twenty

A focus app for people who start ten things and finish none.

**[▶ Live demo →](https://beto-llanos.github.io/el-cuartel/)** · no install, no account, works offline.

---

Most productivity apps let you add infinite tasks. That's the problem. A list of 30
"priorities" is just 30 ways to feel busy while finishing nothing.

**El Cuartel only lets you fight one battle at a time.** You name today's battle. That's
it. Everything else that screams for your attention goes to a holding pen — *El
Estacionamiento* — so your brain lets it go without losing it. When the battle is won,
you mark it, your streak goes up, and *then* you pick the next one.

It's opinionated on purpose. The whole point is to make scattering harder than focusing.

## What's inside

- **🎯 La batalla de hoy** — one focus. Not a list. One.
- **🅿️ El Estacionamiento** — a parking lot for every "ooh, I should also…" urge. Capture it, get it out of your head, keep fighting the real battle.
- **🔥 Racha** — a streak that counts the days you actually closed your battle. Skip a day, it resets. Simple, honest pressure.
- **🧠 Dolor vs. antojo** — before you switch tasks, it asks one question: is this a real need (*dolor*) or just a shiny craving (*antojo*)? Most context-switches are antojos.

## Why you might like it

- **Local-first.** No account, no sign-up, no server. Your data lives in your browser's
  `localStorage` and never leaves your machine. Close the tab, come back tomorrow, it's
  still there.
- **One file.** The whole app is a single `index.html`. No build step, no dependencies,
  no tracking, no analytics. Read every line if you want.
- **Works offline** and installs as a PWA-friendly page. Pin it, fullscreen it, forget the
  browser is there.

## Run it

Three options, pick the laziest one that works for you:

1. **Just use the [live demo](https://beto-llanos.github.io/el-cuartel/).**
2. **Download `index.html` and double-click it.** That's the entire app.
3. **Self-host:** drop `index.html` on any static host (GitHub Pages, Netlify, a USB stick).

```bash
git clone https://github.com/beto-llanos/el-cuartel.git
cd el-cuartel
# open index.html in your browser. done.
```

## Heads up

The UI is in **Spanish** — it was built by a Mexican indie hacker for himself, and the
voice is part of the charm (`jefe` = "boss"). If you want it in English (or any other
language), an i18n PR is very welcome — the strings are all in the one file.

## Why this exists

I'm an indie builder who ships a lot and whose biggest enemy is my own appetite: I start
a new project the moment the current one gets hard. I built El Cuartel to physically stop
myself from doing that — one battle a day, the rest goes to the parking lot. It worked
well enough on me that I open-sourced it.

If it helps you fight your own dispersion, that's the whole win. Star it if it does, open
an issue if it doesn't.

## License

MIT — do whatever you want with it. See [LICENSE](LICENSE).
