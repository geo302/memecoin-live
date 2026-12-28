---
near_miss: "NM-1717"
symbol: "ROBOCLAW"
contract: "0x32Ace0102b8e7EF5E3F30f6E137dd25C93943140"
detected_at: "2026-12-18T06:36:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.39 (need >=0.82)"
margin_diff: -0.427
margin_diff_pct: -52.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 101.454
max_drawdown_pct: -42.157
chg_30m_pct: -42.157
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.192
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1717 ROBOCLAW

Coin: [[ROBOCLAW-32ac3140]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.39 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.39 (need >=0.82)
- [[Rule F3]] PASS: liq $26,566 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 110/32=3.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 101.454%, max drawdown -42.157%, 30m change -42.157%, first touch TP, hypothetical exit TP 25.192% → WIN
