---
near_miss: "NM-3385"
symbol: "MACAQUE"
contract: "0xF5856ECE6cA92889159BaA27C1F0E533a74b4Db9"
detected_at: "2026-12-22T03:29:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.21
margin_diff_pct: -25.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 579.029
max_drawdown_pct: 0.0
chg_30m_pct: 579.029
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 65.487
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3385 MACAQUE

Coin: [[MACAQUE-f5854db9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,218 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 97/37=2.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 579.029%, max drawdown 0.0%, 30m change 579.029%, first touch TP, hypothetical exit TP 65.487% → WIN
