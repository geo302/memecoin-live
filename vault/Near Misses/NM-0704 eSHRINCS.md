---
near_miss: "NM-0704"
symbol: "eSHRINCS"
contract: "0xb20000000000000000000087498143DfA3F154af"
detected_at: "2026-12-14T06:02:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.42
margin_diff_pct: -51.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 121.911
max_drawdown_pct: -11.433
chg_30m_pct: 83.344
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.187
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0704 eSHRINCS

Coin: [[eSHRINCS-b20054af]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $28,203 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 33/15=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 121.911%, max drawdown -11.433%, 30m change 83.344%, first touch SL, hypothetical exit STOP -13.187% → LOSS
