---
near_miss: "NM-4751"
symbol: "TAPP"
contract: "0x67356271d19c6b6e882A834127eAAFb099273c1b"
detected_at: "2026-12-25T14:56:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/40=1.43 (need >=2)"
margin_diff: -0.575
margin_diff_pct: -28.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.292
max_drawdown_pct: 0.0
chg_30m_pct: 49.292
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.357
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4751 TAPP

Coin: [[TAPP-67353c1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/40=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,644 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/40=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.292%, max drawdown 0.0%, 30m change 49.292%, first touch TP, hypothetical exit TP 25.357% → WIN
