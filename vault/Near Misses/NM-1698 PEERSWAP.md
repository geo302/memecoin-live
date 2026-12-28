---
near_miss: "NM-1698"
symbol: "PEERSWAP"
contract: "0x31eE12e4750746A3aAc1E7e676a49Aa5a4AF8Aff"
detected_at: "2026-12-18T05:25:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/58=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.318
max_drawdown_pct: 0.0
chg_30m_pct: 39.318
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.559
hypothetical_outcome: "WIN"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1698 PEERSWAP

Coin: [[PEERSWAP-31ee8aff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/58=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $33,643 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/58=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.318%, max drawdown 0.0%, 30m change 39.318%, first touch TP, hypothetical exit TP 36.559% → WIN
