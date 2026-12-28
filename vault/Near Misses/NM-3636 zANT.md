---
near_miss: "NM-3636"
symbol: "zANT"
contract: "0xB65EAc2176ccc3312D77A042085d705c35693236"
detected_at: "2026-12-22T19:03:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/62=1.27 (need >=2)"
margin_diff: -0.726
margin_diff_pct: -36.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.148
max_drawdown_pct: 0.0
chg_30m_pct: 10.966
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.769
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3636 zANT

Coin: [[zANT-b65e3236]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/62=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $40,475 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/62=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.148%, max drawdown 0.0%, 30m change 10.966%, first touch neither, hypothetical exit TIME_30M 8.769% → WIN
