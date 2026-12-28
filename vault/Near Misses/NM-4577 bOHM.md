---
near_miss: "NM-4577"
symbol: "bOHM"
contract: "0xb200000000000000000000869e7c4EB57E836dcc"
detected_at: "2026-12-25T03:03:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 578/461=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.785
max_drawdown_pct: -31.645
chg_30m_pct: -20.695
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.002
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4577 bOHM

Coin: [[bOHM-b2006dcc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 578/461=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +55.27% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.36 (need >=0.82)
- [[Rule F3]] PASS: liq $116,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 578/461=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 1.785%, max drawdown -31.645%, 30m change -20.695%, first touch SL, hypothetical exit STOP -19.002% → LOSS
