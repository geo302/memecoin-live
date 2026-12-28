---
near_miss: "NM-5126"
symbol: "ATTENTION"
contract: "0x286e73df2b3e5aa7691ca854c5a9be898ed088bb"
detected_at: "2026-12-26T12:06:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.82 (need >=0.82)"
margin_diff: -0.002
margin_diff_pct: -0.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.42
max_drawdown_pct: -11.901
chg_30m_pct: 19.42
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.645
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5126 ATTENTION

Coin: [[ATTENTION-286e88bb]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.82 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +202.32% (need +50..+300), 1h +202.32% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,055 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/39=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.42%, max drawdown -11.901%, 30m change 19.42%, first touch SL, hypothetical exit STOP -13.645% → LOSS
