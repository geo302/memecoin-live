---
near_miss: "NM-0184"
symbol: "ANTS"
contract: "0x3bC456B57cb11f8a9f41095EfE780a64A3Cea915"
detected_at: "2026-12-06T16:58:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 111/74=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.63
max_drawdown_pct: -8.062
chg_30m_pct: 42.754
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.847
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0184 ANTS

Coin: [[ANTS-3bc4a915]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 111/74=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +63.78% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.49 (need >=0.82)
- [[Rule F3]] PASS: liq $42,155 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 111/74=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 22.2%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 51.63%, max drawdown -8.062%, 30m change 42.754%, first touch TP, hypothetical exit TP 31.847% → WIN
