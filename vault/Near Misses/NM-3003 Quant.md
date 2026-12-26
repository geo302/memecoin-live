---
near_miss: "NM-3003"
symbol: "Quant"
contract: "0x22C973b8863AA84321ACe4868C988Dd6d15769Ff"
detected_at: "2026-12-21T01:49:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/56=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.558
max_drawdown_pct: -4.289
chg_30m_pct: 21.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.15
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3003 Quant

Coin: [[Quant-22c969ff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/56=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/56=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.558%, max drawdown -4.289%, 30m change 21.558%, first touch TP, hypothetical exit TP 19.15% → WIN
