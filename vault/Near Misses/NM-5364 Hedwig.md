---
near_miss: "NM-5364"
symbol: "Hedwig"
contract: "0xD080F999b62c847084450772a5CBC4233F0c55df"
detected_at: "2026-12-27T00:49:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.157
margin_diff_pct: -19.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.502
max_drawdown_pct: -1.422
chg_30m_pct: 21.502
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.096
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5364 Hedwig

Coin: [[Hedwig-d08055df]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $40,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 82/34=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.502%, max drawdown -1.422%, 30m change 21.502%, first touch TP, hypothetical exit TP 19.096% → WIN
