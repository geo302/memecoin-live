---
near_miss: "NM-2215"
symbol: "WHOSRIGHT"
contract: "0x68aB84b618a15426bC16Db3B915882C44561a189"
detected_at: "2026-12-19T07:59:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/50=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.785
max_drawdown_pct: 0.0
chg_30m_pct: 37.976
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.729
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2215 WHOSRIGHT

Coin: [[WHOSRIGHT-68aba189]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/50=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,175 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/50=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.785%, max drawdown 0.0%, 30m change 37.976%, first touch TP, hypothetical exit TP 26.729% → WIN
