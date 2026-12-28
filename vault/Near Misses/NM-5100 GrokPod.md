---
near_miss: "NM-5100"
symbol: "GrokPod"
contract: "0x8D1B19016e108A9d51ecd0f75948c4b76D6BEE84"
detected_at: "2026-12-26T10:32:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.52 (need >=0.82)"
margin_diff: -0.295
margin_diff_pct: -35.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.318
max_drawdown_pct: -2.512
chg_30m_pct: 62.318
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.465
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5100 GrokPod

Coin: [[GrokPod-8d1bee84]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.52 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.52 (need >=0.82)
- [[Rule F3]] PASS: liq $34,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/20=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.318%, max drawdown -2.512%, 30m change 62.318%, first touch TP, hypothetical exit TP 36.465% → WIN
