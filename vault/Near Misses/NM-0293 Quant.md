---
near_miss: "NM-0293"
symbol: "Quant"
contract: "0x18adF6F04C018815Ac15Ee7725F67146bF982777"
detected_at: "2026-12-08T12:44:21-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.209
margin_diff_pct: -25.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.712
max_drawdown_pct: 0.0
chg_30m_pct: 10.712
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.52
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0293 Quant

Coin: [[Quant-18ad2777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,339 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/45=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 10.7%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 10.712%, max drawdown 0.0%, 30m change 10.712%, first touch neither, hypothetical exit F6_TIME 8.52% → WIN
