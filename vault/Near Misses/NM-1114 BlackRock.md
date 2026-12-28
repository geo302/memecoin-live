---
near_miss: "NM-1114"
symbol: "BlackRock"
contract: "0xB200000000000000000000421193c3da6BFb5341"
detected_at: "2026-12-16T13:30:39-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.44
margin_diff_pct: -53.66
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 126.15
max_drawdown_pct: -5.092
chg_30m_pct: 106.57
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.917
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1114 BlackRock

Coin: [[BlackRock-b2005341]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $26,899 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/12=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 126.15%, max drawdown -5.092%, 30m change 106.57%, first touch TP, hypothetical exit TP 37.917% → WIN
