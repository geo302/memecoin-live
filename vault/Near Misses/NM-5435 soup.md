---
near_miss: "NM-5435"
symbol: "soup"
contract: "0xdFC11478A9d1AdaF00c8280FD046C3F27A3426C5"
detected_at: "2026-12-27T19:20:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/72=1.36 (need >=2)"
margin_diff: -0.639
margin_diff_pct: -31.95
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 18.014
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: null
hypothetical_pnl_pct: null
hypothetical_outcome: null
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5435 soup

Coin: [[soup-dfc126c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/72=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $43,622 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/72=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status tracking, max gain 18.014%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit None None% → tracking
