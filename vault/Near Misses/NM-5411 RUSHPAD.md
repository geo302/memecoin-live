---
near_miss: "NM-5411"
symbol: "RUSHPAD"
contract: "0x23FA1dD369608f6E4eD0FAca292E43BEa1E630D6"
detected_at: "2026-12-27T16:45:12-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.234
margin_diff_pct: -28.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 105.283
max_drawdown_pct: 0.0
chg_30m_pct: 80.934
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.171
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5411 RUSHPAD

Coin: [[RUSHPAD-23fa30d6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +120% (need +50..+300), 1h +120% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $35,308 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 63/30=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 105.283%, max drawdown 0.0%, 30m change 80.934%, first touch TP, hypothetical exit TP 35.171% → WIN
