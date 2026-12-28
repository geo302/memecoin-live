---
near_miss: "NM-1440"
symbol: "ACR"
contract: "0x07ae9480213A5bCbF8Db492bB200FeFf2347e87E"
detected_at: "2026-12-17T12:05:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/56=1.57 (need >=2)"
margin_diff: -0.429
margin_diff_pct: -21.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.634
max_drawdown_pct: -5.259
chg_30m_pct: 8.46
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.542
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1440 ACR

Coin: [[ACR-07aee87e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/56=1.57 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.13% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $55,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/56=1.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 16.4%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 39.634%, max drawdown -5.259%, 30m change 8.46%, first touch TP, hypothetical exit TP 24.542% → WIN
