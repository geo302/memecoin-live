---
near_miss: "NM-5426"
symbol: "RUSHPAD"
contract: "0x98216fA59a85651e60953cF66Ef1C092f532dF86"
detected_at: "2026-12-27T18:04:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.459
margin_diff_pct: -55.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 146.527
max_drawdown_pct: -1.004
chg_30m_pct: 146.527
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.942
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5426 RUSHPAD

Coin: [[RUSHPAD-9821df86]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $33,764 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/16=2.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 24.0%, hp n/r]

## 30-minute tracking
status done, max gain 146.527%, max drawdown -1.004%, 30m change 146.527%, first touch TP, hypothetical exit TP 49.942% → WIN
