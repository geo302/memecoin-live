---
near_miss: "NM-5099"
symbol: "GrokPod"
contract: "0x79dcDb5965867cf6930Ec37EebEA45daE7e7a156"
detected_at: "2026-12-26T10:29:59-05:00"
failed_check: "F1"
failed_detail: "5m +306% (need +50..+300), 1h +306% (need <= +3500)"
margin_diff: 6.0
margin_diff_pct: 2.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.988
max_drawdown_pct: -16.948
chg_30m_pct: 4.988
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.592
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5099 GrokPod

Coin: [[GrokPod-79dca156]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +306% (need +50..+300), 1h +306% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +306% (need +50..+300), 1h +306% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $20,659 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/21=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.988%, max drawdown -16.948%, 30m change 4.988%, first touch SL, hypothetical exit STOP -18.592% → LOSS
