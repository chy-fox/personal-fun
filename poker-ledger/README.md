# Poker night ledger

A single-file app for running a house Texas Hold'em game: buy-ins, rebuys,
cash-outs, and who owes whom at the end of the night.

Open `poker-ledger.html` in a browser. No install, no build, no server, no
network calls — everything is stored in that browser's local storage. Add it to
a phone home screen and it behaves like a native app at the table.

## What it does

- **Buy-ins and rebuys** — one tap at the table stake, or any custom amount.
- **Cash-outs** — count the stack by denomination or type the total, and record
  whether they settled in cash, Venmo, or a method you add.
- **Reconciliation** — tracks money in against money out and tells you exactly
  how far off the table is if chips have gone missing.
- **Settle up** — either the fewest possible direct payments, or everything
  routed through one banker so only one person handles cash.
- **Blinds and chip stacks** — enter the blinds and buy-in and it works out
  which chip colour is worth what, how many of each go in a starting stack, and
  how many chips to bring for the whole night.
- **Past games** — every finished game is saved with its buy-ins, payouts and
  notes, and can be re-run with the same players in one tap.

Money is held in integer cents throughout, so nothing drifts over a long night
of rebuys.
