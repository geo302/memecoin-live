---
near_miss: "NM-0118"
symbol: "CRA"
contract: "0x1684E07edCb21d24a212eaFe9f25eBBbA9475CDC"
detected_at: "2026-12-03T22:30:08-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.57 (need >=0.82)"
margin_diff: -0.248
margin_diff_pct: -30.24
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.031
max_drawdown_pct: 0.0
chg_30m_pct: 58.031
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.388
hypothetical_outcome: "WIN"
smart_wallet_count: 5
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0118 CRA

Coin: [[CRA-16845cdc]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.57 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.57 (need >=0.82)
- [[Rule F3]] PASS: liq $30,401 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 35/10=3.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.031%, max drawdown 0.0%, 30m change 58.031%, first touch TP, hypothetical exit TP 38.388% → WIN
