# Devfolio submission copy — RedFlag

## Project name

RedFlag — Crypto Scam Message Checker

## Tagline (one line)

Paste the message. See the scam tactics hiding inside it.

## Problem

Most crypto losses do not start with a hacked contract. They start with a
message: a DM promising guaranteed returns, a "support agent" who messaged
first, an airdrop claim with a two-hour countdown. The tactics are well known —
urgency, authority, greed, secrecy — but in the moment, especially for
newcomers, they are hard to see. Existing tools check wallet addresses and
contract code; almost nothing helps an ordinary user answer the simpler
question: *"Does this message itself look like a scam, and why?"*

## Solution

RedFlag is a single-page checker that reads a suspicious message and marks
exactly which phrases match eighteen known scam-tactic categories: seed-phrase
requests, guaranteed returns, wallet-drainer signing ("validate your wallet",
"sign to verify"), pay-first schemes, withdrawal-unlock fees and taxes,
giveaway doubling, wallet-connect pressure, unsolicited prizes, recovery
scams, remote-access requests, fake job/task schemes, impersonation,
suspicious links, urgency, moving to a private chat, account and legal
threats, pig-butchering "mentors", and secrecy. Links are not just flagged as
present — each one is parsed and the specific problem named: a shortener
hiding the destination, a raw IP address, punycode, a brand name embedded in
a lookalike domain, or a disposable TLD paired with bait words.

Instead of returning an unexplained AI verdict, RedFlag shows its work:

- A 0–100 risk score with a plain-English verdict.
- The original message with every suspicious phrase highlighted in place.
- Each tactic explained in one line, with the exact phrases quoted.
- A "what to do next" checklist generated from the tactics actually found.

It runs entirely in the browser — no server, no account, no tracking — so
users can paste even a message containing personal details without sending it
anywhere. It even handles negation: a legitimate announcement saying "we will
never ask for your seed phrase" scores 0, while "enter your seed phrase"
scores 35 on that phrase alone.

## How it works

Eighteen rule categories, each with phrase patterns and a hand-tuned weight
(seed-phrase requests weigh most at 35; secrecy least at 8), checked against
built-in samples and false-positive probes — not statistically calibrated. Common words alone never
trigger a rule — "tax", "job" and "mentor" only count inside scam phrasing. A category counts once, plus a
small bonus for repeats, so stacking different tactics raises the score faster
than repeating one. Matches preceded by "never / not / won't" are treated as
safety statements and ignored. The verdict bands run from "No known tactics
found" to "Almost certainly a scam", and the copy is honest throughout: this
is a transparent heuristic checker, not a guarantee.

Eight built-in samples (clearly labelled, invented for the demo) show the
range: an airdrop claim scores 100, an investment DM 81, a "validate your
wallet" drainer message 50, a withdrawal-fee scam 46, fake support 25, a fake
job-task pitch 18, and two legitimate messages — a community announcement and
a note from a friend — both score 0. It does not flag everything; it flags
tactics.

## Tech stack

- Single self-contained `index.html`: semantic HTML, hand-written CSS,
  vanilla JavaScript. No frameworks, no CDNs, no web fonts, no build step.
- The interface follows familiar big-platform product patterns — simple top
  bar, clean white background, one primary action color, pill-shaped primary
  button, soft-bordered cards, samples as a message list, and the result as a
  security-check panel with a score ring and checklist — so a first-time user
  already knows how to read it.
- Works offline by opening the file; fully responsive and keyboard accessible.
- User input is HTML-escaped before rendering, so pasted markup cannot inject
  into the page.

## Challenges

- **Hand-tuning.** The hard part was not detecting scams — it was not flagging
  legitimate messages. Weighting categories so that one pressure phrase means
  "caution" while stacked tactics mean "scam", and adding negation handling so
  safety warnings are not punished, took most of the tuning.
- **Honesty in the UX.** A tool like this can easily overclaim. Every screen
  states what the score does and does not mean, because a false sense of
  safety is itself a risk.
- **Zero-dependency constraint.** Building the highlighting, scoring and
  copy-to-clipboard flow with no libraries kept the file small (about 48 KB)
  and genuinely offline-capable.

## What's next

- More languages: scam DMs are heavily localised, and the rule format makes
  adding a language pack straightforward.
- Screenshot input with on-device OCR, since many pitches arrive as images.
- A shareable "report card" image so users can warn their community with the
  highlighted evidence attached.
- Optional, opt-in pattern updates so new tactic phrasings can be added
  without giving up the offline, private-by-default design.

---

## Demo script (60–90 seconds)

Setup: open `index.html` in a browser, full screen. No login, no network
needed. Speak over the clicks; timings are approximate.

**0:00 — The hook (10s)**
Say: "Most crypto scams start as a message. RedFlag reads that message and
shows you the tactics hiding inside it — entirely in your browser."
Do: nothing yet; let the masthead and empty checker sit on screen.

**0:10 — The obvious scam (20s)**
Click: **Sample: Airdrop claim**.
Expected on screen: score ring at **100 / 100**, verdict "Almost certainly a
scam", five tactics listed, and the message below with phrases highlighted —
"seed phrase", "connect your wallet", "expires in 2 hours", the `.xyz` link,
with a note explaining exactly what is wrong with that domain.
Say: "One paste, and every tactic is marked in their own words: the seed-phrase
request alone is worth 35 points, because no legitimate service ever asks."

**0:30 — The modern ones (20s)**
Click: **Sample: Validate your wallet**, then **Sample: Withdrawal fee**.
Expected on screen: **50 / 100** ("High risk") for the drainer message, with
the lookalike `metamask-validate.top` domain called out by name; then
**46 / 100** for the withdrawal-tax scam.
Say: "Not everything is a 100, and the newest tactics are covered too —
wallet-drainer signing, withdrawal-unlock fees, fake job tasks, recovery
scams. The weights are hand-tuned and checked against samples and
false-positive probes — not statistically calibrated, and the page never
claims otherwise."

**0:50 — The honest part (20s)**
Click: **Sample: Community announcement**.
Expected on screen: score **0 / 100**, "No known tactics found", no highlights —
even though the text contains the words "seed phrase".
Say: "And it does not flag everything. This announcement says 'we will never
ask for your seed phrase' — RedFlag understands the negation and scores it
zero. A low score is never sold as a guarantee; the page says so plainly."

**1:10 — Close (15s)**
Click: **Copy summary** (after re-clicking the Airdrop sample if you want the
dramatic one), then **Clear**.
Say: "One file, no server, no account, works offline. Paste the message, see
the tactics, keep your keys. That's RedFlag."
End on the clean checker screen.
