---
near_miss: "NM-1595"
symbol: "Polsia"
contract: "0x1c97866b194712D12c4eC4ee510cCb990cEb000f"
detected_at: "2026-12-17T21:04:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/64=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.35
max_drawdown_pct: 0.0
chg_30m_pct: 28.35
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.809
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1595 Polsia

Coin: [[Polsia-1c97000f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/64=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,002 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/64=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.35%, max drawdown 0.0%, 30m change 28.35%, first touch TP, hypothetical exit TP 25.809% → WIN
