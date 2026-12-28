---
near_miss: "NM-2920"
symbol: "Cheese"
contract: "0x822c02dC16fFa17B62dA9559da78DFab8aE15DaB"
detected_at: "2026-12-20T19:54:20-05:00"
failed_check: "F1"
failed_detail: "5m +604% (need +50..+300), 1h +604% (need <= +3500)"
margin_diff: 304.0
margin_diff_pct: 101.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.343
max_drawdown_pct: 0.0
chg_30m_pct: 48.72
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.205
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-2920 Cheese

Coin: [[Cheese-822c5dab]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +604% (need +50..+300), 1h +604% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +604% (need +50..+300), 1h +604% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $26,317 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 67.343%, max drawdown 0.0%, 30m change 48.72%, first touch TP, hypothetical exit TP 21.205% → WIN
