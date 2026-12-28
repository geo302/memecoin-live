---
near_miss: "NM-3860"
symbol: "Shoggoth"
contract: "0xEe19e68A6D53fE734655C0f6fAA062Df171E48c0"
detected_at: "2026-12-23T09:17:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.42
margin_diff_pct: -51.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 289.381
max_drawdown_pct: -13.486
chg_30m_pct: 202.616
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.199
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3860 Shoggoth

Coin: [[Shoggoth-ee1948c0]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $40,943 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 77/6=12.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 289.381%, max drawdown -13.486%, 30m change 202.616%, first touch SL, hypothetical exit STOP -15.199% → LOSS
