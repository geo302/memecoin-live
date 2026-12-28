---
near_miss: "NM-0878"
symbol: "DMR"
contract: "0xe4eD7c5cEC696938EE092EAebE5eE71E42119eaF"
detected_at: "2026-12-15T17:53:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/66=1.12 (need >=2)"
margin_diff: -0.879
margin_diff_pct: -43.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.005
max_drawdown_pct: 0.0
chg_30m_pct: 37.005
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.292
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0878 DMR

Coin: [[DMR-e4ed9eaf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/66=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,227 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/66=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.005%, max drawdown 0.0%, 30m change 37.005%, first touch TP, hypothetical exit TP 34.292% → WIN
