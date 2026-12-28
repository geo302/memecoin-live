---
near_miss: "NM-4901"
symbol: "BIBLE"
contract: "0x040CE1557A28D065E28248cE3f8320Ae0FD9CDfb"
detected_at: "2026-12-25T23:05:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/64=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.347
max_drawdown_pct: 0.0
chg_30m_pct: 37.347
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.628
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4901 BIBLE

Coin: [[BIBLE-040ccdfb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/64=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $41,139 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/64=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 37.347%, max drawdown 0.0%, 30m change 37.347%, first touch TP, hypothetical exit TP 34.628% → WIN
