---
near_miss: "NM-1666"
symbol: "PEERSWAP"
contract: "0x2e75eb47A8062Babec25CC8cfAf69Cb0c5100D1e"
detected_at: "2026-12-18T02:50:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/72=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.409
max_drawdown_pct: 0.0
chg_30m_pct: 7.165
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 5.043
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1666 PEERSWAP

Coin: [[PEERSWAP-2e750d1e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/72=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $33,085 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/72=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.409%, max drawdown 0.0%, 30m change 7.165%, first touch neither, hypothetical exit TIME_30M 5.043% → WIN
