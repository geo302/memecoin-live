---
near_miss: "NM-4292"
symbol: "ANTSCI"
contract: "0xB200000000000000000000fa1249C22914BbD3be"
detected_at: "2026-12-24T10:32:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 278/210=1.32 (need >=2)"
margin_diff: -0.676
margin_diff_pct: -33.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.727
max_drawdown_pct: -31.03
chg_30m_pct: -17.332
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.174
hypothetical_outcome: "LOSS"
smart_wallet_count: 77
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4292 ANTSCI

Coin: [[ANTSCI-b200d3be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 278/210=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +66.06% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.74 (need >=0.82)
- [[Rule F3]] PASS: liq $77,832 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 278/210=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 1.727%, max drawdown -31.03%, 30m change -17.332%, first touch SL, hypothetical exit STOP -15.174% → LOSS
