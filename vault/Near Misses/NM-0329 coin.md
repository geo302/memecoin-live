---
near_miss: "NM-0329"
symbol: "你好"
contract: "0xB2000000000000000000000F42cAF129173DC89b"
detected_at: "2026-12-09T09:59:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 488/446=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 186.263
max_drawdown_pct: -2.808
chg_30m_pct: 108.99
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.327
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0329 coin

Coin: [[coin-b200c89b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 488/446=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60% (need +50..+300), 1h +701% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.31 (need >=0.82)
- [[Rule F3]] PASS: liq $47,283 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 488/446=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 186.263%, max drawdown -2.808%, 30m change 108.99%, first touch TP, hypothetical exit BREAKEVEN -2.327% → LOSS
