---
near_miss: "NM-1031"
symbol: "GPU"
contract: "0x3cAC85DFf5D98d63F60aDBA43c3Da69D7eC74c09"
detected_at: "2026-12-16T05:49:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/61=1.30 (need >=2)"
margin_diff: -0.705
margin_diff_pct: -35.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.897
max_drawdown_pct: 0.0
chg_30m_pct: 33.897
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.246
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1031 GPU

Coin: [[GPU-3cac4c09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/61=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,834 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/61=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.897%, max drawdown 0.0%, 30m change 33.897%, first touch TP, hypothetical exit TP 31.246% → WIN
