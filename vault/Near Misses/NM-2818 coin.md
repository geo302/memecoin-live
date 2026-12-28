---
near_miss: "NM-2818"
symbol: "π"
contract: "0x65AEDD4530e364DF4Cfc807512466bef5728BdDe"
detected_at: "2026-12-20T14:35:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 135/112=1.21 (need >=2)"
margin_diff: -0.795
margin_diff_pct: -39.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.458
max_drawdown_pct: -14.303
chg_30m_pct: 4.458
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.0
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2818 coin

Coin: [[coin-65aebdde]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 135/112=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +887% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.26 (need >=0.82)
- [[Rule F3]] PASS: liq $31,672 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 135/112=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.458%, max drawdown -14.303%, 30m change 4.458%, first touch SL, hypothetical exit STOP -16.0% → LOSS
