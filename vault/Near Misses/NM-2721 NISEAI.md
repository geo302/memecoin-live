---
near_miss: "NM-2721"
symbol: "NISEAI"
contract: "0x9644a8446376D5fD9Ace2d48a73f393E84685660"
detected_at: "2026-12-20T10:14:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 142/113=1.26 (need >=2)"
margin_diff: -0.743
margin_diff_pct: -37.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.916
max_drawdown_pct: -0.055
chg_30m_pct: -0.055
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.034
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2721 NISEAI

Coin: [[NISEAI-96445660]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 142/113=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +1025% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.71 (need >=0.82)
- [[Rule F3]] PASS: liq $33,278 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 142/113=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.916%, max drawdown -0.055%, 30m change -0.055%, first touch neither, hypothetical exit F6_TIME -2.034% → LOSS
