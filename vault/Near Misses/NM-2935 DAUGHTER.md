---
near_miss: "NM-2935"
symbol: "DAUGHTER"
contract: "0xB15F851C0940E8ebb8266780e7B466BcC03981bA"
detected_at: "2026-12-20T20:55:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/47=1.34 (need >=2)"
margin_diff: -0.66
margin_diff_pct: -33.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.965
max_drawdown_pct: 0.0
chg_30m_pct: 40.965
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.173
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2935 DAUGHTER

Coin: [[DAUGHTER-b15f81ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/47=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,704 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/47=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.965%, max drawdown 0.0%, 30m change 40.965%, first touch TP, hypothetical exit TP 38.173% → WIN
