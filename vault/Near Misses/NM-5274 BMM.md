---
near_miss: "NM-5274"
symbol: "BMM"
contract: "0x8930945e7bC5B3FE94FCC3217165a553515EE143"
detected_at: "2026-12-26T19:32:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.54 (need >=0.82)"
margin_diff: -0.278
margin_diff_pct: -33.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 73.598
max_drawdown_pct: 0.0
chg_30m_pct: 73.598
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.098
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5274 BMM

Coin: [[BMM-8930e143]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.54 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.54 (need >=0.82)
- [[Rule F3]] PASS: liq $34,962 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/29=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 73.598%, max drawdown 0.0%, 30m change 73.598%, first touch TP, hypothetical exit TP 28.098% → WIN
