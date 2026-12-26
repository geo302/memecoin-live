---
near_miss: "NM-3781"
symbol: "AZL"
contract: "0x1A9DCd1e00Bf0d4371509467C56F02dc3c778A8c"
detected_at: "2026-12-23T03:53:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/62=1.45 (need >=2)"
margin_diff: -0.548
margin_diff_pct: -27.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 128.663
max_drawdown_pct: -1.483
chg_30m_pct: 93.063
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.347
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3781 AZL

Coin: [[AZL-1a9d8a8c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/62=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +476% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.85 (need >=0.82)
- [[Rule F3]] PASS: liq $28,916 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/62=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 128.663%, max drawdown -1.483%, 30m change 93.063%, first touch TP, hypothetical exit TP 51.347% → WIN
