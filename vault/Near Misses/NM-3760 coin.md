---
near_miss: "NM-3760"
symbol: "⏹️"
contract: "0x07F6d9C9464b249B7B19e3213E29f1748F4f8c4d"
detected_at: "2026-12-23T02:33:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/51=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.986
max_drawdown_pct: 0.0
chg_30m_pct: 9.988
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.81
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3760 coin

Coin: [[coin-07f68c4d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/51=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,368 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/51=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.986%, max drawdown 0.0%, 30m change 9.988%, first touch neither, hypothetical exit F6_TIME 7.81% → WIN
