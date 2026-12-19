---
near_miss: "NM-1263"
symbol: "NEMOCHONK"
contract: "0xD33162DBC9a05D423942CebaCC3b960BaE11a146"
detected_at: "2026-12-17T00:43:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/66=1.11 (need >=2)"
margin_diff: -0.894
margin_diff_pct: -44.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.074
max_drawdown_pct: 0.0
chg_30m_pct: 45.074
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.202
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1263 NEMOCHONK

Coin: [[NEMOCHONK-d331a146]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/66=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/66=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.074%, max drawdown 0.0%, 30m change 45.074%, first touch TP, hypothetical exit TP 42.202% → WIN
