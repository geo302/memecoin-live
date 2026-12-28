---
near_miss: "NM-0431"
symbol: "CALYPSO"
contract: "0x929dcDC80a516723541386d44101C4520E07Ab33"
detected_at: "2026-12-11T15:54:26-05:00"
failed_check: "F3"
failed_detail: "liq $15,863 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4137
margin_diff_pct: -20.69
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 225.246
max_drawdown_pct: -21.24
chg_30m_pct: 183.844
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.795
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0431 CALYPSO

Coin: [[CALYPSO-929dab33]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,863 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +3173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.89 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,863 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 231/86=2.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 225.246%, max drawdown -21.24%, 30m change 183.844%, first touch SL, hypothetical exit STOP -11.795% → LOSS
