---
near_miss: "NM-1728"
symbol: "EARTH"
contract: "0xAfC7CbC3f2d3b559Be91EC5fe736BB16fe539Bd5"
detected_at: "2026-12-18T07:30:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/81=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.62
max_drawdown_pct: 0.0
chg_30m_pct: 28.62
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.074
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1728 EARTH

Coin: [[EARTH-afc79bd5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/81=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $35,514 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/81=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.62%, max drawdown 0.0%, 30m change 28.62%, first touch TP, hypothetical exit TP 26.074% → WIN
