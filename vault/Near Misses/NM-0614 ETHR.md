---
near_miss: "NM-0614"
symbol: "ETHR"
contract: "0xb2000000000000000000003AbB0155C32498C145"
detected_at: "2026-12-13T09:24:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.75 (need >=0.82)"
margin_diff: -0.07
margin_diff_pct: -8.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 189.051
max_drawdown_pct: 0.0
chg_30m_pct: 189.051
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 135.54
hypothetical_outcome: "WIN"
smart_wallet_count: 4
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0614 ETHR

Coin: [[ETHR-b200c145]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.75 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.75 (need >=0.82)
- [[Rule F3]] PASS: liq $28,017 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 42/19=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 189.051%, max drawdown 0.0%, 30m change 189.051%, first touch TP, hypothetical exit TP 135.54% → WIN
