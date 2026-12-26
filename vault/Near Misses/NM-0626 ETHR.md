---
near_miss: "NM-0626"
symbol: "ETHR"
contract: "0x0457637Ff732192681f53Fa0846D11B48E08Cf4d"
detected_at: "2026-12-13T11:09:29-05:00"
failed_check: "F1"
failed_detail: "5m +7.29% (need +50..+300), 1h +2689% (need <= +3500)"
margin_diff: -42.71
margin_diff_pct: -85.42
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 166.495
max_drawdown_pct: -23.254
chg_30m_pct: 112.658
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.774
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0626 ETHR

Coin: [[ETHR-0457cf4d]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +7.29% (need +50..+300), 1h +2689% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +7.29% (need +50..+300), 1h +2689% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 10.36 (need >=0.82)
- [[Rule F3]] PASS: liq $22,052 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 575/262=2.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 166.495%, max drawdown -23.254%, 30m change 112.658%, first touch SL, hypothetical exit STOP -24.774% → LOSS
