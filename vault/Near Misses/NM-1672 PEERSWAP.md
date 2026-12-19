---
near_miss: "NM-1672"
symbol: "PEERSWAP"
contract: "0x13d83ad0F96f1A4248cB82894f77D72E606DcB89"
detected_at: "2026-12-18T03:17:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/65=1.18 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.88
max_drawdown_pct: 0.0
chg_30m_pct: 0.88
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.118
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1672 PEERSWAP

Coin: [[PEERSWAP-13d8cb89]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/65=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,005 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/65=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.88%, max drawdown 0.0%, 30m change 0.88%, first touch neither, hypothetical exit F6_TIME -1.118% → LOSS
