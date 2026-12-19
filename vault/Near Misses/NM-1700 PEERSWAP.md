---
near_miss: "NM-1700"
symbol: "PEERSWAP"
contract: "0x5Dc05472c3010A4AC1Bd46ebF0e21e1468547B14"
detected_at: "2026-12-18T05:34:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/60=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.838
max_drawdown_pct: -9.23
chg_30m_pct: 23.838
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.027
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1700 PEERSWAP

Coin: [[PEERSWAP-5dc07b14]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/60=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,928 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/60=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.838%, max drawdown -9.23%, 30m change 23.838%, first touch SL, hypothetical exit STOP -11.027% → LOSS
