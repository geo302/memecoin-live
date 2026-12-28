---
near_miss: "NM-0456"
symbol: "ENERGY"
contract: "0xB200000000000000000000352Fa16478Da4F6279"
detected_at: "2026-12-12T08:29:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 188/114=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.361
max_drawdown_pct: -5.214
chg_30m_pct: 14.618
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.566
hypothetical_outcome: "WIN"
smart_wallet_count: 77
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0456 ENERGY

Coin: [[ENERGY-b2006279]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 188/114=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +62.62% (need +50..+300), 1h +633% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $64,780 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 188/114=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 38.361%, max drawdown -5.214%, 30m change 14.618%, first touch TP, hypothetical exit TP 21.566% → WIN
