---
near_miss: "NM-5252"
symbol: "Cryptokoin"
contract: "0x81641C1FB248e014751AE9b8EA51FDe3eb799AE6"
detected_at: "2026-12-26T18:38:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.27 (need >=0.82)"
margin_diff: -0.552
margin_diff_pct: -67.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.409
max_drawdown_pct: 0.0
chg_30m_pct: 41.946
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.279
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5252 Cryptokoin

Coin: [[Cryptokoin-81649ae6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.27 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.27 (need >=0.82)
- [[Rule F3]] PASS: liq $33,636 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/10=3.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 61.409%, max drawdown 0.0%, 30m change 41.946%, first touch TP, hypothetical exit TP 53.279% → WIN
