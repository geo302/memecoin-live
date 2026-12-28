---
near_miss: "NM-0852"
symbol: "DMR"
contract: "0x3a23397d1368c16ceB04DB583A6BD0a5fba0eDf1"
detected_at: "2026-12-15T15:46:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/70=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.4
chg_30m_pct: -3.456
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.367
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0852 DMR

Coin: [[DMR-3a23edf1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/70=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,920 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/70=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.4%, 30m change -3.456%, first touch neither, hypothetical exit F6_TIME -5.367% → LOSS
