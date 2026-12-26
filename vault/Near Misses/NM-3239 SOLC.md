---
near_miss: "NM-3239"
symbol: "SOLC"
contract: "0xed408948c23FD7Aaa87f78a6C7b16bb931Ba7d74"
detected_at: "2026-12-21T18:31:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/55=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.424
max_drawdown_pct: 0.0
chg_30m_pct: 29.424
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.861
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3239 SOLC

Coin: [[SOLC-ed407d74]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/55=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $36,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/55=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.424%, max drawdown 0.0%, 30m change 29.424%, first touch TP, hypothetical exit TP 26.861% → WIN
