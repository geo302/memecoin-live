---
near_miss: "NM-4368"
symbol: "eˣball"
contract: "0x3e7FF88D7bFEdDa3dE338b2bFFd0A8Cbac690f0c"
detected_at: "2026-12-24T15:21:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/47=1.17 (need >=2)"
margin_diff: -0.83
margin_diff_pct: -41.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.5
max_drawdown_pct: 0.0
chg_30m_pct: 49.5
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.838
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4368 eball

Coin: [[eball-3e7f0f0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/47=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,466 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/47=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 24.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 49.5%, max drawdown 0.0%, 30m change 49.5%, first touch TP, hypothetical exit TP 34.838% → WIN
