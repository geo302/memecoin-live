---
near_miss: "NM-5181"
symbol: "IMP"
contract: "0x258BBCeb75b91Bd1c3ef9E2EBda12ffA271DD406"
detected_at: "2026-12-26T14:45:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.331
margin_diff_pct: -40.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.77
max_drawdown_pct: 0.0
chg_30m_pct: 46.099
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.671
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5181 IMP

Coin: [[IMP-258bd406]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $39,955 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/26=2.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 52.77%, max drawdown 0.0%, 30m change 46.099%, first touch TP, hypothetical exit TP 20.671% → WIN
