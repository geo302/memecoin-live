---
near_miss: "NM-1295"
symbol: "WEE"
contract: "0x9d603149101E237C0946Abd3f05e7FC74DEd6d07"
detected_at: "2026-12-17T03:02:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/78=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.211
chg_30m_pct: -6.211
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.068
hypothetical_outcome: "LOSS"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1295 WEE

Coin: [[WEE-9d606d07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/78=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $34,804 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/78=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.211%, 30m change -6.211%, first touch neither, hypothetical exit F6_TIME -8.068% → LOSS
