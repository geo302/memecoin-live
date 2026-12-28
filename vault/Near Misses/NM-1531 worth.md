---
near_miss: "NM-1531"
symbol: "worth"
contract: "0x1Ebcf33364f78dcBfcbCfc31164ea2586026DBFd"
detected_at: "2026-12-17T17:08:18-05:00"
failed_check: "F3"
failed_detail: "liq $16,167 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3833
margin_diff_pct: -19.16
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1700.0
max_drawdown_pct: 0.0
chg_30m_pct: 1318.974
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.092
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-1531 worth

Coin: [[worth-1ebcdbfd]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,167 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,167 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 37/12=3.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 1700.0%, max drawdown 0.0%, 30m change 1318.974%, first touch TP, hypothetical exit TP 21.092% → WIN
