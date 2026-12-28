---
near_miss: "NM-1036"
symbol: "Matrioshka"
contract: "0xb214787E5793A92e5E30c5C1E1C40aA817Ee7d06"
detected_at: "2026-12-16T06:14:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/67=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.623
max_drawdown_pct: 0.0
chg_30m_pct: 11.623
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.413
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1036 Matrioshka

Coin: [[Matrioshka-b2147d06]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/67=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,119 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/67=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.623%, max drawdown 0.0%, 30m change 11.623%, first touch neither, hypothetical exit TIME_30M 9.413% → WIN
