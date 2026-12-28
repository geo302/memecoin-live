---
near_miss: "NM-3870"
symbol: "Shoggoth"
contract: "0xEe19e68A6D53fE734655C0f6fAA062Df171E48c0"
detected_at: "2026-12-23T09:49:17-05:00"
failed_check: "F1"
failed_detail: "5m +8.04% (need +50..+300), 1h +906% (need <= +3500)"
margin_diff: -41.96
margin_diff_pct: -83.92
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.78
max_drawdown_pct: -8.366
chg_30m_pct: 8.3
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.82
hypothetical_outcome: "LOSS"
smart_wallet_count: 66
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3870 Shoggoth

Coin: [[Shoggoth-ee1948c0]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +8.04% (need +50..+300), 1h +906% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +8.04% (need +50..+300), 1h +906% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.41 (need >=0.82)
- [[Rule F3]] PASS: liq $80,405 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 306/127=2.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 12.78%, max drawdown -8.366%, 30m change 8.3%, first touch neither, hypothetical exit F6_TIME -2.82% → LOSS
