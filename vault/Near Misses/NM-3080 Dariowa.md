---
near_miss: "NM-3080"
symbol: "Dariowa"
contract: "0x9F79cF08aEfCb1b92eF01Dd7D19cCc5951F778b4"
detected_at: "2026-12-21T07:57:58-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.488
margin_diff_pct: -59.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 86.279
max_drawdown_pct: -1.108
chg_30m_pct: 75.271
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.708
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3080 Dariowa

Coin: [[Dariowa-9f7978b4]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $36,454 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/9=4.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 86.279%, max drawdown -1.108%, 30m change 75.271%, first touch TP, hypothetical exit TP 20.708% → WIN
