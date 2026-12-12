---
near_miss: "NM-0427"
symbol: "CALYPSO"
contract: "0x48D7D7984bEbba855Dd83C1ecbaf3A1c3a7B689e"
detected_at: "2026-12-11T15:28:35-05:00"
failed_check: "F3"
failed_detail: "liq $15,321 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4679
margin_diff_pct: -23.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 817.623
max_drawdown_pct: -97.049
chg_30m_pct: -97.049
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 159.913
hypothetical_outcome: "WIN"
smart_wallet_count: 70
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-0427 CALYPSO

Coin: [[CALYPSO-48d7689e]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,321 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +2978% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.69 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,321 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 213/94=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 817.623%, max drawdown -97.049%, 30m change -97.049%, first touch TP, hypothetical exit TP 159.913% → WIN
