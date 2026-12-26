---
near_miss: "NM-3805"
symbol: "HackLLM"
contract: "0x108Bbb77977103dD0875B987fdeFfdA8030d527C"
detected_at: "2026-12-23T05:30:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/47=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.601
max_drawdown_pct: 0.0
chg_30m_pct: 27.972
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.015
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3805 HackLLM

Coin: [[HackLLM-108b527c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/47=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,217 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/47=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.601%, max drawdown 0.0%, 30m change 27.972%, first touch TP, hypothetical exit TP 28.015% → WIN
