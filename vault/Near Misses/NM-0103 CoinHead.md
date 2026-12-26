---
near_miss: "NM-0103"
symbol: "CoinHead"
contract: "0xb200000000000000000000653c562b8EE60f9D01"
detected_at: "2026-12-02T11:53:59-05:00"
failed_check: "F1"
failed_detail: "5m +25.34% (need +50..+150)"
margin_diff: -24.66
margin_diff_pct: -49.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 131.236
max_drawdown_pct: -8.988
chg_30m_pct: 7.681
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.915
hypothetical_outcome: "WIN"
smart_wallet_count: 71
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0103 CoinHead

Coin: [[CoinHead-b2009d01]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +25.34% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +25.34% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 2.62 (need >=0.82)
- [[Rule F3]] PASS: liq $30,657 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 1429/299=4.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 21.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 14.6%, hp n/r]

## 30-minute tracking
status done, max gain 131.236%, max drawdown -8.988%, 30m change 7.681%, first touch TP, hypothetical exit TP 35.915% → WIN
