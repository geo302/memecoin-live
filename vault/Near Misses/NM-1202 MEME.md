---
near_miss: "NM-1202"
symbol: "MEME"
contract: "0x99A1D2284d057CdC97aD12C06657E0Ee8bE6794a"
detected_at: "2026-12-16T20:01:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/68=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.182
max_drawdown_pct: 0.0
chg_30m_pct: 20.182
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.802
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1202 MEME

Coin: [[MEME-99a1794a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/68=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $34,359 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/68=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.182%, max drawdown 0.0%, 30m change 20.182%, first touch neither, hypothetical exit TIME_30M 17.802% → WIN
