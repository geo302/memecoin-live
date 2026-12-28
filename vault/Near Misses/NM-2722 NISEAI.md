---
near_miss: "NM-2722"
symbol: "NISEAI"
contract: "0xF825915823004FeEBbcd28826b64573DE9AA677D"
detected_at: "2026-12-20T10:15:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/84=1.13 (need >=2)"
margin_diff: -0.869
margin_diff_pct: -43.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.358
max_drawdown_pct: 0.0
chg_30m_pct: 19.358
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.995
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2722 NISEAI

Coin: [[NISEAI-f825677d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/84=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,411 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/84=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.358%, max drawdown 0.0%, 30m change 19.358%, first touch neither, hypothetical exit TIME_30M 16.995% → WIN
