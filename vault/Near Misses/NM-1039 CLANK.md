---
near_miss: "NM-1039"
symbol: "CLANK"
contract: "0xb200000000000000000000D2B3934731bfd3F09C"
detected_at: "2026-12-16T06:26:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.486
margin_diff_pct: -59.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 263.035
max_drawdown_pct: -1.218
chg_30m_pct: 233.101
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.256
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1039 CLANK

Coin: [[CLANK-b200f09c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $26,030 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/7=6.86 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 263.035%, max drawdown -1.218%, 30m change 233.101%, first touch TP, hypothetical exit TP 53.256% → WIN
