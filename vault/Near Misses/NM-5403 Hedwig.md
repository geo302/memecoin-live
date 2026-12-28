---
near_miss: "NM-5403"
symbol: "Hedwig"
contract: "0xE0Da51F971dE234cAF508133372f483362c32642"
detected_at: "2026-12-27T10:21:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/60=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.363
max_drawdown_pct: 0.0
chg_30m_pct: 31.363
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.762
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5403 Hedwig

Coin: [[Hedwig-e0da2642]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/60=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $40,487 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/60=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 31.363%, max drawdown 0.0%, 30m change 31.363%, first touch TP, hypothetical exit TP 28.762% → WIN
