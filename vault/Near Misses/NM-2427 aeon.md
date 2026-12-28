---
near_miss: "NM-2427"
symbol: "aeon"
contract: "0xB20000000000000000000028766F3415e793Fa9D"
detected_at: "2026-12-19T18:35:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.52 (need >=0.82)"
margin_diff: -0.303
margin_diff_pct: -36.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.591
max_drawdown_pct: 0.0
chg_30m_pct: 35.628
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.425
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2427 aeon

Coin: [[aeon-b200fa9d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.52 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +61.23% (need +50..+300), 1h +491% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.52 (need >=0.82)
- [[Rule F3]] PASS: liq $60,268 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/25=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 51.591%, max drawdown 0.0%, 30m change 35.628%, first touch TP, hypothetical exit TP 19.425% → WIN
