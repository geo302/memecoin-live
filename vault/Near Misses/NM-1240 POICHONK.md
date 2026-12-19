---
near_miss: "NM-1240"
symbol: "POICHONK"
contract: "0x1Cd91A6d71ca6c15ED84503Cad65D77Da9aed83F"
detected_at: "2026-12-16T22:53:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/63=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.275
max_drawdown_pct: 0.0
chg_30m_pct: 25.275
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.486
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1240 POICHONK

Coin: [[POICHONK-1cd9d83f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/63=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,730 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/63=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.275%, max drawdown 0.0%, 30m change 25.275%, first touch TP, hypothetical exit TP 19.486% → WIN
