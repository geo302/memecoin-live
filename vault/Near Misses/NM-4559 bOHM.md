---
near_miss: "NM-4559"
symbol: "bOHM"
contract: "0xb200000000000000000000869e7c4EB57E836dcc"
detected_at: "2026-12-25T01:56:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/61=1.61 (need >=2)"
margin_diff: -0.393
margin_diff_pct: -19.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 173.59
max_drawdown_pct: -17.962
chg_30m_pct: 156.539
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -11.799
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4559 bOHM

Coin: [[bOHM-b2006dcc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/61=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +68.26% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $46,205 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/61=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 173.59%, max drawdown -17.962%, 30m change 156.539%, first touch SL, hypothetical exit BREAKEVEN -11.799% → LOSS
