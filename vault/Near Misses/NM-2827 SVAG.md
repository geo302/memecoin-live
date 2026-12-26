---
near_miss: "NM-2827"
symbol: "SVAG"
contract: "0xb200000000000000000000c6BFaaf26aAd50f901"
detected_at: "2026-12-20T14:52:19-05:00"
failed_check: "WP"
failed_detail: "winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h)"
margin_diff: null
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.235
max_drawdown_pct: -14.722
chg_30m_pct: 11.718
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.795
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/WP", "win"]
---
# Near miss NM-2827 SVAG

Coin: [[SVAG-b200f901]]  ·  Failed only: [[Rule WP]]  ·  [[Near Misses]]

Never traded. Failed **WP**: winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h)

## All checks
- [[Rule F1]] PASS: 5m +67.2% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.44 (need >=0.82)
- [[Rule F3]] PASS: liq $67,538 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 591/280=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.66 (need >=12)
- [[Rule WP]] FAIL: winner_pattern unmet: age>=6h/unknown (needs fresh_launch <6h)
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 23.8%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 23.235%, max drawdown -14.722%, 30m change 11.718%, first touch TP, hypothetical exit TP 20.795% → WIN
