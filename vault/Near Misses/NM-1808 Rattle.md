---
near_miss: "NM-1808"
symbol: "Rattle"
contract: "0xD582E199D2971c71b0E60716DCD51aEBb7681DBa"
detected_at: "2026-12-18T12:09:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/53=1.15 (need >=2)"
margin_diff: -0.849
margin_diff_pct: -42.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.273
max_drawdown_pct: 0.0
chg_30m_pct: 39.174
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.954
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1808 Rattle

Coin: [[Rattle-d5821dba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/53=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $33,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/53=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 47.273%, max drawdown 0.0%, 30m change 39.174%, first touch TP, hypothetical exit TP 40.954% → WIN
