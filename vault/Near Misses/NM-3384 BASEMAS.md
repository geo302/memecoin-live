---
near_miss: "NM-3384"
symbol: "BASEMAS"
contract: "0xb20000000000000000000007bF17272ef67f5a40"
detected_at: "2026-12-22T03:27:06-05:00"
failed_check: "F1"
failed_detail: "5m +10.19% (need +50..+300), 1h +285% (need <= +3500)"
margin_diff: -39.81
margin_diff_pct: -79.62
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.896
max_drawdown_pct: -47.245
chg_30m_pct: -21.498
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.393
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3384 BASEMAS

Coin: [[BASEMAS-b2005a40]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.19% (need +50..+300), 1h +285% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +10.19% (need +50..+300), 1h +285% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $21,126 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 213/94=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 43.896%, max drawdown -47.245%, 30m change -21.498%, first touch SL, hypothetical exit STOP -12.393% → LOSS
