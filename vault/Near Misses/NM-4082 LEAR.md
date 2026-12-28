---
near_miss: "NM-4082"
symbol: "LEAR"
contract: "0x547dc661B632d76CCA27C4dcBe52F01804dDfC0f"
detected_at: "2026-12-23T23:13:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/65=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.938
max_drawdown_pct: 0.0
chg_30m_pct: 41.721
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 45.008
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4082 LEAR

Coin: [[LEAR-547dfc0f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/65=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $39,219 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/65=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 47.938%, max drawdown 0.0%, 30m change 41.721%, first touch TP, hypothetical exit TP 45.008% → WIN
