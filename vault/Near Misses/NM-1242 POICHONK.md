---
near_miss: "NM-1242"
symbol: "POICHONK"
contract: "0x895df22fE0F91e548bAbC6aD2B08A12658359729"
detected_at: "2026-12-16T23:00:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/59=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.281
max_drawdown_pct: 0.0
chg_30m_pct: 54.281
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.91
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1242 POICHONK

Coin: [[POICHONK-895d9729]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/59=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $30,922 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/59=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.281%, max drawdown 0.0%, 30m change 54.281%, first touch TP, hypothetical exit TP 44.91% → WIN
