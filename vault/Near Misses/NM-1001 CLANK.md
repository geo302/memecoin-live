---
near_miss: "NM-1001"
symbol: "CLANK"
contract: "0xb20000000000000000000091693586C163588126"
detected_at: "2026-12-16T03:17:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.26 (need >=0.82)"
margin_diff: -0.555
margin_diff_pct: -67.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 162.585
max_drawdown_pct: 0.0
chg_30m_pct: 140.108
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.133
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1001 CLANK

Coin: [[CLANK-b2008126]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.26 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.26 (need >=0.82)
- [[Rule F3]] PASS: liq $25,457 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/10=2.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 162.585%, max drawdown 0.0%, 30m change 140.108%, first touch TP, hypothetical exit TP 29.133% → WIN
