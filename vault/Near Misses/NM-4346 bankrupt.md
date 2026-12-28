---
near_miss: "NM-4346"
symbol: "bankrupt"
contract: "0xA17d4b71a0bD02B14CD5d763ea86e80296cBA306"
detected_at: "2026-12-24T13:56:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/45=1.24 (need >=2)"
margin_diff: -0.756
margin_diff_pct: -37.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.618
max_drawdown_pct: 0.0
chg_30m_pct: 34.618
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.686
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4346 bankrupt

Coin: [[bankrupt-a17da306]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/45=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,746 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/45=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 34.618%, max drawdown 0.0%, 30m change 34.618%, first touch TP, hypothetical exit TP 20.686% → WIN
