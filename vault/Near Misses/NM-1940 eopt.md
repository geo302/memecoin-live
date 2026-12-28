---
near_miss: "NM-1940"
symbol: "e/opt"
contract: "0x91FC6944b0A0Bcd12d716D94E40Ff4913505945f"
detected_at: "2026-12-18T18:43:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/59=1.32 (need >=2)"
margin_diff: -0.678
margin_diff_pct: -33.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.098
max_drawdown_pct: -1.781
chg_30m_pct: -1.781
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.726
hypothetical_outcome: "LOSS"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1940 eopt

Coin: [[eopt-91fc945f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/59=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $41,140 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/59=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.098%, max drawdown -1.781%, 30m change -1.781%, first touch neither, hypothetical exit F6_TIME -3.726% → LOSS
