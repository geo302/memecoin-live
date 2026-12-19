---
near_miss: "NM-0598"
symbol: "ANTS"
contract: "0x0E93E8bEF7b06439CB58049a49619a067C98fF4f"
detected_at: "2026-12-13T07:34:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/83=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.503
max_drawdown_pct: -6.561
chg_30m_pct: 22.675
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -8.411
hypothetical_outcome: "LOSS"
smart_wallet_count: 60
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0598 ANTS

Coin: [[ANTS-0e93ff4f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/83=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.47% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $57,852 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/83=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 19.4%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 33.503%, max drawdown -6.561%, 30m change 22.675%, first touch TP, hypothetical exit BREAKEVEN -8.411% → LOSS
