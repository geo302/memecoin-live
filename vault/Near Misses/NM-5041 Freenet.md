---
near_miss: "NM-5041"
symbol: "Freenet"
contract: "0xE4e98914b02b8c2344a6bf303F38c0041C19635D"
detected_at: "2026-12-26T06:42:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/45=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.199
max_drawdown_pct: 0.0
chg_30m_pct: 52.199
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.57
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5041 Freenet

Coin: [[Freenet-e4e9635d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/45=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,525 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/45=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 52.199%, max drawdown 0.0%, 30m change 52.199%, first touch TP, hypothetical exit TP 19.57% → WIN
