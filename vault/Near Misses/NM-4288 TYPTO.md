---
near_miss: "NM-4288"
symbol: "TYPTO"
contract: "0xb200000000000000000000775E3FcC106549a610"
detected_at: "2026-12-24T10:16:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.232
margin_diff_pct: -28.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 516.475
max_drawdown_pct: -4.767
chg_30m_pct: 512.32
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.393
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4288 TYPTO

Coin: [[TYPTO-b200a610]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $35,158 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/16=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 516.475%, max drawdown -4.767%, 30m change 512.32%, first touch TP, hypothetical exit TP 23.393% → WIN
