---
trade: 61
run: 2
symbol: "AMM"
name: "Autonomous Market Maker"
contract: "0x750445FB1b1010dDf0DEA5412EC17e63793081be"
pair: "0x74820607cce46fc32745ff98b925348b55cd440464f09b184e761cebbe25e5d1"
result: "loss"
pnl_usd: -5.225292
pnl_pct: -4.281974
exit_type: "STOP"
exit_reason: "Stop-loss hit (price 9.394e-05 <= stop 9.525e-05)"
entry_time: "2026-12-12T22:25:56-05:00"
exit_time: "2026-12-12T22:25:59.844722-05:00"
entry_price: 0.000102
exit_price: 9.8e-05
usd_in: 122.03
hold_time: "0m 03s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 24406.46
peak_price: 0.000102
max_drawdown_pct: -8.275963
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
smart_wallet_count: 27
smart_wallets: ["0x42b4a6a5f422b1095a38aff4c237c1195e9143f4", "0xe1af86de0e7f660cb6858c144ccc61ef0e1b0fc7", "0xbcb47a649d572fec98254f0fbbca6850aa1b6bd7", "0xc8abe77da874e049eed85eedacbc200a07c515d1", "0x2bee32f1bd120e68c798bcc221412458ef51293e", "0xd507d28ab3b15d738ac558599d5a3a8ccbe28032", "0xccc684f8a02d50e2b20991b22c2a8740b31808ed", "0xa3db7d6386bf0a223e9a98b916dece389085e02a", "0x6e322122d4e24512b78a9f480ad7e9399c944401", "0x6e763820bcc9471b3c297297769f37e7b0ec1b7a", "0x1c94eff7ad14358bcd1e0b3baef94b5a5fb5bbbf", "0xa6ddec18293011cbbb78bb46dfabdbaf573f5306", "0x7d5dd36cade1e5d3b0c86bd0536899b422bb4a65", "0xa2aec0da95a867014706e91cbe8a868c5cc0d277", "0x81a0bdd623168007b1b611787d3054f932dee232", "0x2a263f50e7a0377faad23bf1f7fdb703d6e870fa", "0xfad370a7631b6078078594e8383be6a8e98c2eed", "0x774c2218a9fc0fe2b6c5cc636becbd90528cc856", "0xde2e42e2908656bb799ce8d31701cbb372bfe6bc", "0x6912d362c7f52c2e770a8242616993ab57902d98", "0x81997e08df1d5f79388928c84b17dd5ada554a8b", "0xbd84b08fa16a9e6b4769267632eb2509769d6692", "0x4e40ceacc9d16dad54f90daffd3a7291cacc0884", "0xfbae59d731f46b5f52b3cb4f716bb81c86dfe770", "0x8f8763e650c0b6b15b2ded94868f2355a8d868e7", "0xd12625e39357e0d7b6160c795d09eefe22889828", "0x97664e66aaa464782da2694ddb31b0619963032d"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: false
tags: ["trade", "run2", "loss", "exit/stop"]
---
# R2-T61 AMM

Coin: [[AMM-750481be]]  ·  Exit: [[Exit STOP]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -4.28% ($-5.2253)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +237% (need +50..+300), 1h +551% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.39 (need >=0.82)
- [[Rule F3]] **PASS**: liq $24,406 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 81/40=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001011->0.000101 (-0.1%, need -5%..+10%), liq $24,406->$24,390 (-0.1%, need >=-5%), 5m +236% (need +50..+300), buys/sells 84/42=2.00 (need >=2)
- [[Rule b]] **PASS**: score 14.44 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 27 → [[Smart Wallets]]

**F7 detail:** F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## Why I entered
winner_pattern: 1h +551% 5m +237%, 1h buys/sells 81/40, vol1h/liq 1.39, score 14.44; smart wallets 27 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $122.03 (1% of $24,406 liq = $244.06, cap 5% eq $535.52, 95% cash $10,174.90; binding: 1% liq; x0.5 young pool <1h (age 5m) from $244.06); honeypot: not indexed (HTTP 404 Token not found) | GATE ALL PASS: F1 PASS 5m +237% (need +50..+300), 1h +551% (need <= +3500); F2 PASS vol1h/liq 1.39 (need >=0.82); F3 PASS liq $24,406 (need >=$20k); F4 PASS buys/sells 81/40=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001011->0.000101 (-0.1%, need -5%..+10%), liq $24,406->$24,390 (-0.1%, need >=-5%), 5m +236% (need +50..+300), buys/sells 84/42=2.00 (need >=2)

## Exit
Stop-loss hit (price 9.394e-05 <= stop 9.525e-05)

## Mistake
Loss -4.3% ($-5.23): Stop-loss hit (price 9.394e-05 <= stop 9.525e-05). stop gap: market 9.394e-05 was 1.4% below the stop 9.525e-05; filled -4.3% vs planned -10%. Entry facts: entry score 14.44, liq $24,406; 5m +237% / 1h +551%; vol1h/liq 1.39; 1h buys/sells 81/40; held 0m 03s.

## Lesson
stop gapped: on these pools the real loss is the next printed price, not -10%; size for the gap.

Lesson topics: [[Lesson - Stop gaps]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x74820607cce46fc32745ff98b925348b55cd440464f09b184e761cebbe25e5d1
