---
near_miss: "NM-3720"
symbol: "RATTLE"
contract: "0xB20000000000000000000021dcCe6828613dF85b"
detected_at: "2026-12-23T00:13:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 224/133=1.68 (need >=2)"
margin_diff: -0.316
margin_diff_pct: -15.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.114
max_drawdown_pct: 0.0
chg_30m_pct: 26.239
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.882
hypothetical_outcome: "WIN"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3720 RATTLE

Coin: [[RATTLE-b200f85b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 224/133=1.68 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +74.53% (need +50..+300), 1h +350% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.44 (need >=0.82)
- [[Rule F3]] PASS: liq $98,805 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 224/133=1.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 27.114%, max drawdown 0.0%, 30m change 26.239%, first touch TP, hypothetical exit TP 22.882% → WIN
