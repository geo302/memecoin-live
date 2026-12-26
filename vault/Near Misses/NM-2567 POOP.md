---
near_miss: "NM-2567"
symbol: "POOP"
contract: "0xBa44A9A1D0a4A32D44A4559fd85fD9F851Af7Eaa"
detected_at: "2026-12-20T02:04:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 140/110=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.275
max_drawdown_pct: -6.824
chg_30m_pct: -1.211
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.167
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2567 POOP

Coin: [[POOP-ba447eaa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 140/110=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +1014% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.02 (need >=0.82)
- [[Rule F3]] PASS: liq $33,520 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 140/110=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.275%, max drawdown -6.824%, 30m change -1.211%, first touch neither, hypothetical exit F6_TIME -3.167% → LOSS
