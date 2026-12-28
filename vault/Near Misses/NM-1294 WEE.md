---
near_miss: "NM-1294"
symbol: "WEE"
contract: "0x2e8d47CecF350882D1DcAFE5c315C687b2d48534"
detected_at: "2026-12-17T02:49:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/54=1.28 (need >=2)"
margin_diff: -0.722
margin_diff_pct: -36.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.769
max_drawdown_pct: 0.0
chg_30m_pct: 38.769
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.763
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1294 WEE

Coin: [[WEE-2e8d8534]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/54=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $33,817 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/54=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.769%, max drawdown 0.0%, 30m change 38.769%, first touch TP, hypothetical exit TP 20.763% → WIN
