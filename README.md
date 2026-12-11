# RedFlag — Crypto Scam Message Checker

Paste a suspicious crypto message — a DM, a Telegram or WhatsApp pitch, an
airdrop claim, a fake "support" reply — and RedFlag shows you exactly which
phrases match known scam tactics, why each one matters, and what to do next.

Everything runs in your browser. There is no server, no account, no analytics,
and nothing you paste is uploaded anywhere. The page works offline.

## How to run

Open `index.html` in any modern browser. That is the whole setup — the app is a
single self-contained file with inline CSS and JavaScript, no build step, no
dependencies, no external fonts or CDNs.

## How scoring works

RedFlag is a transparent, rule-based heuristic checker — deliberately not a
black box. Eighteen tactic categories are defined in the source, each with a set
of phrase patterns, a weight, and a plain-English explanation:

| Category | Weight | What it catches |
| --- | ---: | --- |
| Seed phrase / private key request | 35 | "enter your seed phrase" (also "seedphrase", "secret recovery phrase"), "private key", "12-word phrase" |
| Guaranteed or unrealistic returns | 25 | "guaranteed profit", "risk-free", "300% return", "0.5% daily", "APY 300%"; "passive income" only with scam context |
| Wallet-drainer signing request | 22 | "validate / sync / rectify your wallet", "sign to verify", "approve unlimited access" |
| Pay first, get paid later | 20 | "send 0.5 SOL … receive 1.5", "pay a fee to…", "gas fee to claim" |
| Withdrawal-unlock fee or tax | 20 | "withdrawal tax", "activation fee", "minimum deposit before withdrawal" |
| Giveaway doubling | 20 | "send 0.1 BTC, get double back", celebrity/CEO "giveaway" |
| Wallet-connect pressure | 18 | "connect your wallet", "connect to claim" |
| Free money / unsolicited prize | 18 | "claim your free airdrop", "you have been selected", "you won" |
| Recovery scam | 18 | "we can recover your stolen funds", "hacker for hire" |
| Remote access / sideloaded app | 18 | AnyDesk, "share your screen", APK downloads, QR-code "verification" |
| Fake job / paid-task scheme | 16 | "like videos and earn", prepaid tasks, commission top-ups |
| Impersonation | 15 | "official support team", "verified admin", "I'm an admin" |
| Suspicious link (URL analysis) | 14 | Shorteners, raw-IP links, punycode, brand names in lookalike domains, disposable TLD + bait words |
| Urgency / artificial deadlines | 12 | "act now", "expires in 2 hours", "only 3 spots left" |
| Move to a private chat | 10 | "message me on Telegram", "continue on WhatsApp" |
| Account / legal threat | 10 | "account will be frozen", "final warning", police/legal threats |
| Pig-butchering mentor | 10 | "my mentor will guide you to trade", "uncle works at the exchange" |
| Secrecy | 8 | "don't tell anyone", "keep this between us", "delete this chat" |

Scoring details:

- A category counts once at its weight, plus +2 for each additional match in
  the same category, capped at +6. Repeating one tactic matters less than
  stacking several different ones.
- The total is capped at 100.
- **URL analysis:** every link in the text is parsed and checked for a
  specific problem — a shortener hiding the destination, a raw IP address,
  punycode (`xn--`), a brand name (Binance, MetaMask, Ledger, …) embedded in a
  domain that is not the brand's real domain, or a disposable TLD (`.xyz`,
  `.top`, …) combined with bait words like "claim" or "verify". The exact
  problem found is shown to the user. Genuine brand domains score nothing.
  `t.me` links get a modest flag with a note that anyone can create a
  Telegram channel — a legit announcement linking there stays low-scoring.
- **Context guards:** common words alone do not trigger rules — "tax", "job",
  "mentor" and "passive income" only count inside scam phrasing ("withdrawal
  tax", "like videos and earn", "mentor will guide you to trade", "passive
  income — deposit now").
- **No double-counting:** overlapping matches within a category count once,
  and "pay a fee to withdraw" is counted as the withdrawal-fee tactic only,
  not also as pay-first. Weights are hand-tuned and checked against samples
  and false-positive probes (see `TESTING.md`) — not statistically calibrated.
- **Negation handling:** a match immediately preceded by "never", "not",
  "won't", "do not" etc. is ignored, so a legitimate announcement saying
  *"We will never ask for your seed phrase"* is not flagged for mentioning it.
- Verdict bands: 0 "No known tactics found", 1–14 "Low risk — weak signal
  only", 15–39 "Caution",
  40–69 "High risk", 70–100 "Almost certainly a scam".

Every match is highlighted in the original text, grouped by tactic with the
exact phrases quoted, so the user can judge the evidence rather than trust a
bare number. The "what to do next" checklist is generated from the tactics
actually found.

### Built-in samples (invented for the demo)

| Sample | Score | Verdict |
| --- | ---: | --- |
| Airdrop claim | 100 | Almost certainly a scam |
| Investment DM | 81 | Almost certainly a scam |
| Validate your wallet | 50 | High risk — treat as a scam |
| Withdrawal fee | 46 | High risk — treat as a scam |
| Fake support | 25 | Caution — pressure tactics found |
| Fake job tasks | 18 | Caution — pressure tactics found |
| Community announcement (legitimate) | 0 | No known tactics found |
| Message from a friend (legitimate) | 0 | No known tactics found |

## Honest limitations

- **Heuristic, not proof.** A low score means "no known tactics found", not
  "safe". Scammers reword messages, use images instead of text, and build
  trust slowly over weeks (pig-butchering) with messages that look clean —
  RedFlag catches the mentor/insider phrasing once it appears, not the weeks
  of friendly small talk before it.
- **English patterns.** The rules target English phrasing; other languages and
  heavy slang or deliberate misspellings can slip through.
- **Context-blind.** RedFlag cannot check who really sent a message, whether a
  domain is genuinely official, or whether a contract is malicious. It reads
  the words, nothing more.
- **False positives are possible.** A real community announcement that shouts
  "last chance, claim now!" will score points — arguably it should, since it
  is training users to respond to exactly those cues.

When real money is involved, verify through official channels you navigated to
yourself. RedFlag is a second pair of eyes, not a guarantee.

## Tech stack

- One HTML file: semantic markup, hand-written CSS (no framework), vanilla
  JavaScript (no libraries).
- System font stack only — zero web-font downloads. The interface deliberately
  follows familiar big-platform product patterns: a simple top bar with
  wordmark and plain links, clean white background, one primary action color
  with a pill-shaped primary button, cards with soft borders and subtle
  shadows, sample messages as a message-list, and the result as a
  security-check panel with a score ring and checklist.
- Accessible: labelled inputs, keyboard operation (Ctrl/Cmd + Enter to check),
  `aria-live` verdict region, visible focus states, reduced-motion support,
  responsive single-column layout on mobile.
- User input is HTML-escaped before rendering; highlighted output cannot inject
  markup into the page.

## License / origin

Built solo for HackOdisha 6.0 (Devfolio), December 2026. Sample messages are
fictional and written for demonstration.
