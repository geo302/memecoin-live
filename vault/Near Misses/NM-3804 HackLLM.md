---
near_miss: "NM-3804"
symbol: "HackLLM"
contract: "0xFBd11B108D9a0ce9496dF1cDeb41b1C34c32d93f"
detected_at: "2026-12-23T05:25:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/46=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.322
max_drawdown_pct: 0.0
chg_30m_pct: 19.322
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.96
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3804 HackLLM

Coin: [[HackLLM-fbd1d93f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/46=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,164 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/46=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.322%, max drawdown 0.0%, 30m change 19.322%, first touch neither, hypothetical exit TIME_30M 16.96% → WIN
