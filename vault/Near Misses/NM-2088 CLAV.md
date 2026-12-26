---
near_miss: "NM-2088"
symbol: "CLAV"
contract: "0xE166C48C30985298dbAd76640542eD2cbc097C85"
detected_at: "2026-12-19T01:53:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/62=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.035
max_drawdown_pct: 0.0
chg_30m_pct: 23.035
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.599
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2088 CLAV

Coin: [[CLAV-e1667c85]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/62=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,614 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/62=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.035%, max drawdown 0.0%, 30m change 23.035%, first touch TP, hypothetical exit TP 20.599% → WIN
