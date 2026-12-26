---
near_miss: "NM-3065"
symbol: "WoW"
contract: "0xB782Aca6bcA9bA537A3aE2a59E29A717Ff04b785"
detected_at: "2026-12-21T07:04:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/73=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.746
max_drawdown_pct: 0.0
chg_30m_pct: 34.746
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.078
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3065 WoW

Coin: [[WoW-b782b785]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/73=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $34,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/73=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.746%, max drawdown 0.0%, 30m change 34.746%, first touch TP, hypothetical exit TP 32.078% → WIN
