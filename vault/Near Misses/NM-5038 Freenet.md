---
near_miss: "NM-5038"
symbol: "Freenet"
contract: "0x752B3FF23680660c58Bfae898940354Bb141fAC2"
detected_at: "2026-12-26T06:33:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/64=1.33 (need >=2)"
margin_diff: -0.672
margin_diff_pct: -33.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.965
max_drawdown_pct: 0.0
chg_30m_pct: 30.965
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.371
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5038 Freenet

Coin: [[Freenet-752bfac2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/64=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $42,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/64=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.965%, max drawdown 0.0%, 30m change 30.965%, first touch TP, hypothetical exit TP 28.371% → WIN
