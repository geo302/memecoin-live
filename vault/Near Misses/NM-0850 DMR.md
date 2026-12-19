---
near_miss: "NM-0850"
symbol: "DMR"
contract: "0x473A2a01eCaB2f4636c9028306b718dCacC8Fe92"
detected_at: "2026-12-15T15:34:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/69=1.09 (need >=2)"
margin_diff: -0.913
margin_diff_pct: -45.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.707
max_drawdown_pct: 0.0
chg_30m_pct: 22.707
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.277
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0850 DMR

Coin: [[DMR-473afe92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/69=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $33,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/69=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.707%, max drawdown 0.0%, 30m change 22.707%, first touch TP, hypothetical exit TP 20.277% → WIN
