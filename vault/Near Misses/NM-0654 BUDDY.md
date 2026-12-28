---
near_miss: "NM-0654"
symbol: "BUDDY"
contract: "0x801A400161381e6a9e92D3C17A46FD36500b748F"
detected_at: "2026-12-13T18:08:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/47=1.57 (need >=2)"
margin_diff: -0.426
margin_diff_pct: -21.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0654 BUDDY

Coin: [[BUDDY-801a748f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/47=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +93.72% (need +50..+300), 1h +630% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $25,933 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/47=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 0.1%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
