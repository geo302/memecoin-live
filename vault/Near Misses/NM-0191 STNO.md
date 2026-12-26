---
near_miss: "NM-0191"
symbol: "STNO"
contract: "0x8F261f1bF089DbD7f7Cb77D70B1E6f3B8F83a777"
detected_at: "2026-12-07T08:44:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.187
margin_diff_pct: -22.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.933
chg_30m_pct: -2.933
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.855
hypothetical_outcome: "LOSS"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0191 STNO

Coin: [[STNO-8f26a777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +80.4% (need +50..+300), 1h +313% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $23,710 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 102/46=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.933%, 30m change -2.933%, first touch neither, hypothetical exit F6_TIME -4.855% → LOSS
