---
near_miss: "NM-2028"
symbol: "Santa"
contract: "0xe4b02110504C3B91f1F0995e7B4217B9D8961b52"
detected_at: "2026-12-18T23:24:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/77=0.97 (need >=2)"
margin_diff: -1.026
margin_diff_pct: -51.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.645
max_drawdown_pct: 0.0
chg_30m_pct: 23.39
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.098
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2028 Santa

Coin: [[Santa-e4b01b52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/77=0.97 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $35,563 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/77=0.97 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.645%, max drawdown 0.0%, 30m change 23.39%, first touch TP, hypothetical exit TP 26.098% → WIN
