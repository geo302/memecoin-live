---
near_miss: "NM-0615"
symbol: "BIRD"
contract: "0x134f240a9301Cb671D51F571B88EB5D40eF91E7e"
detected_at: "2026-12-13T09:27:11-05:00"
failed_check: "F1"
failed_detail: "5m +536% (need +50..+300), 1h +536% (need <= +3500)"
margin_diff: 236.0
margin_diff_pct: 78.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.906
max_drawdown_pct: 0.0
chg_30m_pct: 6.906
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.789
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0615 BIRD

Coin: [[BIRD-134f1e7e]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +536% (need +50..+300), 1h +536% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +536% (need +50..+300), 1h +536% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $24,286 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/30=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.906%, max drawdown 0.0%, 30m change 6.906%, first touch neither, hypothetical exit F6_TIME 4.789% → WIN
