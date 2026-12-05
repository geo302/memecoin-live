---
near_miss: "NM-0061"
symbol: "Owhale"
contract: "0x5C55EdE3111D335223c0C4324E48cC1A7036b3d7"
detected_at: "2026-11-28T13:01:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 830/614=1.35 (need >=2.3)"
margin_diff: -0.948
margin_diff_pct: -41.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 668.682
max_drawdown_pct: 0.0
chg_30m_pct: 602.216
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 54.999
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0061 Owhale

Coin: [[Owhale-5c55b3d7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 830/614=1.35 (need >=2.3)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 10.96 (need >=0.82)
- [[Rule F3]] PASS: liq $40,223 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 830/614=1.35 (need >=2.3)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 668.682%, max drawdown 0.0%, 30m change 602.216%, first touch TP, hypothetical exit TP 54.999% → WIN
