---
near_miss: "NM-0146"
symbol: "P=NIS"
contract: "0x46b3aEaE810edcF7D3e20FE2c6923a58c02524bb"
detected_at: "2026-12-05T12:53:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 969/517=1.87 (need >=2)"
margin_diff: -0.126
margin_diff_pct: -6.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.771
max_drawdown_pct: -100.0
chg_30m_pct: -100.0
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.028
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0146 PNIS

Coin: [[PNIS-46b324bb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 969/517=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +88.43% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 10.27 (need >=0.82)
- [[Rule F3]] PASS: liq $30,571 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 969/517=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 1.771%, max drawdown -100.0%, 30m change -100.0%, first touch SL, hypothetical exit STOP -15.028% → LOSS
