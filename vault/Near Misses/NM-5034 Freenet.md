---
near_miss: "NM-5034"
symbol: "Freenet"
contract: "0xF0442Fcea745CcfaDCE9291b570617CBE5aAc1c1"
detected_at: "2026-12-26T06:16:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/50=1.40 (need >=2)"
margin_diff: -0.6
margin_diff_pct: -30.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.63
max_drawdown_pct: 0.0
chg_30m_pct: 31.1
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.983
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5034 Freenet

Coin: [[Freenet-f044c1c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/50=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,236 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/50=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.63%, max drawdown 0.0%, 30m change 31.1%, first touch TP, hypothetical exit TP 30.983% → WIN
