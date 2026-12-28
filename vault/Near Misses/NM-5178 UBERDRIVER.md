---
near_miss: "NM-5178"
symbol: "UBERDRIVER"
contract: "0x549f881704Cd1dC45b187809D4C0E0B8944c429b"
detected_at: "2026-12-26T14:39:02-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.32
margin_diff_pct: -39.02
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.442
max_drawdown_pct: 0.0
chg_30m_pct: 26.442
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.938
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5178 UBERDRIVER

Coin: [[UBERDRIVER-549f429b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $35,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/27=2.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.442%, max drawdown 0.0%, 30m change 26.442%, first touch TP, hypothetical exit TP 23.938% → WIN
