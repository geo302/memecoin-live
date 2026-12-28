---
near_miss: "NM-1959"
symbol: "TRD"
contract: "0x104EF2E5edd406B7ac652ead541F283d8ADBa46f"
detected_at: "2026-12-18T19:34:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/56=1.64 (need >=2)"
margin_diff: -0.357
margin_diff_pct: -17.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.894
max_drawdown_pct: -1.056
chg_30m_pct: 0.894
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.104
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1959 TRD

Coin: [[TRD-104ea46f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/56=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +280% (need +50..+300), 1h +667% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $27,482 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/56=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.894%, max drawdown -1.056%, 30m change 0.894%, first touch neither, hypothetical exit F6_TIME -1.104% → LOSS
