---
near_miss: "NM-4659"
symbol: "bOHM"
contract: "0xB200000000000000000000B3B49B223F572C6F13"
detected_at: "2026-12-25T08:10:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 252/192=1.31 (need >=2)"
margin_diff: -0.688
margin_diff_pct: -34.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.973
max_drawdown_pct: 0.0
chg_30m_pct: 3.736
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.465
hypothetical_outcome: "WIN"
smart_wallet_count: 66
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4659 bOHM

Coin: [[bOHM-b2006f13]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 252/192=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +67% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.78 (need >=0.82)
- [[Rule F3]] PASS: liq $52,180 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 252/192=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 39.973%, max drawdown 0.0%, 30m change 3.736%, first touch TP, hypothetical exit TP 20.465% → WIN
