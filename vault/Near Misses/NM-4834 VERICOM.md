---
near_miss: "NM-4834"
symbol: "VERICOM"
contract: "0x7FEd19554cAb6A2054CB3FC5DE052BB6b2AfEb07"
detected_at: "2026-12-25T19:47:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.35 (need >=0.82)"
margin_diff: -0.469
margin_diff_pct: -57.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 149.754
max_drawdown_pct: -6.396
chg_30m_pct: 110.424
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -4.783
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-4834 VERICOM

Coin: [[VERICOM-7fedeb07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.35 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +84.95% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.35 (need >=0.82)
- [[Rule F3]] PASS: liq $29,920 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 67/33=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 149.754%, max drawdown -6.396%, 30m change 110.424%, first touch TP, hypothetical exit BREAKEVEN -4.783% → LOSS
