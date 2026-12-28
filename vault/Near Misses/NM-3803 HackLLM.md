---
near_miss: "NM-3803"
symbol: "HackLLM"
contract: "0x8b03890173ccf18Fe8f68A50825654Ff3a63bfAa"
detected_at: "2026-12-23T05:21:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/68=1.34 (need >=2)"
margin_diff: -0.662
margin_diff_pct: -33.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.052
chg_30m_pct: -9.052
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.853
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3803 HackLLM

Coin: [[HackLLM-8b03bfaa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/68=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $43,680 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/68=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.052%, 30m change -9.052%, first touch neither, hypothetical exit F6_TIME -10.853% → LOSS
