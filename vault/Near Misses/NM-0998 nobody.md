---
near_miss: "NM-0998"
symbol: "nobody"
contract: "0x430a329b28820D07f38b66fE4155B495D4c33D96"
detected_at: "2026-12-16T03:10:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/73=1.07 (need >=2)"
margin_diff: -0.932
margin_diff_pct: -46.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.815
max_drawdown_pct: 0.0
chg_30m_pct: 28.815
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.264
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0998 nobody

Coin: [[nobody-430a3d96]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/73=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $32,085 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/73=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.815%, max drawdown 0.0%, 30m change 28.815%, first touch TP, hypothetical exit TP 26.264% → WIN
