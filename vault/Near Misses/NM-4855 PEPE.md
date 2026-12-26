---
near_miss: "NM-4855"
symbol: "PEPE++"
contract: "0x8588Ba121F04C92c9361bcC9f8e4ECaEBB861e26"
detected_at: "2026-12-25T20:44:54-05:00"
failed_check: "F1"
failed_detail: "5m +9.24% (need +50..+300), 1h +295% (need <= +3500)"
margin_diff: -40.76
margin_diff_pct: -81.52
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.844
max_drawdown_pct: -1.325
chg_30m_pct: 26.544
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.891
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-4855 PEPE

Coin: [[PEPE-85881e26]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +9.24% (need +50..+300), 1h +295% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +9.24% (need +50..+300), 1h +295% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $47,247 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 134/55=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 51.844%, max drawdown -1.325%, 30m change 26.544%, first touch TP, hypothetical exit TP 18.891% → WIN
