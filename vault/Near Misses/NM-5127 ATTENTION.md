---
near_miss: "NM-5127"
symbol: "ATTENTION"
contract: "0xb58d0b6a15121f6b8d0a6b81322b61a3bcb022b1"
detected_at: "2026-12-26T12:08:34-05:00"
failed_check: "F3"
failed_detail: "liq $17,709 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2291
margin_diff_pct: -11.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 106.16
max_drawdown_pct: 0.0
chg_30m_pct: 106.16
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 102.077
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5127 ATTENTION

Coin: [[ATTENTION-b58d22b1]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,709 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +207.66% (need +50..+300), 1h +207.66% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,709 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 51/20=2.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 106.16%, max drawdown 0.0%, 30m change 106.16%, first touch TP, hypothetical exit TP 102.077% → WIN
