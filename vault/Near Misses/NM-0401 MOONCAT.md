---
near_miss: "NM-0401"
symbol: "MOONCAT"
contract: "0x185310AEBBa1A16ad17738e7518f31FF37bE0b07"
detected_at: "2026-12-10T20:49:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 414/273=1.52 (need >=2)"
margin_diff: -0.484
margin_diff_pct: -24.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.767
max_drawdown_pct: -23.164
chg_30m_pct: 40.689
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.209
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0401 MOONCAT

Coin: [[MOONCAT-18530b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 414/273=1.52 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.68% (need +50..+300), 1h +292% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.56 (need >=0.82)
- [[Rule F3]] PASS: liq $43,262 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 414/273=1.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 52.767%, max drawdown -23.164%, 30m change 40.689%, first touch SL, hypothetical exit STOP -11.209% → LOSS
