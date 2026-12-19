---
near_miss: "NM-0090"
symbol: "Baldwiper"
contract: "0xDF20c968De5F0Cb1098837f88DAF026677B84f5d"
detected_at: "2026-12-01T12:02:01-05:00"
failed_check: "F3"
failed_detail: "liq $27,455 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -2545
margin_diff_pct: -8.48
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 256.173
max_drawdown_pct: -1.146
chg_30m_pct: 251.506
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.427
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0090 Baldwiper

Coin: [[Baldwiper-df204f5d]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $27,455 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.80 (need >=0.82)
- [[Rule F3]] FAIL: liq $27,455 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/32=2.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 256.173%, max drawdown -1.146%, 30m change 251.506%, first touch TP, hypothetical exit TP 24.427% → WIN
