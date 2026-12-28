---
near_miss: "NM-5323"
symbol: "drosophila"
contract: "0x861a6df909512FF794E3b3D3BbFc4F382Dd80576"
detected_at: "2026-12-26T22:49:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.67 (need >=0.82)"
margin_diff: -0.154
margin_diff_pct: -18.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.61
max_drawdown_pct: -18.792
chg_30m_pct: 18.61
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.4
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5323 drosophila

Coin: [[drosophila-861a0576]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.67 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.67 (need >=0.82)
- [[Rule F3]] PASS: liq $39,657 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 77/37=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.61%, max drawdown -18.792%, 30m change 18.61%, first touch SL, hypothetical exit STOP -20.4% → LOSS
