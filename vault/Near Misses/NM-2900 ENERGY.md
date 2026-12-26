---
near_miss: "NM-2900"
symbol: "ENERGY"
contract: "0xEE667bC7BDC80Ec59280e98A8302e635E7F6d5cc"
detected_at: "2026-12-20T18:30:30-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.79 (need >=0.82)"
margin_diff: -0.029
margin_diff_pct: -3.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 595.231
max_drawdown_pct: 0.0
chg_30m_pct: 595.231
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.639
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2900 ENERGY

Coin: [[ENERGY-ee66d5cc]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.79 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +99.96% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.79 (need >=0.82)
- [[Rule F3]] PASS: liq $20,494 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/18=2.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 595.231%, max drawdown 0.0%, 30m change 595.231%, first touch TP, hypothetical exit TP 26.639% → WIN
