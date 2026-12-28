---
near_miss: "NM-0837"
symbol: "potato"
contract: "0x3ce59d1150147Ed9edB16E0bD8b3fab43B0A9164"
detected_at: "2026-12-15T14:34:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.812
max_drawdown_pct: 0.0
chg_30m_pct: 27.192
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.027
hypothetical_outcome: "WIN"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0837 potato

Coin: [[potato-3ce59164]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $30,993 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.812%, max drawdown 0.0%, 30m change 27.192%, first touch TP, hypothetical exit TP 21.027% → WIN
