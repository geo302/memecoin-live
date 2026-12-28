---
near_miss: "NM-1571"
symbol: "CLANK"
contract: "0xB200000000000000000000A73b4B8eEf2AED7831"
detected_at: "2026-12-17T19:27:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.177
margin_diff_pct: -21.59
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 169.974
max_drawdown_pct: 0.0
chg_30m_pct: 161.044
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.927
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1571 CLANK

Coin: [[CLANK-b2007831]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +50.55% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $28,079 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 43/20=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 169.974%, max drawdown 0.0%, 30m change 161.044%, first touch TP, hypothetical exit TP 36.927% → WIN
