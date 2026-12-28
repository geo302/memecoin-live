---
near_miss: "NM-0486"
symbol: "ANT"
contract: "0x29E252021A50D93a1978B8Ad7Dc6664bB2A7b18E"
detected_at: "2026-12-12T14:03:55-05:00"
failed_check: "F1"
failed_detail: "5m +402% (need +50..+300), 1h +402% (need <= +3500)"
margin_diff: 102.0
margin_diff_pct: 34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.432
max_drawdown_pct: 0.0
chg_30m_pct: 22.46
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.988
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0486 ANT

Coin: [[ANT-29e2b18e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +402% (need +50..+300), 1h +402% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +402% (need +50..+300), 1h +402% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $21,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/22=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.432%, max drawdown 0.0%, 30m change 22.46%, first touch TP, hypothetical exit TP 20.988% → WIN
