---
near_miss: "NM-4380"
symbol: "eˣball"
contract: "0x24936A43fa4d56fe1bc24eD10e3e1e22dB6FFD8d"
detected_at: "2026-12-24T15:59:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/42=1.48 (need >=2)"
margin_diff: -0.524
margin_diff_pct: -26.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.998
max_drawdown_pct: 0.0
chg_30m_pct: 41.998
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.246
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4380 eball

Coin: [[eball-2493fd8d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/42=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/42=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.998%, max drawdown 0.0%, 30m change 41.998%, first touch TP, hypothetical exit TP 26.246% → WIN
