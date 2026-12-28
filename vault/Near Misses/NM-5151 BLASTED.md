---
near_miss: "NM-5151"
symbol: "BLASTED"
contract: "0x8163259648ec4c49C5a52D9492EFfBAB3f82BeB9"
detected_at: "2026-12-26T13:26:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.311
margin_diff_pct: -37.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.681
max_drawdown_pct: 0.0
chg_30m_pct: 27.681
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.158
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5151 BLASTED

Coin: [[BLASTED-8163beb9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $35,444 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/27=2.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.681%, max drawdown 0.0%, 30m change 27.681%, first touch TP, hypothetical exit TP 20.158% → WIN
