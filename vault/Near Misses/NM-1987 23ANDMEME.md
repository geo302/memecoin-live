---
near_miss: "NM-1987"
symbol: "23ANDMEME"
contract: "0xac278D3983678f80F877CC4C6124b5924eeaac45"
detected_at: "2026-12-18T21:09:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/67=1.10 (need >=2)"
margin_diff: -0.896
margin_diff_pct: -44.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.81
max_drawdown_pct: -5.633
chg_30m_pct: 20.38
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.24
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1987 23ANDMEME

Coin: [[23ANDMEME-ac27ac45]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/67=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,572 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/67=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.81%, max drawdown -5.633%, 30m change 20.38%, first touch TP, hypothetical exit TP 27.24% → WIN
