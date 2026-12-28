---
near_miss: "NM-1456"
symbol: "Nano"
contract: "0x563CD8A2aeCC520911784680E4376C1e10f08927"
detected_at: "2026-12-17T12:54:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/67=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.719
max_drawdown_pct: -1.262
chg_30m_pct: 41.719
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.913
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1456 Nano

Coin: [[Nano-563c8927]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/67=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $33,740 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/67=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.719%, max drawdown -1.262%, 30m change 41.719%, first touch TP, hypothetical exit TP 38.913% → WIN
