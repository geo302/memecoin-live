---
near_miss: "NM-0075"
symbol: "YGG"
contract: "0x975FB8FEC8D3b7f833d44df9B94a6a82C064A19b"
detected_at: "2026-11-30T06:02:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.25 (need >=0.82)"
margin_diff: -0.566
margin_diff_pct: -69.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 95.115
max_drawdown_pct: -55.496
chg_30m_pct: 95.115
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -56.377
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0075 YGG

Coin: [[YGG-975fa19b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.25 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.25 (need >=0.82)
- [[Rule F3]] PASS: liq $35,291 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 29/3=9.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 95.115%, max drawdown -55.496%, 30m change 95.115%, first touch SL, hypothetical exit STOP -56.377% → LOSS
