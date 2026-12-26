---
near_miss: "NM-4921"
symbol: "FMM"
contract: "0xeB9FCeeF805Ae682924d36892D6B01171a5c50E7"
detected_at: "2026-12-25T23:54:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/80=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.165
max_drawdown_pct: -4.971
chg_30m_pct: 35.165
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.488
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4921 FMM

Coin: [[FMM-eb9f50e7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/80=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.31 (need >=0.82)
- [[Rule F3]] PASS: liq $42,376 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/80=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.165%, max drawdown -4.971%, 30m change 35.165%, first touch TP, hypothetical exit TP 32.488% → WIN
