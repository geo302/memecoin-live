---
near_miss: "NM-0225"
symbol: "COOL"
contract: "0x9A021917b5Bda4149a43093349d229d51E95D777"
detected_at: "2026-12-07T20:53:18-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.209
margin_diff_pct: -25.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.612
max_drawdown_pct: 0.0
chg_30m_pct: 10.612
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.422
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0225 COOL

Coin: [[COOL-9a02d777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,288 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/40=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.612%, max drawdown 0.0%, 30m change 10.612%, first touch neither, hypothetical exit F6_TIME 8.422% → WIN
