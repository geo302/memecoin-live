---
near_miss: "NM-4512"
symbol: "bOHM"
contract: "0x67cF33c4e512e3db97D299a0bb4de318471e1B07"
detected_at: "2026-12-24T23:16:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.45 (need >=0.82)"
margin_diff: -0.37
margin_diff_pct: -45.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 303.846
max_drawdown_pct: 0.0
chg_30m_pct: 287.717
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.669
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4512 bOHM

Coin: [[bOHM-67cf1b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.45 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +87.44% (need +50..+300), 1h +104% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.45 (need >=0.82)
- [[Rule F3]] PASS: liq $29,284 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/39=2.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 303.846%, max drawdown 0.0%, 30m change 287.717%, first touch TP, hypothetical exit TP 29.669% → WIN
