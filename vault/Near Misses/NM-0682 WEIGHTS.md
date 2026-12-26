---
near_miss: "NM-0682"
symbol: "WEIGHTS"
contract: "0x5Eb6B72dD7d106A828f7d6521e8985E84C9d0B07"
detected_at: "2026-12-14T01:45:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 519/341=1.52 (need >=2)"
margin_diff: -0.478
margin_diff_pct: -23.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.537
max_drawdown_pct: -29.593
chg_30m_pct: -1.111
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.821
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0682 WEIGHTS

Coin: [[WEIGHTS-5eb60b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 519/341=1.52 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.55% (need +50..+300), 1h +599% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.57 (need >=0.82)
- [[Rule F3]] PASS: liq $65,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 519/341=1.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 9.537%, max drawdown -29.593%, 30m change -1.111%, first touch SL, hypothetical exit STOP -15.821% → LOSS
