---
near_miss: "NM-5299"
symbol: "CANDLE"
contract: "0xFdF1348A3ba2A142AeA44de0c658669f9F43FFe6"
detected_at: "2026-12-26T21:10:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.332
margin_diff_pct: -40.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.991
max_drawdown_pct: 0.0
chg_30m_pct: 67.991
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.658
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5299 CANDLE

Coin: [[CANDLE-fdf1ffe6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $36,273 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/20=2.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 4.0%, hp n/r]

## 30-minute tracking
status done, max gain 67.991%, max drawdown 0.0%, 30m change 67.991%, first touch TP, hypothetical exit TP 23.658% → WIN
