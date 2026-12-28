---
near_miss: "NM-2054"
symbol: "Santa"
contract: "0x1aD4437D79ab9d349390AA71137Abff5a1273165"
detected_at: "2026-12-19T00:34:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/81=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.234
max_drawdown_pct: 0.0
chg_30m_pct: 23.234
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.793
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2054 Santa

Coin: [[Santa-1ad43165]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/81=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,388 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/81=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 23.234%, max drawdown 0.0%, 30m change 23.234%, first touch TP, hypothetical exit TP 20.793% → WIN
