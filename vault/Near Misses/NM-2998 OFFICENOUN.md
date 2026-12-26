---
near_miss: "NM-2998"
symbol: "OFFICENOUN"
contract: "0x10128D3E6cAcC634Ed482c941B7c6792d0c05b22"
detected_at: "2026-12-21T01:29:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/66=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.357
max_drawdown_pct: 0.0
chg_30m_pct: 16.929
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.934
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2998 OFFICENOUN

Coin: [[OFFICENOUN-10125b22]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/66=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $35,771 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/66=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.357%, max drawdown 0.0%, 30m change 16.929%, first touch TP, hypothetical exit TP 19.934% → WIN
