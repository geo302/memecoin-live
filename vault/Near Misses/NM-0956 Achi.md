---
near_miss: "NM-0956"
symbol: "Achi"
contract: "0x61F076cD7475519B26E1378aeA5C9C832F407618"
detected_at: "2026-12-16T00:24:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/72=1.15 (need >=2)"
margin_diff: -0.847
margin_diff_pct: -42.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.782
max_drawdown_pct: 0.0
chg_30m_pct: 35.782
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.093
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0956 Achi

Coin: [[Achi-61f07618]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/72=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,473 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/72=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.782%, max drawdown 0.0%, 30m change 35.782%, first touch TP, hypothetical exit TP 33.093% → WIN
