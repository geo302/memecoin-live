---
near_miss: "NM-4700"
symbol: "KEKIUS"
contract: "0x108A032288707C34b746F40e89D230B9AC9efc2a"
detected_at: "2026-12-25T10:55:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/63=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.291
max_drawdown_pct: 0.0
chg_30m_pct: 4.91
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.85
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4700 KEKIUS

Coin: [[KEKIUS-108afc2a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/63=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $37,733 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/63=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.291%, max drawdown 0.0%, 30m change 4.91%, first touch TP, hypothetical exit TP 20.85% → WIN
