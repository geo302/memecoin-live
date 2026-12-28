---
near_miss: "NM-0536"
symbol: "IRA"
contract: "0x898385003fbe4E82c88bf0a010492695aFfACFDc"
detected_at: "2026-12-12T21:13:35-05:00"
failed_check: "F1"
failed_detail: "5m +554% (need +50..+300), 1h +554% (need <= +3500)"
margin_diff: 254.0
margin_diff_pct: 84.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.55
max_drawdown_pct: -2.423
chg_30m_pct: -1.187
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.144
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0536 IRA

Coin: [[IRA-8983cfdc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +554% (need +50..+300), 1h +554% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +554% (need +50..+300), 1h +554% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $24,377 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/31=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.55%, max drawdown -2.423%, 30m change -1.187%, first touch neither, hypothetical exit F6_TIME -3.144% → LOSS
