---
near_miss: "NM-0259"
symbol: "你好"
contract: "0x87830F2d4A388cEAa968ab075bCbe7693cb75f1A"
detected_at: "2026-12-08T05:20:59-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.76 (need >=0.82)"
margin_diff: -0.063
margin_diff_pct: -7.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 107.278
max_drawdown_pct: -2.416
chg_30m_pct: 77.843
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.048
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0259 coin

Coin: [[coin-87835f1a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.76 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +488% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.76 (need >=0.82)
- [[Rule F3]] PASS: liq $22,237 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/28=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 107.278%, max drawdown -2.416%, 30m change 77.843%, first touch TP, hypothetical exit TP 22.048% → WIN
