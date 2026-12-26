---
near_miss: "NM-4071"
symbol: "LEAR"
contract: "0xA1DcB1268949f4818A71b704630346Cbdb6671C7"
detected_at: "2026-12-23T22:39:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/58=1.16 (need >=2)"
margin_diff: -0.845
margin_diff_pct: -42.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.927
max_drawdown_pct: 0.0
chg_30m_pct: 35.927
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.235
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4071 LEAR

Coin: [[LEAR-a1dc71c7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/58=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,880 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/58=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.927%, max drawdown 0.0%, 30m change 35.927%, first touch TP, hypothetical exit TP 33.235% → WIN
