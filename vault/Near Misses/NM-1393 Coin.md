---
near_miss: "NM-1393"
symbol: "Coin"
contract: "0xB2000000000000000000001859f979acFA721F6D"
detected_at: "2026-12-17T08:47:53-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.421
margin_diff_pct: -51.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 178.187
max_drawdown_pct: 0.0
chg_30m_pct: 162.782
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.06
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1393 Coin

Coin: [[Coin-b2001f6d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $27,263 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 35/13=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 178.187%, max drawdown 0.0%, 30m change 162.782%, first touch TP, hypothetical exit TP 21.06% → WIN
