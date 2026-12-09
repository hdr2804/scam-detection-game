# FRAUD DESK — Your First Shift · The AI Scam Detection Game

Clock in at the **Fraud Desk**, the Cybercrime Intake Unit. A phone sits on
your desk, and all shift long it receives the internet's worst: phishing
emails, drainer DMs, voice-clone voice notes and deepfake executives —
mixed with honest messages that only *look* guilty. Your job: work each
case, stamp the verdict, tag the evidence, and file your shift report.

Built for [poidh bounty #1586](https://poidh.xyz/base/bounty/1586).

**▶ Play it: https://hdr2804.github.io/scam-detection-game/**

## How a shift plays

- **15 cases** per shift, drawn from a bank of **24 hand-written case
  files** across 3 tiers of escalating difficulty:
  1. **Classic scams** — bank phishing, parcel-fee smishing, prize scams,
     malware "invoices", wallet-drainer airdrop DMs.
  2. **Crypto & social engineering** — seed-phrase "support", Ponzi yield
     offers, fake KYC pages, pig-butchering romance, QR posters, task scams.
  3. **AI-era deception** — voice-clone "grandson in trouble" notes, an AI
     "HR colleague" pushing a malicious meeting plugin, deepfake celebrity
     livestreams, flawless AI-written phishing, a deepfake-CFO video call.
- **Every case arrives on the phone in its native skin** — a WhatsApp
  voice-note player for the cloned grandson, an email client for phishing,
  a fake browser window for the KYC harvest page, a video-call grid for
  the deepfake CFO, chat bubbles for the DMs.
- **Stamp the verdict**: big SCAM / LEGIT stamp-pads slam a rotated
  verdict stamp onto the message (with a very satisfying thud). Beat the
  response window for time bonuses; chain correct stamps for streaks.
- **7 of the 24 are legit messages** that only *look* shady — stamp those
  SCAM and you lose trust too. Learning what safe looks like is half the
  skill.
- **Evidence check**: caught a scam? Tap the actual red flags inside the
  rendered message — fake domains, urgency lines, impossible promises —
  for **+15 pts each**. Missed flags are revealed and explained after.
- **Trust meter: 3 hearts.** A wrong stamp (or letting the clock die)
  costs one.
- **End of shift**: an official **SHIFT REPORT** document — your rank
  stamped on it (Fresh Prey → Cautious Clicker → Scam Spotter → Fraud
  Fighter → Scam Slayer), accuracy / flags / streak stats,
  **Attachment A** recapping every red flag you missed and why it
  matters, a downloadable **shift-report PNG generated from your actual
  score**, and one-tap share buttons for X and Farcaster.

## Tech

- Single-file `index.html` — vanilla HTML/CSS/JS, **zero dependencies,
  zero external assets**. All 24 scenarios are fictional simulations
  written into the file; there are no real links to anything harmful.
- Light "security operations desk" presentation: paper forms, typewriter
  chrome, a simulated phone — touch-first at phone sizes (390×844) and
  fine on desktop.
- Sounds are tiny synthesized WebAudio desk noises (notification ding,
  stamp thud). No audio files.
- Open Graph image (`og.png`) references the poidh bounty; the end-game
  shift-report card is rendered per-player from their final score.

## License

MIT — see [LICENSE](LICENSE). Fork it, translate it, send it to your
parents. That's the point.
