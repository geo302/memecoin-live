---
near_miss: "NM-4028"
symbol: "BRO"
contract: "0x75048d9E257BFEAc481175fe372012F1C73E8Ab3"
detected_at: "2026-12-23T20:04:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/62=0.98 (need >=2)"
margin_diff: -1.016
margin_diff_pct: -50.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.004
max_drawdown_pct: 0.0
chg_30m_pct: 31.004
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.41
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4028 BRO

Coin: [[BRO-75048ab3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/62=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +118% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $33,771 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/62=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.004%, max drawdown 0.0%, 30m change 31.004%, first touch TP, hypothetical exit TP 28.41% → WIN
