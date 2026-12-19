---
near_miss: "NM-0153"
symbol: "Blep"
contract: "0x9244b5C166eF773629a4B3e3F060d5E8ec2f34BD"
detected_at: "2026-12-05T15:04:22-05:00"
failed_check: "F1"
failed_detail: "5m +14.32% (need +50..+150)"
margin_diff: -35.68
margin_diff_pct: -71.36
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.884
max_drawdown_pct: -21.994
chg_30m_pct: 4.815
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.115
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0153 Blep

Coin: [[Blep-924434bd]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +14.32% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +14.32% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 23.11 (need >=0.82)
- [[Rule F3]] PASS: liq $39,890 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 2369/948=2.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 24.884%, max drawdown -21.994%, 30m change 4.815%, first touch SL, hypothetical exit STOP -11.115% → LOSS
