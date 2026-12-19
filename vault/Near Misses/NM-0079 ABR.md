---
near_miss: "NM-0079"
symbol: "ABR"
contract: "0x2192A80d85eF6186f3B46Ca30c6f9D8e4D18d113"
detected_at: "2026-12-01T00:36:45-05:00"
failed_check: "F3"
failed_detail: "liq $17,204 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -12796
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1084.549
max_drawdown_pct: -28.197
chg_30m_pct: 393.562
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.777
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0079 ABR

Coin: [[ABR-2192d113]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,204 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,204 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 51/21=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1084.549%, max drawdown -28.197%, 30m change 393.562%, first touch TP, hypothetical exit TP 46.777% → WIN
