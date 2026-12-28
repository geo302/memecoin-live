---
near_miss: "NM-3400"
symbol: "RYOSHI"
contract: "0x17BdC1fb721798D9C93eD808343161722a484cB7"
detected_at: "2026-12-22T04:13:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/59=1.27 (need >=2)"
margin_diff: -0.729
margin_diff_pct: -36.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.412
max_drawdown_pct: -13.212
chg_30m_pct: -11.166
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.93
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3400 RYOSHI

Coin: [[RYOSHI-17bd4cb7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/59=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $40,054 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/59=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.412%, max drawdown -13.212%, 30m change -11.166%, first touch SL, hypothetical exit STOP -14.93% → LOSS
