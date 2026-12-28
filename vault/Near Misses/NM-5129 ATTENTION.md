---
near_miss: "NM-5129"
symbol: "ATTENTION"
contract: "0xc616c8b4805793716c1fb57f69eefb1d477271fd"
detected_at: "2026-12-26T12:12:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.262
margin_diff_pct: -31.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.28
max_drawdown_pct: -51.567
chg_30m_pct: 53.422
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -52.526
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5129 ATTENTION

Coin: [[ATTENTION-c61671fd]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +122.34% (need +50..+300), 1h +122.34% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $25,630 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/24=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 58.28%, max drawdown -51.567%, 30m change 53.422%, first touch SL, hypothetical exit STOP -52.526% → LOSS
