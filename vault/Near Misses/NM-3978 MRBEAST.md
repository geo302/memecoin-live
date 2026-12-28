---
near_miss: "NM-3978"
symbol: "MRBEAST"
contract: "0x0Aa8aAa512f48f22f4c8c4962bD3006FD4d4D69D"
detected_at: "2026-12-23T16:42:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/65=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.779
max_drawdown_pct: 0.0
chg_30m_pct: 4.843
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.767
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3978 MRBEAST

Coin: [[MRBEAST-0aa8d69d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/65=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +252% (need +50..+300), 1h +252% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $42,739 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/65=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.779%, max drawdown 0.0%, 30m change 4.843%, first touch neither, hypothetical exit TIME_30M 2.767% → WIN
