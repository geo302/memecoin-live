---
near_miss: "NM-1191"
symbol: "meme"
contract: "0x0B05979ff4539CD03f5608b9734Ebd88B349DFfD"
detected_at: "2026-12-16T19:03:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/59=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.605
max_drawdown_pct: 0.0
chg_30m_pct: 16.605
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.296
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1191 meme

Coin: [[meme-0b05dffd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/59=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $33,392 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/59=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.605%, max drawdown 0.0%, 30m change 16.605%, first touch neither, hypothetical exit TIME_30M 14.296% → WIN
