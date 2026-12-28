---
near_miss: "NM-4335"
symbol: "PARICHKA"
contract: "0xB2000000000000000000001CBDB7dcd61b6BBDCe"
detected_at: "2026-12-24T13:20:34-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.381
margin_diff_pct: -46.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 154.11
max_drawdown_pct: -7.807
chg_30m_pct: 58.712
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.746
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4335 PARICHKA

Coin: [[PARICHKA-b200bdce]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $28,743 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/21=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 154.11%, max drawdown -7.807%, 30m change 58.712%, first touch TP, hypothetical exit TP 23.746% → WIN
