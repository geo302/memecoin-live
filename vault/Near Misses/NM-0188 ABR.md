---
near_miss: "NM-0188"
symbol: "ABR"
contract: "0x65d88661B1b966088B7925D51c751cB682a619F6"
detected_at: "2026-12-06T22:27:29-05:00"
failed_check: "F1"
failed_detail: "5m +469% (need +50..+300), 1h +469% (need <= +3500)"
margin_diff: 169.0
margin_diff_pct: 56.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 355.512
max_drawdown_pct: -21.453
chg_30m_pct: 247.341
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.929
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0188 ABR

Coin: [[ABR-65d819f6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +469% (need +50..+300), 1h +469% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +469% (need +50..+300), 1h +469% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $24,234 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/13=3.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 355.512%, max drawdown -21.453%, 30m change 247.341%, first touch TP, hypothetical exit TP 20.929% → WIN
