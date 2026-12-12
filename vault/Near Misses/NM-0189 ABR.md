---
near_miss: "NM-0189"
symbol: "ABR"
contract: "0x65d88661B1b966088B7925D51c751cB682a619F6"
detected_at: "2026-12-06T22:57:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 309/179=1.73 (need >=2)"
margin_diff: -0.274
margin_diff_pct: -13.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 98.613
max_drawdown_pct: -14.638
chg_30m_pct: 67.643
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.114
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0189 ABR

Coin: [[ABR-65d819f6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 309/179=1.73 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +86.72% (need +50..+300), 1h +1816% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.91 (need >=0.82)
- [[Rule F3]] PASS: liq $49,360 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 309/179=1.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 98.613%, max drawdown -14.638%, 30m change 67.643%, first touch TP, hypothetical exit TP 30.114% → WIN
