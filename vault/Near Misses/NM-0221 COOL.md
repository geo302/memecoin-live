---
near_miss: "NM-0221"
symbol: "COOL"
contract: "0x64ac8ecA4DA61D55d270a7746784134c616a2777"
detected_at: "2026-12-07T19:23:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.202
margin_diff_pct: -24.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.564
max_drawdown_pct: 0.0
chg_30m_pct: 6.564
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.453
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0221 COOL

Coin: [[COOL-64ac2777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/43=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.564%, max drawdown 0.0%, 30m change 6.564%, first touch neither, hypothetical exit F6_TIME 4.453% → WIN
