---
near_miss: "NM-4451"
symbol: "Kekius"
contract: "0xAe925B40B246a8713e9a840D44954E9a0A580086"
detected_at: "2026-12-24T19:46:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/50=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.787
max_drawdown_pct: 0.0
chg_30m_pct: 28.787
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.311
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4451 Kekius

Coin: [[Kekius-ae920086]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/50=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $40,199 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/50=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.787%, max drawdown 0.0%, 30m change 28.787%, first touch TP, hypothetical exit TP 22.311% → WIN
