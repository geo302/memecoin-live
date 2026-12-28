---
near_miss: "NM-1655"
symbol: "NETWORK"
contract: "0x73cCc4A06C032DC940B5D24721dC56f4e84e83e8"
detected_at: "2026-12-18T02:07:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/69=1.03 (need >=2)"
margin_diff: -0.971
margin_diff_pct: -48.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.399
max_drawdown_pct: -10.094
chg_30m_pct: 5.399
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.874
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1655 NETWORK

Coin: [[NETWORK-73cc83e8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/69=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $33,182 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/69=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.399%, max drawdown -10.094%, 30m change 5.399%, first touch SL, hypothetical exit STOP -11.874% → LOSS
