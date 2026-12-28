---
near_miss: "NM-3637"
symbol: "zANT"
contract: "0xCbfB5Cf824F9c7B26e8236F00346C28EAAb9BeA7"
detected_at: "2026-12-22T19:09:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/79=1.14 (need >=2)"
margin_diff: -0.861
margin_diff_pct: -43.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.529
max_drawdown_pct: 0.0
chg_30m_pct: 1.882
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.135
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3637 zANT

Coin: [[zANT-cbfbbea7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/79=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $39,706 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/79=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.529%, max drawdown 0.0%, 30m change 1.882%, first touch neither, hypothetical exit F6_TIME -0.135% → LOSS
