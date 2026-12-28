---
near_miss: "NM-4518"
symbol: "bOHM"
contract: "0x023A1e63cf3FBccBCD4AC963cC5Ed46Da07ACCcc"
detected_at: "2026-12-24T23:29:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1109/624=1.78 (need >=2)"
margin_diff: -0.223
margin_diff_pct: -11.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 146.999
max_drawdown_pct: -4.371
chg_30m_pct: 141.305
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.2
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4518 bOHM

Coin: [[bOHM-023acccc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1109/624=1.78 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +66.78% (need +50..+300), 1h +444% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.55 (need >=0.82)
- [[Rule F3]] PASS: liq $28,307 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1109/624=1.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 22.7%, hp no]

## 30-minute tracking
status done, max gain 146.999%, max drawdown -4.371%, 30m change 141.305%, first touch TP, hypothetical exit F6_TIME -0.2% → LOSS
