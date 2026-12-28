---
near_miss: "NM-2742"
symbol: "KIN3TIQ"
contract: "0x9d8F7E081c2BF2a6b341B0aD0Bb28DdfFF86820a"
detected_at: "2026-12-20T11:12:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/66=1.05 (need >=2)"
margin_diff: -0.955
margin_diff_pct: -47.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.463
max_drawdown_pct: -4.79
chg_30m_pct: 29.463
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.899
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2742 KIN3TIQ

Coin: [[KIN3TIQ-9d8f820a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/66=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,709 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/66=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.463%, max drawdown -4.79%, 30m change 29.463%, first touch TP, hypothetical exit TP 26.899% → WIN
