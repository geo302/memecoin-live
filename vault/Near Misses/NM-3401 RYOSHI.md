---
near_miss: "NM-3401"
symbol: "RYOSHI"
contract: "0xF63B3cE1582C665e26750cc9aaCCDE877C2a36ed"
detected_at: "2026-12-22T04:18:52-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.218
margin_diff_pct: -26.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 279.102
max_drawdown_pct: -23.655
chg_30m_pct: 264.138
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -13.355
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3401 RYOSHI

Coin: [[RYOSHI-f63b36ed]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $29,466 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 104/32=3.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 279.102%, max drawdown -23.655%, 30m change 264.138%, first touch SL, hypothetical exit BREAKEVEN -13.355% → LOSS
