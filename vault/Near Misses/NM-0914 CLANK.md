---
near_miss: "NM-0914"
symbol: "CLANK"
contract: "0xB200000000000000000000bD5e61096159267467"
detected_at: "2026-12-15T21:03:21-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.233
margin_diff_pct: -28.41
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 117.097
max_drawdown_pct: 0.0
chg_30m_pct: 101.355
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.298
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0914 CLANK

Coin: [[CLANK-b2007467]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +56.4% (need +50..+300), 1h +293% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $41,224 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/22=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 117.097%, max drawdown 0.0%, 30m change 101.355%, first touch TP, hypothetical exit TP 30.298% → WIN
