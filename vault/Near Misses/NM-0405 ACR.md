---
near_miss: "NM-0405"
symbol: "ACR"
contract: "0x6445d36c9Ef728711D5C1AABda5879c28315b482"
detected_at: "2026-12-11T00:25:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/79=1.56 (need >=2)"
margin_diff: -0.443
margin_diff_pct: -22.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.767
max_drawdown_pct: -45.109
chg_30m_pct: -45.109
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.429
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0405 ACR

Coin: [[ACR-6445b482]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/79=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.73% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $51,632 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/79=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 20.3%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 10.767%, max drawdown -45.109%, 30m change -45.109%, first touch SL, hypothetical exit F6_TIME -5.429% → LOSS
