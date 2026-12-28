---
near_miss: "NM-4698"
symbol: "KEKIUS"
contract: "0xb80ddeAbdC37705D3049323dBE5bB5FC70bE1565"
detected_at: "2026-12-25T10:40:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/71=1.32 (need >=2)"
margin_diff: -0.676
margin_diff_pct: -33.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.547
max_drawdown_pct: -1.069
chg_30m_pct: 25.547
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.061
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4698 KEKIUS

Coin: [[KEKIUS-b80d1565]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/71=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $43,063 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/71=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.547%, max drawdown -1.069%, 30m change 25.547%, first touch TP, hypothetical exit TP 23.061% → WIN
