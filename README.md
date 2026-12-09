# SCAM OR LEGIT? — The AI Scam Detection Game

A fast, timed, mobile-first browser game that trains you to spot modern scams
and AI-powered deception — built for
[poidh bounty #1586](https://poidh.xyz/base/bounty/1586).

**▶ Play it: https://hdr2804.github.io/scam-detection-game/**

## How it plays

- **15 rounds** per run, drawn from a bank of **24 hand-written scenarios**
  across 3 tiers of escalating difficulty:
  1. **Classic scams** — bank phishing, parcel-fee smishing, prize scams,
     malware "invoices", wallet-drainer airdrop DMs.
  2. **Crypto & social engineering** — seed-phrase "support", Ponzi yield
     offers, fake KYC pages, pig-butchering romance, QR posters, task scams.
  3. **AI-era deception** — voice-clone "grandson in trouble" notes, an AI
     "HR colleague" pushing a malicious meeting plugin, deepfake celebrity
     livestreams, flawless AI-written phishing, a deepfake-CFO video call.
- **7 of the 24 are legit messages** that only *look* shady — flag those and
  you lose a heart too. Learning what safe looks like is half the skill.
- **Beat the clock**: 20s per round (15s in the AI tier). Correct verdicts
  pay 100 pts + time bonus + streak bonus.
- **Red-flag hunt**: catch a scam and you get to tap the actual warning
  signs inside the message — fake domains, urgency lines, impossible
  promises — for **+15 pts each**. Missed flags are revealed after.
- **3 hearts.** A wrong call (or letting the timer die) costs one.
- **End screen**: your **Scam Spotter rank** (Fresh Prey 🐣 → Cautious
  Clicker 🐢 → Scam Spotter 🔎 → Fraud Fighter 🛡️ → Scam Slayer ⚔️),
  accuracy / flags / streak stats, a **missed-flag report card** recapping
  every warning sign you missed and why it matters, a downloadable
  **score-card PNG generated from your actual score**, and one-tap share
  buttons for X and Farcaster.

## Tech

- Single-file `index.html` — vanilla HTML/CSS/JS, **zero dependencies,
  zero external assets**. All 24 scenarios are fictional simulations
  written into the file; there are no real links to anything harmful.
- Touch-first, works at phone sizes (390×844) and desktop.
- Open Graph image (`og.png`) references the poidh bounty; the end-game
  share card is rendered per-player from their final score.

## License

MIT — see [LICENSE](LICENSE). Fork it, translate it, send it to your
parents. That's the point.
