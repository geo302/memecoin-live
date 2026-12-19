---
near_miss: "NM-0152"
symbol: "Blep"
contract: "0x9244b5C166eF773629a4B3e3F060d5E8ec2f34BD"
detected_at: "2026-12-05T14:34:04-05:00"
failed_check: "F1"
failed_detail: "5m +4.31% (need +50..+150)"
margin_diff: -45.69
margin_diff_pct: -91.38
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.539
max_drawdown_pct: -11.893
chg_30m_pct: 26.708
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.638
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0152 Blep

Coin: [[Blep-924434bd]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +4.31% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +4.31% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 23.56 (need >=0.82)
- [[Rule F3]] PASS: liq $34,538 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 2085/654=3.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 33.539%, max drawdown -11.893%, 30m change 26.708%, first touch SL, hypothetical exit STOP -13.638% → LOSS
