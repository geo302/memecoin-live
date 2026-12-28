---
near_miss: "NM-0844"
symbol: "DMR"
contract: "0xfAeFf04Ddda7D92283afD21F2F9BeeAc5FCaBAFA"
detected_at: "2026-12-15T15:10:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/63=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.929
max_drawdown_pct: -7.012
chg_30m_pct: -7.012
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.853
hypothetical_outcome: "LOSS"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0844 DMR

Coin: [[DMR-faefbafa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/63=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,936 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/63=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.929%, max drawdown -7.012%, 30m change -7.012%, first touch neither, hypothetical exit F6_TIME -8.853% → LOSS
