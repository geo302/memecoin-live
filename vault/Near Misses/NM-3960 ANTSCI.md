---
near_miss: "NM-3960"
symbol: "ANTSCI"
contract: "0xAFA2E88FC7A12B76Fea98c3CaB4508886d53869c"
detected_at: "2026-12-23T15:35:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.227
margin_diff_pct: -27.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 82.573
max_drawdown_pct: 0.0
chg_30m_pct: 82.573
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.708
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3960 ANTSCI

Coin: [[ANTSCI-afa2869c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +269% (need +50..+300), 1h +269% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $30,235 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/9=3.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 82.573%, max drawdown 0.0%, 30m change 82.573%, first touch TP, hypothetical exit TP 32.708% → WIN
