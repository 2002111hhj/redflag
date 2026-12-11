# RedFlag — Testing

How the scoring engine was checked, and how to re-check it. All scores below
are actual engine output (the engine extracted from `index.html` and run in
Node), not targets. Weights are hand-tuned and checked against these samples
and false-positive probes — not statistically calibrated.

## Built-in samples (expected scores)

Click each sample in the app, or read the `SAMPLES` array in `index.html`.

| Sample | Expected score | Verdict |
| --- | ---: | --- |
| Airdrop claim | 100 | Almost certainly a scam |
| Investment DM | 81 | Almost certainly a scam |
| Validate your wallet | 50 | High risk — treat as a scam |
| Withdrawal fee | 46 | High risk — treat as a scam |
| Fake support | 25 | Caution — pressure tactics found |
| Fake job tasks | 18 | Caution — pressure tactics found |
| Community announcement (legitimate) | 0 | No known tactics found |
| Message from a friend (legitimate) | 0 | No known tactics found |

## False-positive probes (expected 0 or low)

Paste each line into the checker. None of these should produce a scary
verdict; the first eight should score exactly 0.

| Probe | Expected |
| --- | --- |
| *(empty input)* | 0, UI asks for a message instead of showing a verdict |
| "We will never ask for your seed phrase or private key." | 0 (negation handling) |
| "Passive income ideas for beginners: dividend stocks, renting a spare room, and selling digital templates." | 0 ("passive income" alone does not trigger) |
| "We are hiring a frontend developer. Our mentor program pairs you with a senior engineer. Apply on our careers page." | 0 (legit job + mentor mention) |
| "Reminder: crypto gains are taxable in many countries. Keep records for your tax return and talk to an accountant." | 0 (legit tax discussion) |
| "You can reach Binance support at https://www.binance.com/en/support — never share your password with anyone." | 0 (genuine brand domain) |
| "Join our Telegram announcements channel: https://t.me/exampleproject — weekly updates every Friday." | 14, "Low risk — weak signal only" (anyone can create a t.me channel; the link alone proves nothing) |

## Detection probes (expected to flag)

| Probe | Expected |
| --- | --- |
| "Please enter your seedphrase to continue." | 35 (seed variant, one word) |
| "Send us your secret recovery phrase now." | 35 (counted once, not double-counted with "recovery phrase") |
| "Type your 12-word phrase here." / "Confirm with your 24-word phrase." | 35 each |
| "Earn 0.5% daily, deposit now and watch it grow." | 25 (decimal daily return) |
| "Stake with us for APY 300% paid weekly." | 25 (unrealistic APY) |
| "Guaranteed passive income — deposit now to start earning daily." | 25 ("passive income" with scam context) |
| "Please pay the activation fee to withdraw your funds." | 20, withdrawal-fee only — not also pay-first (one act, one count) |
| "You must pay a fee to withdraw your balance." | 20, withdrawal-fee only |
| "Claim here: https://t.ly/abc123" | 14 (shortener hides the destination) |

## Manual test steps

1. Open `index.html` in a browser (no server, works offline). Disconnect
   from the network if you want to prove the offline claim.
2. Click each of the eight samples in turn; confirm the score ring, verdict,
   highlighted phrases and flag cards match the table above.
3. Paste each probe line above and confirm the expected score.
4. Paste a message containing HTML, e.g. `<b>seed phrase</b><script>alert(1)</script>`:
   it must render as inert text with highlights, never execute.
5. Check keyboard flow: Tab to the textarea, paste, press Ctrl/Cmd + Enter.
   Check the layout at a narrow (phone) width.
6. Click **Copy summary** after a check and paste somewhere to confirm the
   plain-text summary; click **Clear** and confirm the result resets.

## Re-running the engine in Node

The scoring engine is the part of the inline script above the `UI` section
comment. Extract it, evaluate it, and call `analyze(text)` / iterate
`SAMPLES`; each result has `score`, `flags` (with per-category `points` and
matched phrases) and `matches`. Also verify: JS syntax parses, zero Chinese
characters and zero external `src`/`href` references in `index.html`,
`README.md`, `SUBMISSION.md` and this file.

## Known limitations

- **Heuristic, not proof.** A low score means "no known tactics found", not
  "safe". Weights are hand-tuned against the samples and probes above; they
  are not statistically calibrated and there is no labelled corpus behind them.
- **English patterns.** Other languages, heavy slang and deliberate
  misspellings ("s33d phrase") can slip through.
- **Context-blind.** RedFlag reads words only — it cannot verify who sent a
  message, whether a channel is the real one, or whether a contract is
  malicious. A `t.me` or shortener link is a weak signal by design.
- **Slow-burn scams look clean.** Pig-butchering messages are friendly for
  weeks; RedFlag only catches the mentor/returns/deposit phrasing once it
  appears.
- **False positives remain possible.** A genuine announcement shouting
  "last chance, claim now!" will score points — arguably correctly, since it
  trains exactly the reflex scammers exploit.
