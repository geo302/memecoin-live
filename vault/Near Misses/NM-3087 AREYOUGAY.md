---
near_miss: "NM-3087"
symbol: "AREYOUGAY"
contract: "0x00CFDC9126C8401cfb8660b7E7a02be8109d6470"
detected_at: "2026-12-21T08:37:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/92=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.82
max_drawdown_pct: 0.0
chg_30m_pct: 3.82
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.764
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3087 AREYOUGAY

Coin: [[AREYOUGAY-00cf6470]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/92=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $40,978 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/92=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.82%, max drawdown 0.0%, 30m change 3.82%, first touch neither, hypothetical exit F6_TIME 1.764% → WIN
