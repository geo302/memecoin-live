---
near_miss: "NM-1149"
symbol: "OpenNeon"
contract: "0x5ADd69061FC24F0698D029c4EB4A1D131Bd8a49e"
detected_at: "2026-12-16T15:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/60=1.12 (need >=2)"
margin_diff: -0.883
margin_diff_pct: -44.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.829
max_drawdown_pct: 0.0
chg_30m_pct: 26.829
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.318
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1149 OpenNeon

Coin: [[OpenNeon-5adda49e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/60=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,163 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/60=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.829%, max drawdown 0.0%, 30m change 26.829%, first touch TP, hypothetical exit TP 24.318% → WIN
