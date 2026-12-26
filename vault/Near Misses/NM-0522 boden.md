---
near_miss: "NM-0522"
symbol: "boden"
contract: "0x5d5fBC8B7790679CF44b6361DC8BB142dA6Af49f"
detected_at: "2026-12-12T19:13:19-05:00"
failed_check: "F1"
failed_detail: "5m +545% (need +50..+300), 1h +545% (need <= +3500)"
margin_diff: 245.0
margin_diff_pct: 81.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.525
max_drawdown_pct: -8.671
chg_30m_pct: 2.618
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.586
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0522 boden

Coin: [[boden-5d5ff49f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +545% (need +50..+300), 1h +545% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +545% (need +50..+300), 1h +545% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $24,090 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/35=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.525%, max drawdown -8.671%, 30m change 2.618%, first touch neither, hypothetical exit F6_TIME 0.586% → WIN
