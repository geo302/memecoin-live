---
near_miss: "NM-4443"
symbol: "McEarly"
contract: "0x12B7321d24Fcad24c87f3fabC9aa152cF55Eb9e8"
detected_at: "2026-12-24T19:13:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/55=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.132
max_drawdown_pct: 0.0
chg_30m_pct: 54.71
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 63.822
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4443 McEarly

Coin: [[McEarly-12b7b9e8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/55=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $36,656 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/55=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 67.132%, max drawdown 0.0%, 30m change 54.71%, first touch TP, hypothetical exit TP 63.822% → WIN
