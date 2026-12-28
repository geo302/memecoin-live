---
near_miss: "NM-5417"
symbol: "RUSHPAD"
contract: "0x6e4F9885Fcc3db0D1770D0f9c7CaCf60b50d9954"
detected_at: "2026-12-27T17:04:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.513
margin_diff_pct: -62.56
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 134.95
max_drawdown_pct: 0.0
chg_30m_pct: 134.95
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 49.816
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5417 RUSHPAD

Coin: [[RUSHPAD-6e4f9954]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $33,770 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/16=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 134.95%, max drawdown 0.0%, 30m change 134.95%, first touch TP, hypothetical exit TP 49.816% → WIN
