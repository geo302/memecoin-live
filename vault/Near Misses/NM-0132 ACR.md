---
near_miss: "NM-0132"
symbol: "ACR"
contract: "0xfC4ab399574e0948C29c0E2Ed81F144cB351df3B"
detected_at: "2026-12-04T12:28:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/71=1.37 (need >=2)"
margin_diff: -0.634
margin_diff_pct: -31.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.552
max_drawdown_pct: -11.856
chg_30m_pct: 19.627
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.602
hypothetical_outcome: "LOSS"
smart_wallet_count: 50
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0132 ACR

Coin: [[ACR-fc4adf3b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/71=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.05% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $55,492 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/71=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 19.7%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 53.552%, max drawdown -11.856%, 30m change 19.627%, first touch SL, hypothetical exit STOP -13.602% → LOSS
