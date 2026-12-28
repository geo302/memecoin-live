---
near_miss: "NM-2230"
symbol: "INUTILITY"
contract: "0xe3dD9d0cd7D7c5b50e2380EAB2622A3E9c18fFd4"
detected_at: "2026-12-19T08:35:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 131/80=1.64 (need >=2)"
margin_diff: -0.363
margin_diff_pct: -18.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.124
chg_30m_pct: -14.022
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.825
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2230 INUTILITY

Coin: [[INUTILITY-e3ddffd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 131/80=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +1083% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] PASS: liq $34,882 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 131/80=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.91 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.124%, 30m change -14.022%, first touch SL, hypothetical exit STOP -15.825% → LOSS
