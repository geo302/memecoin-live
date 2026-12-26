---
near_miss: "NM-1317"
symbol: "ADM"
contract: "0x9ec77Cd63c3dc71d7A03f28Fc28B808D9950028C"
detected_at: "2026-12-17T04:36:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/70=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.692
max_drawdown_pct: -3.877
chg_30m_pct: 7.692
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.56
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1317 ADM

Coin: [[ADM-9ec7028c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/70=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,109 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/70=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.692%, max drawdown -3.877%, 30m change 7.692%, first touch neither, hypothetical exit F6_TIME 5.56% → WIN
