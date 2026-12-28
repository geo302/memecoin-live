---
near_miss: "NM-3232"
symbol: "SOLC"
contract: "0x6E3a12D25DEfc289C464C703e61d86d93740fe02"
detected_at: "2026-12-21T18:00:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/60=1.32 (need >=2)"
margin_diff: -0.683
margin_diff_pct: -34.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.367
max_drawdown_pct: 0.0
chg_30m_pct: 35.367
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.687
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3232 SOLC

Coin: [[SOLC-6e3afe02]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/60=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $39,759 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/60=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.367%, max drawdown 0.0%, 30m change 35.367%, first touch TP, hypothetical exit TP 32.687% → WIN
