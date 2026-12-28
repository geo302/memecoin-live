---
near_miss: "NM-0711"
symbol: "Priceless"
contract: "0xb20000000000000000000027D35272C11c455a8D"
detected_at: "2026-12-14T10:00:11-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.39 (need >=0.82)"
margin_diff: -0.427
margin_diff_pct: -52.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 179.651
max_drawdown_pct: -5.209
chg_30m_pct: 174.151
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.403
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0711 Priceless

Coin: [[Priceless-b2005a8d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.39 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +113% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.39 (need >=0.82)
- [[Rule F3]] PASS: liq $27,859 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/17=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 179.651%, max drawdown -5.209%, 30m change 174.151%, first touch TP, hypothetical exit TP 39.403% → WIN
