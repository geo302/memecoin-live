---
near_miss: "NM-0335"
symbol: "你好"
contract: "0x3964e030B2aEB72c7a701421bF935477DEF6d777"
detected_at: "2026-12-09T11:33:56-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.207
margin_diff_pct: -25.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.724
max_drawdown_pct: 0.0
chg_30m_pct: 9.724
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.551
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0335 coin

Coin: [[coin-3964d777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +98.94% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,902 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/43=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.724%, max drawdown 0.0%, 30m change 9.724%, first touch neither, hypothetical exit F6_TIME 7.551% → WIN
