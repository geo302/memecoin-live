---
near_miss: "NM-0555"
symbol: "NWB"
contract: "0x04584731c940Fd8f0876Bd0e53260E6459Cda8E5"
detected_at: "2026-12-13T00:03:56-05:00"
failed_check: "F1"
failed_detail: "5m +488% (need +50..+300), 1h +488% (need <= +3500)"
margin_diff: 188.0
margin_diff_pct: 62.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.339
max_drawdown_pct: -1.422
chg_30m_pct: 6.42
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.313
hypothetical_outcome: "WIN"
smart_wallet_count: 2
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0555 NWB

Coin: [[NWB-0458a8e5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +488% (need +50..+300), 1h +488% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +488% (need +50..+300), 1h +488% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $23,373 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/28=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.339%, max drawdown -1.422%, 30m change 6.42%, first touch neither, hypothetical exit F6_TIME 4.313% → WIN
