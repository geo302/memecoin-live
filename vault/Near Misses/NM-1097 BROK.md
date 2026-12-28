---
near_miss: "NM-1097"
symbol: "BROK"
contract: "0x5B5f1Eef0FB2b5B61DB41174d542C6BE5Ed9Ad8f"
detected_at: "2026-12-16T12:10:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/69=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.42
max_drawdown_pct: 0.0
chg_30m_pct: 25.42
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.936
hypothetical_outcome: "WIN"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1097 BROK

Coin: [[BROK-5b5fad8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/69=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,933 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/69=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.42%, max drawdown 0.0%, 30m change 25.42%, first touch TP, hypothetical exit TP 22.936% → WIN
