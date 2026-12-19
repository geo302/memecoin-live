---
near_miss: "NM-0325"
symbol: "你好"
contract: "0xcc085B4a14c2A861c20b8E35b6e26dBE6593BEd2"
detected_at: "2026-12-09T09:20:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 150/95=1.58 (need >=2)"
margin_diff: -0.421
margin_diff_pct: -21.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.632
max_drawdown_pct: -24.575
chg_30m_pct: -0.88
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.863
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0325 coin

Coin: [[coin-cc08bed2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 150/95=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.38% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.59 (need >=0.82)
- [[Rule F3]] PASS: liq $47,603 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 150/95=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 11.632%, max drawdown -24.575%, 30m change -0.88%, first touch SL, hypothetical exit STOP -18.863% → LOSS
