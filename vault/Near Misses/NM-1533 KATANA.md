---
near_miss: "NM-1533"
symbol: "KATANA"
contract: "0x0a1d9fA20fE5f9810386C7f440CF60ccF82f82a5"
detected_at: "2026-12-17T17:13:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/58=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.953
max_drawdown_pct: 0.0
chg_30m_pct: 27.953
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.544
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1533 KATANA

Coin: [[KATANA-0a1d82a5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/58=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,096 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/58=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.953%, max drawdown 0.0%, 30m change 27.953%, first touch TP, hypothetical exit TP 24.544% → WIN
