---
near_miss: "NM-5065"
symbol: "DEX"
contract: "0x84E864b3b82EB12E455635a26Dc5354f1A1e9Bc9"
detected_at: "2026-12-26T08:19:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/48=1.46 (need >=2)"
margin_diff: -0.542
margin_diff_pct: -27.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 81163247763.248
max_drawdown_pct: 0.0
chg_30m_pct: 81163247763.248
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 79556054736.253
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5065 DEX

Coin: [[DEX-84e89bc9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/48=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $42,165 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/48=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 81163247763.248%, max drawdown 0.0%, 30m change 81163247763.248%, first touch TP, hypothetical exit TP 79556054736.253% → WIN
