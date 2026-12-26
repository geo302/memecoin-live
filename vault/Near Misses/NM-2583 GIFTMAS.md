---
near_miss: "NM-2583"
symbol: "GIFTMAS"
contract: "0x74E0808FAD7C4cAbA112B50dD0477153BD024FAC"
detected_at: "2026-12-20T02:44:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 137/101=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.772
max_drawdown_pct: 0.0
chg_30m_pct: 0.384
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.604
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2583 GIFTMAS

Coin: [[GIFTMAS-74e04fac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 137/101=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +1019% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.81 (need >=0.82)
- [[Rule F3]] PASS: liq $33,703 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 137/101=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.772%, max drawdown 0.0%, 30m change 0.384%, first touch neither, hypothetical exit F6_TIME -1.604% → LOSS
