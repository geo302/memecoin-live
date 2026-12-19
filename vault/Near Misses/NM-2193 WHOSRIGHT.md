---
near_miss: "NM-2193"
symbol: "WHOSRIGHT"
contract: "0x0Ab698f9E31b46dBD302db4d7a1B9FA8596CcF96"
detected_at: "2026-12-19T06:54:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/71=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 28.413
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.87
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2193 WHOSRIGHT

Coin: [[WHOSRIGHT-0ab6cf96]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/71=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/71=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 4.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status tracking, max gain 28.413%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 25.87% → tracking
