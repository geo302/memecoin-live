---
near_miss: "NM-0386"
symbol: "AMERICAN CRYPTO FUND"
contract: "0xEA18b34fdb6fbeFA26b29d159AEc591E395783A5"
detected_at: "2026-12-10T07:18:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.665
max_drawdown_pct: -8.673
chg_30m_pct: 41.665
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.09
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0386 AMERICANCRYPTOFUND

Coin: [[AMERICANCRYPTOFUND-ea1883a5]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +729% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $28,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/13=3.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 41.665%, max drawdown -8.673%, 30m change 41.665%, first touch TP, hypothetical exit F6_TIME 0.09% → WIN
