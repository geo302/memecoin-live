---
near_miss: "NM-0347"
symbol: "ACR"
contract: "0x6f5A6aE929DAb7353C774914ef44B6E4C1B3C4Cf"
detected_at: "2026-12-09T15:09:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 126/88=1.43 (need >=2)"
margin_diff: -0.568
margin_diff_pct: -28.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.678
max_drawdown_pct: 0.0
chg_30m_pct: 12.995
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.757
hypothetical_outcome: "WIN"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0347 ACR

Coin: [[ACR-6f5ac4cf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 126/88=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.79% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $89,497 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 126/88=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 13.8%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 18.678%, max drawdown 0.0%, 30m change 12.995%, first touch neither, hypothetical exit TIME_30M 10.757% → WIN
