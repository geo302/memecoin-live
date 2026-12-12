---
trade: 50
run: 2
symbol: "BOX"
name: "Gifted Stock"
contract: "0xD97aa2D0BcEe6a5461552E50bF5f1fd12a72B0C5"
pair: "0x7b396ddad1d70ce7cd3f73217e56b3203013d5298cc60d2b8d4a774439bb350c"
result: "loss"
pnl_usd: -21.595923
pnl_pct: -8.709438
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 1.502e-04 <= stop 1.509e-04)"
entry_time: "2026-12-10T16:24:17-05:00"
exit_time: "2026-12-10T16:24:58.851686-05:00"
entry_price: 0.000162
exit_price: 0.000148
usd_in: 247.96
hold_time: "0m 41s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 49590.74
peak_price: 0.000174
max_drawdown_pct: -13.491991
checks_source: "live entry checks"
check_F1: "PASS"
check_F2: "PASS"
check_F3: "PASS"
check_F4: "PASS"
check_F5: "PASS"
check_F7: "PASS"
check_F8: "PASS"
check_b: "PASS"
check_WP: "PASS"
f7_status: "PASS"
f7_reasons: []
smart_wallet_count: 44
smart_wallets: ["0xdba53853dca0899927bf5c1da7bc066a4c90a537", "0xddc28485be05a0d24e11668626328710333a5c75", "0x40e56fa7759c1bdc67764fcd76c8ee7bc9486c08", "0x43a36afa438fc1805a646fddeee38b291cc3ea6f", "0x611a109f519ebd6c942fba1975cb5e4941deb12c", "0x7e0d57744e835a3ce0576d9611e253b244372ddc", "0x917cb8771815c839c10b164a3540c465fad0bbd3", "0x98c43da65205b7c53a857d79f3d1f6fbc0b76fa5", "0x1df3160f73fd6c1bec394c51fc20b7b2a91d6330", "0xc00ad2eb66751876d3f24a26c1106b5684d5e7df", "0xf1adfb27f32af31ed295823d29c9dae856c04df7", "0x1e03fa0a2d55da323b2a84fa5e311e401065d2aa", "0x6fe91fe680af45c89c73eb5a0f3ff94da2c3daee", "0xfd614a5a1fed28507aacf2e477deaef2df035913", "0x15824f97f20eaabf552f13c10718e5be7487d47d", "0x1ab6f2a7b42cc27eaf8131e0d5a38ec3589ff92f", "0x2e76aeab6a16c380e64ab26af30d493c99a00000", "0x8fdb25e2e4c2eda1755be251a13e057d185d8928", "0xe28601398a5448d1147e6e8b0e0c6d686f0d216d", "0x6fc950e836f7dc42a84e365973da27afb54d3aec", "0x67337a62e42f0e021323d4feeec22ddf431aa8ae", "0x6f58db8b1e4c85947942107ce7d588e1a4ec3f62", "0xaab287c44dda11bd38759cdf8394389fc3a62bfc", "0x20b8f72383d6b0a3e31ebe2bc8569b08a9433e60", "0x29909b9c97845d5eb998b4aa41664a46c5dc35c6", "0x229668443745ec991a4292fcc3768f48edf3f103", "0x7c8e6628f2701c036f6ce5ccc285b94d0a268aca", "0xb2d8c700b05437547c2eeef189e117fdf0f4442d", "0x8b0ad0a12e580ff49170557c58f7eb0060da892e", "0x2bc6e46dd181998677a7226c753005d35b6bef2d", "0x8da54bc39b8b03b0972b6bc3da28d51369bd8a73", "0xb578589e0fcad8892294db368ee76fc88273d629", "0x30862cf5d0db892f2d59225a01a858d20ca48164", "0xd84b3586e55df341549c3e7d1b1f7f0c5b2154b3", "0x6db1ffebb98e4c5f9d26633730aca1693204e67d", "0xe5eebaf6948b709db246f7989dd2329cd94f380f", "0x037e6b68ca866598d464a370afa060e4583aa0b8", "0x92a8d5ce2ecc201be0d707f4922ab6484bb50d61", "0x1ad2cdd2537236b54710a616eb3955cf8c3a8151", "0x28ddf82febffc3696dd66738af1ec162dc1189c8", "0x4aa6e34b80bf2f14149eba2fa759aabc926c1cb7", "0x9bf23826df180e2f8ed9ecfd9b7ea6de3bb87ee4", "0xb878a06dde8e7e8dbc61d94c89b7bc9ad6b9183d", "0xe9f317380548b9b31a9c3b860d6d09bf098fc61b"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T50 BOX

Coin: [[BOX-d97ab0c5]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -8.71% ($-21.5959)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +103% (need +50..+300), 1h +993% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] **PASS**: liq $49,591 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 400/198=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001376->0.0001447 (+5.2%, need -5%..+10%), liq $49,591->$51,142 (+3.1%, need >=-5%), 5m +79.23% (need +50..+300), buys/sells 420/206=2.04 (need >=2)
- [[Rule b]] **PASS**: score 14.87 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 44 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +993% 5m +103%, 1h buys/sells 400/198, vol1h/liq 1.83, score 14.87; smart wallets 44 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $247.96 (1% of $49,591 liq = $495.91, cap 5% eq $535.26, 95% cash $10,169.98; binding: 1% liq; x0.5 young pool <1h (age 10m) from $495.91); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +103% (need +50..+300), 1h +993% (need <= +3500); F2 PASS vol1h/liq 1.83 (need >=0.82); F3 PASS liq $49,591 (need >=$20k); F4 PASS buys/sells 400/198=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001376->0.0001447 (+5.2%, need -5%..+10%), liq $49,591->$51,142 (+3.1%, need >=-5%), 5m +79.23% (need +50..+300), buys/sells 420/206=2.04 (need >=2)

## Exit
Stop-loss hit (price 1.502e-04 <= stop 1.509e-04)

## Mistake
Loss -8.7% ($-21.60): Stop-loss hit (price 1.502e-04 <= stop 1.509e-04). stop gap: market 0.0001502 was 0.4% below the stop 0.0001509; filled -8.7% vs planned -10%; re-entry: same contract as #49 closed 2 min earlier (win). Entry facts: entry score 14.87, liq $49,591; 5m +103% / 1h +993%; vol1h/liq 1.83; 1h buys/sells 400/198; held 0m 41s.

## Lesson
ticker had been traded before; watch repeated tickers (copycat contracts) for a pattern; stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Re-entry and copycat tickers]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x7b396ddad1d70ce7cd3f73217e56b3203013d5298cc60d2b8d4a774439bb350c
