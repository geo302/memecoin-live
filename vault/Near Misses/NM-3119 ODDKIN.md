---
near_miss: "NM-3119"
symbol: "ODDKIN"
contract: "0x997F69a9FaFa6267B7303291D4042241f3A6ab53"
detected_at: "2026-12-21T10:36:15-05:00"
failed_check: "F3"
failed_detail: "liq $15,298 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4702
margin_diff_pct: -23.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.422
max_drawdown_pct: -96.876
chg_30m_pct: -96.876
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.868
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3119 ODDKIN

Coin: [[ODDKIN-997fab53]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,298 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +81.39% (need +50..+300), 1h +2839% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.00 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,298 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 227/74=3.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 50.422%, max drawdown -96.876%, 30m change -96.876%, first touch TP, hypothetical exit TP 33.868% → WIN
