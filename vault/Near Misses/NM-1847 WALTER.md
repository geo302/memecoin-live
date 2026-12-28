---
near_miss: "NM-1847"
symbol: "WALTER"
contract: "0x9AB22d5557A3938C34b358e06FaDEBfE827805d0"
detected_at: "2026-12-18T14:06:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/98=1.02 (need >=2)"
margin_diff: -0.98
margin_diff_pct: -49.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.749
max_drawdown_pct: 0.0
chg_30m_pct: 4.749
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.675
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1847 WALTER

Coin: [[WALTER-9ab205d0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/98=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $41,384 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/98=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.749%, max drawdown 0.0%, 30m change 4.749%, first touch neither, hypothetical exit F6_TIME 2.675% → WIN
