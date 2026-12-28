---
near_miss: "NM-5316"
symbol: "5chan"
contract: "0x92C132Cff9dFD17A0E5787C703f82b967Ad5A2B6"
detected_at: "2026-12-26T22:06:26-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.189
margin_diff_pct: -23.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.218
max_drawdown_pct: 0.0
chg_30m_pct: 59.218
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.186
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5316 5chan

Coin: [[5chan-92c1a2b6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $38,149 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/35=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.218%, max drawdown 0.0%, 30m change 59.218%, first touch TP, hypothetical exit TP 38.186% → WIN
