---
near_miss: "NM-4041"
symbol: "RATTLE"
contract: "0xb20000000000000000000001D6b7c352ff3E47E9"
detected_at: "2026-12-23T21:00:12-05:00"
failed_check: "F1"
failed_detail: "5m +9.54% (need +50..+300), 1h +820% (need <= +3500)"
margin_diff: -40.46
margin_diff_pct: -80.92
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.856
max_drawdown_pct: -10.377
chg_30m_pct: 1.279
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.477
hypothetical_outcome: "WIN"
smart_wallet_count: 43
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-4041 RATTLE

Coin: [[RATTLE-b20047e9]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +9.54% (need +50..+300), 1h +820% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +9.54% (need +50..+300), 1h +820% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $77,526 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 156/65=2.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 28.856%, max drawdown -10.377%, 30m change 1.279%, first touch TP, hypothetical exit TP 19.477% → WIN
