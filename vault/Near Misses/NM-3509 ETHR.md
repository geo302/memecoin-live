---
near_miss: "NM-3509"
symbol: "ETHR"
contract: "0xDa1EF4105f709e1877B1B178D584bbA7053E5Efc"
detected_at: "2026-12-22T10:25:37-05:00"
failed_check: "F1"
failed_detail: "5m +27.93% (need +50..+300), 1h +2008% (need <= +3500)"
margin_diff: -22.07
margin_diff_pct: -44.14
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.286
max_drawdown_pct: -25.08
chg_30m_pct: 14.309
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.685
hypothetical_outcome: "LOSS"
smart_wallet_count: 49
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3509 ETHR

Coin: [[ETHR-da1e5efc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +27.93% (need +50..+300), 1h +2008% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +27.93% (need +50..+300), 1h +2008% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.10 (need >=0.82)
- [[Rule F3]] PASS: liq $48,193 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 226/108=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 26.286%, max drawdown -25.08%, 30m change 14.309%, first touch SL, hypothetical exit STOP -18.685% → LOSS
