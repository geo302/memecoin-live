---
near_miss: "NM-0881"
symbol: "DMR"
contract: "0x8f745B5985fD09afeAf0F693d4b4bcc94E783257"
detected_at: "2026-12-15T18:13:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/79=1.03 (need >=2)"
margin_diff: -0.975
margin_diff_pct: -48.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.934
max_drawdown_pct: 0.0
chg_30m_pct: 39.934
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.163
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0881 DMR

Coin: [[DMR-8f743257]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/79=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $31,904 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/79=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.934%, max drawdown 0.0%, 30m change 39.934%, first touch TP, hypothetical exit TP 37.163% → WIN
