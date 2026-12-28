---
near_miss: "NM-0418"
symbol: "FLOW"
contract: "0xB2000000000000000000000bCB0cE1F3F66E1d37"
detected_at: "2026-12-11T10:23:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.73 (need >=0.82)"
margin_diff: -0.087
margin_diff_pct: -10.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.198
max_drawdown_pct: -42.682
chg_30m_pct: -15.141
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -43.817
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0418 FLOW

Coin: [[FLOW-b2001d37]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.73 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +52.54% (need +50..+300), 1h +903% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.73 (need >=0.82)
- [[Rule F3]] PASS: liq $37,918 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/24=3.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.198%, max drawdown -42.682%, 30m change -15.141%, first touch SL, hypothetical exit STOP -43.817% → LOSS
