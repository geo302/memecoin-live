---
near_miss: "NM-0873"
symbol: "DMR"
contract: "0xe66c6C73dd9782526c2fE047fb283C1D94451329"
detected_at: "2026-12-15T17:36:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/92=1.02 (need >=2)"
margin_diff: -0.978
margin_diff_pct: -48.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.671
chg_30m_pct: -2.671
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.599
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0873 DMR

Coin: [[DMR-e66c1329]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/92=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $34,142 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/92=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.671%, 30m change -2.671%, first touch neither, hypothetical exit F6_TIME -4.599% → LOSS
