---
near_miss: "NM-0532"
symbol: "BlueDraft"
contract: "0x8c4F034CCcf6896AC5e1ba66135E38Cc8dAC8953"
detected_at: "2026-12-12T20:33:21-05:00"
failed_check: "F1"
failed_detail: "5m +573% (need +50..+300), 1h +573% (need <= +3500)"
margin_diff: 273.0
margin_diff_pct: 91.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.465
max_drawdown_pct: -8.287
chg_30m_pct: 3.465
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.416
hypothetical_outcome: "WIN"
smart_wallet_count: 8
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0532 BlueDraft

Coin: [[BlueDraft-8c4f8953]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +573% (need +50..+300), 1h +573% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +573% (need +50..+300), 1h +573% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $24,699 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/31=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.465%, max drawdown -8.287%, 30m change 3.465%, first touch neither, hypothetical exit F6_TIME 1.416% → WIN
