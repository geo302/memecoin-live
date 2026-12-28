---
near_miss: "NM-2771"
symbol: "MIMIC"
contract: "0x8d5407D221B4D09284d5ebCA6783fbB2210899A0"
detected_at: "2026-12-20T12:33:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/59=1.10 (need >=2)"
margin_diff: -0.898
margin_diff_pct: -44.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.453
max_drawdown_pct: 0.0
chg_30m_pct: 16.453
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.147
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2771 MIMIC

Coin: [[MIMIC-8d5499a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/59=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,225 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/59=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.453%, max drawdown 0.0%, 30m change 16.453%, first touch neither, hypothetical exit TIME_30M 14.147% → WIN
