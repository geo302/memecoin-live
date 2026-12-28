---
near_miss: "NM-3856"
symbol: "Commons"
contract: "0x51A40ee00E711974C50FB256917d9196b07c8510"
detected_at: "2026-12-23T08:54:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/49=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.122
max_drawdown_pct: -9.459
chg_30m_pct: 8.851
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.252
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3856 Commons

Coin: [[Commons-51a48510]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/49=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,649 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/49=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.122%, max drawdown -9.459%, 30m change 8.851%, first touch SL, hypothetical exit STOP -11.252% → LOSS
