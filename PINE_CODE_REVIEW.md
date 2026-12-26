# Pine Script code review

Reviewed 2026-12-25 at commit `c4902df`: all 20 `.pine` files plus the 3 extensionless scripts.

**Method.** Every file was read in full, and platform behaviour was checked against TradingView's documentation. Nothing was compiled or backtested, because Pine only runs on TradingView. Compile any snippet below before relying on it. No script was changed.

**Priority.** P1 = wrong result, or a setting that does nothing. P2 = misleading, fragile or slow. P3 = cleanup.

**Status.** Findings 1-11, 13 and 14 have since been edited in the scripts and still need testing on TradingView. All 12 edited scripts ran in PineTS 0.13.2 on synthetic data. The `2400` session text in MACD-V and Flip Flop is now `0000`. All scripts have since been converted to v6 and match their earlier output in PineTS, which does not enforce every v6 rule. The multi-timeframe option in `FlipFlop_IchimokuCloud` fails there, in unchanged code. Line numbers below refer to the reviewed commit.

## 1. Summary

| # | Priority | Script | Problem |
|---|---|---|---|
| 1 | P1 | Engulfing, CandlestickPatterns | ATR filter is ignored with default settings |
| 2 | P1 | CandlestickPatterns | "Over ATR" compares the range with the number 14, not with the ATR |
| 3 | P1 | STRG-KijunArrow-variant-2 | Exits use entry IDs that don't exist, so the stops never apply |
| 4 | P1 | STRG-KijunArrow-variant-2 | Closes and re-enters on every pullback bar; filter switches don't fully switch off |
| 5 | P1 | STRG-KijunArrow-variant-1 | "Use Predefined R/R" has nothing left to exit |
| 6 | P1 | STRG-HOLP | Up to 5 entries of 100% equity each; later exits overwrite earlier stops |
| 7 | P1 | STRG-BBForce | Second exit is sized from the position before the entry fills |
| 8 | P1 | Swoosh | The Vortex switch has no effect, and its bearish test looks wrong |
| 9 | P1 | QuantityQualityCommitment | "Quality" cancels out the candle range, so wicks are ignored |
| 10 | P1 | CommitmentGauge | Weights volume by the running total instead of each bar's own value |
| 11 | P1 | MACD-V | Histogram differs from the published MACD-V histogram |
| 12 | P1 | Flip Flop | Level disappears when two bars share the same high or low |
| 13 | P1 | Cloud | Multi-timeframe labels and visibility ignore the selected timeframes |
| 14 | P2 | Cloud, FlipFlop_IchimokuCloud | "Bars since cross" does not always restart on a new cross |

`FlipFlop_IchimokuCloud.pine` is the best script in the repo and a good template for the rest.

## 2. P1 findings and fixes

### 1. Engulfing ATR filter is overwritten
`CandlestickEngulfing.pine:33-40, 48-55`; `CandlestickPatterns.pine:52-59, 67-74`

The ATR result is stored in `con_dn`, then replaced by the "closes beyond prior bar" result. That second setting is on by default, so "Only display superior engulfing signals" does nothing. Combine the conditions instead:

```pine
bool bodyOk = not filter_by_atr or math.abs(close - open) > atr
con_dn = engulfing_cond_dn and bodyOk and (not setting_engulfing_bar_close_beyond_prev_max or close < low[1])
con_up = engulfing_cond_up and bodyOk and (not setting_engulfing_bar_close_beyond_prev_max or close > high[1])
```

This replaces about 16 lines. Two related points:
- The optional labels test the raw pattern (`engulfing_cond_*`), so they appear on bars where the filtered signal does not.
- Body thresholds use strict `>`. At 0% a doji left bar is still excluded, and at 100% no bar can ever pass. Use `>=` if that is not intended. The Kicker has the same test.

### 2. ATR Warning compares against a fixed number
`CandlestickPatterns.pine:267-273`

The input is labelled "ATR" with default 14, which looks like a length, but the code tests `ta.atr(1) >= 14` in price units. Most forex bars can never trigger it, and most index bars may always trigger it. The README describes a comparison with the ATR.

```pine
int   atrWarnLen = input.int(14, "ATR length", minval=1, group="7. ATR Warning")
float atrWarn    = ta.atr(atrWarnLen)
float barRange   = ta.tr(true)
bool  overAtr    = barRange >= atrWarn
bool  underAtr   = barRange < atrWarn
```

Use `atrWarn` in the dot's transparency calculation too.

### 3. Variant 2: exits point at the wrong entries
`STRG-KijunArrow-variant-2:95, 112, 114`

Entries are named `New Long` and `New Short`, but `strategy.exit` and two `strategy.close` calls still use `L` and `S`. `strategy.exit` creates no order for an unknown entry ID, so neither the R/R exit nor the Kijun-turn stop works. The short R/R exit is also commented out (lines 104-105). Put the IDs in constants so they can't drift:

```pine
LONG_ID  = "New Long"
SHORT_ID = "New Short"
```

### 4. Variant 2: repeated trades and leaking filters
`STRG-KijunArrow-variant-2:66-82, 89-108`

- With default settings `cond_go_long` and `cond_cover_long` are identical. Every bearish bar above the cloud closes the long and orders another, which inflates trade count and costs. Shorts mirror this. If re-entry is not the intent, enter only when `strategy.position_size <= 0`.
- With both filters off, the initial values still require price beyond the cloud, and the start-year limit is skipped.
- With only the Chikou filter on, the cover conditions still use the cloud and also skip the start year.

### 5. Variant 1: predefined R/R is crowded out
`STRG-KijunArrow-variant-1:82-85, 90-93`

`Initial Stop` is placed first with no quantity, so it reserves the whole position. A later `strategy.exit` cannot use quantity that is already reserved, so `Exit L` / `Exit S` should have nothing to act on. (The zero-quantity outcome is inferred from the documented reservation rule.) Choose one:

```pine
if predefinedRR
    strategy.exit("Exit L", "L", stop=close - __stopLossDis, limit=close + __takeProfitDis)
else
    strategy.exit("Exit L", "L", stop=Kijun)
```

### 6. STRG-HOLP: hidden leverage
`STRG-HOLP.pine:2-3, 37-38, 58-59`

- `pyramiding=5` with 100% of equity per entry allows roughly 5x exposure. In v5 the default margin is 0, so the backtest does not limit it. Use `default_qty_value=20`, or `pyramiding=1`, and set `margin_long=100, margin_short=50` (at 100, a full-size short is margin-called as soon as price rises).
- All entries share one ID, and an exit call covers every matching entry already open. Each new signal therefore moves the stop and target of the older entries. Use separate IDs if each trade should keep its own.
- The pivot window is `_intLookback` here but `_p + 1` in the HOLP indicator (`:11`), so the strategy can signal on different bars from the indicator it tests.

### 7. STRG-BBForce: exit sized too early
`STRG-BBForce.pine:46-57`

- `Stop L` and `Stop S` use `strategy.position_size`. On the signal bar the new order has not filled, so this is the old position or zero. The remaining half may lack the intended stop on the entry bar. (Not reproduced in a later PineTS run, which had only two such bars.) Omit `qty`, so the exit covers whatever the partial exit left.
- `PARTIAL%` is used for both long and short exits. Give each side its own ID.
- `margin_long=0, margin_short=0` turns off margin checks. Use 100 for longs and 50 for shorts.
- `close_all` before `strategy.entry` is unnecessary, since `strategy.entry` reverses an opposite position by default.

### 8. Swoosh: Vortex does nothing
`Swoosh Indicator.pine:56-73`

- The up arrow is `(A and vortex) or A`, which is just `A`. The down arrow never checks Vortex.
- `VI_dn` requires `VIM > VIP` and `VIM < 0.95`, so both lines must be weak. The mirror of `VI_up` would be `VIM > vi_band_up`. If the lower band is meant to be used, `VIP < vi_band_dn` is the likely intent. **Please confirm which.**

```pine
bool upOk = not enable_vortex or VI_up
bool dnOk = not enable_vortex or VI_dn
plotshape(sma_stacked_up and macd_up and upOk, "Swoosh Up", shape.arrowup, location.belowbar, color.green)
plotshape(sma_stacked_dn and macd_dn and dnOk, "Swoosh Down", shape.arrowdown, location.abovebar, color.red)
```

`signal_valid` and `signal_valid_1` (lines 75-85) are then unused and can go. The variable and plot named "SMA 20" default to length 10.

### 9. QQC: Quality ignores wicks
`QuantityQualityCommitment.pine:49`

`body / range * 100 * (high - low)` simplifies to `body * 100`. The README says small wicks should score higher. For a true body-to-range score:

```pine
bodyPercentage := nz(rangeCandleBody / rangeCandleWhole * 100)
```

This will change signals. If weighting by body size was deliberate, simplify the formula and correct the comment and README.

### 10. CommitmentGauge: running total used per bar
`CommitmentGauge.pine:27`

`sumBodyPercentage * volume[x] * abs(body)` uses the total so far. The newest bar is therefore counted in every later term, and the result depends on loop order. The variable names suggest `bodyPercentage` was intended. Once fixed, no loop is needed:

```pine
// v6
float body    = close - open
float rng     = high - low
float bodyPct = rng == 0 ? 0.0 : body / rng * 100
float gauge   = math.sum(bodyPct * nz(volume) * math.abs(body), lenLookBack)
```

### 11. MACD-V: different histogram
`MACD-V.pine:19-22`

The published method normalises MACD by ATR first, then takes the 9-period EMA of that result as the signal. The script takes the normal MACD histogram and divides by ATR afterwards. The two differ whenever ATR changes.

```pine
float macdV  = (ta.ema(close, fastLength) - ta.ema(close, slowLength)) / ta.atr(atrLength) * 100
float signal = ta.ema(macdV, signalLength)
float hist   = macdV - signal
```

Check the ±40 levels after this change.

### 12. Flip Flop: ties remove the level
`Flip Flop.pine:71, 98, 111, 129`

The highest *bullish* high is searched for in the array of *all* highs. If an earlier non-bullish bar has the same high, its index is returned and the bullish-lows array holds `na` there. The line then has a gap and signals are missed. Lows have the same problem. The v6 combined script tracks the level directly and avoids this (`FlipFlop_IchimokuCloud.pine:44-50`).

### 13. Cloud: timeframe inputs only partly work
`Cloud.pine:174-204`

Visibility limits (1440/240/60/15) and labels ("K-1D", "K-4h"...) are hard-coded. If Timeframe 1 is changed to 1W, the line changes but its label still says "K-1D". The combined script already solves this with `f_isVisible`, `f_tfName` and `f_kijunLabel`.

## 3. Efficiency

| Script | Issue | Suggestion |
|---|---|---|
| Flip Flop | `array.max`, `array.min` and `array.indexof` run inside the lookback loop, so work grows with the square of the lookback, up to 4999 | Use the single-pass loop from the v6 script |
| Flip Flop `:78` | `log.error` prints a whole array whenever the oldest bars scanned aren't bullish, which is very common | Delete it |
| Cloud `:60-63` | Four `request.security` calls fetch the chart's own symbol and timeframe | Call `getMidPoint` directly |
| Cloud `:209, 211` | Two daily requests | Return both values as one tuple |
| Cloud `:55, 61, 74-75, 90-91` | Kijun and both crosses calculated twice | Reuse the first result |
| FlipFlop_IchimokuCloud `:18` | A 4999-bar loop runs on every bar; Pine stops any loop over 500 ms per bar and also limits total run time | Reduce `maxval` to about 500 |
| FlipFlop_IchimokuCloud `:167-180` | On every tick the future cloud deletes and redraws 52 lines and 26 fills | Acceptable at 26. For larger displacements, reuse lines with `line.set_xy1/2` |
| FlipFlop_IchimokuCloud `:328-330` | Header cells rewritten on every tick | Draw them once under `barstate.isfirst` |
| QQC, Candle Count, CommitmentGauge | Loops recount the full window on every bar | `math.sum(close > open ? 1 : 0, len)` |
| QQC `:72-77` | Six plots for three on/off rows | Three plots with a conditional colour |
| ADX-Hist, QQC | Hand-written ADX, duplicated | `[_, _, adx] = ta.dmi(dilen, adxlen)` |
| CandlestickPatterns `:238-239` | `ta.atr` and `BodyRange()` repeated | Store each in a variable |

## 4. Other findings by script

**FlipFlop_IchimokuCloud**
- P2, `:203`: if Tenkan touches Kijun and moves off on the same side, `ta.crossover` fires again and draws an arrow, but the counter carries on. Flat Ichimoku lines make this plausible. `Cloud.pine:108-113` does the same. Fix: `tkBarCount := tkUp or tkDown ? 0 : tkBarCount + tkDirection`.
- P2: the main FF signals have no alerts; only the confirmation and TK crosses do. Add `alertcondition` for `bullSignal` and `bearSignal`, using "once per bar close" to avoid signals that vanish mid-bar.
- P2: the README says Bollinger Bands are on by default, but the default is now off (`:108`). It also omits the FF confirmation arrows and their alerts.
- P3, `:314`: pip values are rounded to the symbol's tick, giving needless decimals on forex. Round to one decimal for pips.
- P3, `:148`: the white Chikou Span is invisible on a light chart.

**Cloud**
- P3: 135 of 348 lines are comment lines, mostly old code. Git already keeps that history.
- P3: `getCloudDirectionMultiTF` and `bgColorCur` are unused. The Tenkan/Kijun lengths, timeframe and SAR inputs have no group.
- P3: cloud and Chikou offsets use `displacement`. TradingView's built-in Ichimoku uses `displacement - 1`, so the lines sit one bar apart from it. This applies to every Ichimoku script here; keep it if deliberate.

**CandlestickPatterns**
- P2, `:209`: "Enable Body Mass Indicator" is on by default but does nothing, because its code is commented out.
- P2, `:106`: "Minimum Percentage of Close..." is never used. Same in `CandlestickInsideBar.pine:13`.
- P2: the inside bar signal needs only a bar of the right colour after the inside bar. The README describes a breakout, which would need `close > high[1]` or `close < low[1]`.
- P3: "Fractalr", "Pencentage" and `atr_cond_uder` are typos.

**BodyMassIndicator and other label users**
- P2: without `max_labels_count`, only about the last 50 labels stay on the chart. Set `max_labels_count=500` in Body Mass, Engulfing, HOLP-LOHP, CandlestickPatterns, QQC, CommitmentGauge and Candle Count.

**HOLP-LOHP**
- P2: a new low stays "armed" indefinitely. If price drifts beyond the lookback, the signal fires against a different, later pivot. Consider expiring it after `_p` bars.
- P3: `_arrowHOLP` and `_arrowLOHP` are never used.

**STRG-KijunArrow (all three)**
- P2, since fixed: automatic order size used the full starting capital, so with 100% margin no trade could be funded once equity fell below it. It now uses 98% of the smaller of starting capital and equity. The v6 versions set `margin_long=100, margin_short=50`, because the v6 short default of 100 can still margin-call shorts.
- P2: `"#.00)"` puts a stray `)` in alert messages and cuts forex prices to two decimals. Use `str.tostring(close, format.mintick)`.
- P3: the four filter branches reduce to one line per side:
  `longCondition = longConditionK and (not chikou_span_filter or chikou_span_long) and (not kumo_filter or kumo_long)`
- P3: `KijunOffset` and `exitCondition` are unused, and `Kijun` duplicates `baseLine`.
- P3: all three have the same title, so they can't be told apart on a chart.

**STRG One Bar Pursuit**
- P2, `:26-34`: the comments describe limit entries, but the orders are market orders. The stop comes from a theoretical target, not the entry; with defaults it equals the previous close. After a gap it can already be on the wrong side of the market. Base it on the signal close, or on `strategy.position_avg_price` once filled.
- P2: `plot(atr)` on an overlay chart can squash the price scale. Use `display=display.data_window`.
- P3: 2024 and `qty=2` are hard-coded; make them inputs.

**All strategies**
- P2: none sets commission or slippage, so results are optimistic. Add `commission_type`, `commission_value` and `slippage`.

**WickPowerShift**
- P2: both columns start at zero, so the upper-wick column covers the lower one whenever it is taller. Plot one side as negative, or plot the difference.

**MACD-V and Flip Flop**
- P2: the session string uses `2400`, outside the documented 00-23 range. The combined script already uses `0000-0700`. MACD-V also lacks the `timeframe.isintraday` check.

**BBForce and STRG-BBForce**
- P3: change detection works only because comparing an `na` variable returns false. An explicit `not na(conditionFull) and ...` is clearer.

**ADX-Hist and MACD-V**
- P3: lengths have no `minval`, so 0 causes an error. The ADX threshold of 20 should be one input used for both the colour and the line.

**Candle Count with labels**
- P3: `posY*20` has no effect, because the label is placed with `yloc.belowbar`.

## 5. Coding practice

1. **Use one Pine version.** The repo mixes v4 (3 files), v5 (19) and v6 (1). When moving to v6, watch for:
   - Numbers are no longer accepted as booleans: `condition1 ? ...` in both BBForce scripts, `if longCondition and ...` in STRG-HOLP.
   - Booleans can't be `na`.
   - `transp` is removed, which affects CommitmentGauge.
   - `and`/`or` stop early, so calculate `ta.*` values on their own line first.
   - Default margin becomes 100%, which will change STRG-HOLP and STRG-Kijun results.
2. **Remove duplicates.** `CandlestickPatterns` contains copies of five standalone scripts, and they have drifted: Body Mass looks back 26 bars in one and 10 in the other. Every bug has to be fixed twice. Either keep only the combined script or move shared logic into a Pine library.
3. **Retire replaced scripts.** `FlipFlop_IchimokuCloud` covers nearly everything in `Flip Flop` and `Cloud`. The main loss is Cloud's custom panel colours.
4. **Merge the Kijun variants.** Variant 1 differs from the base only by its initial stop, defaults and plot styling, so it can be an input.
5. **Name consistently.** Use camelCase for variables, `UPPER_CASE` for constants and an `f_` prefix for functions, as the v6 script does. Drop the leading underscores, and use `bool` rather than 0/1 flags.
6. **Name files consistently.** Avoid spaces and give the three extensionless scripts a `.pine` extension.
7. **Title every plot**, and don't leave settings that do nothing.
8. **Label repainting.** Signals can change until the bar closes, as can higher-timeframe values. Only the combined script's README section says so.

## 6. Suggested order

1. Fix the strategies (3-7); their backtests can't be trusted yet.
2. Fix the settings that do nothing (1, 2, 8) and the timeframe labels (13).
3. Decide on the formula changes (9, 10, 11), since they alter existing signals.
4. Retire or merge duplicates, then move what remains to v6.
5. Clean up names, dead code and the README.

After each step, compare old and new versions side by side on the same symbol and timeframe.

## 7. Documentation used

- [na values and types](https://www.tradingview.com/pine-script-docs/language/type-system/)
- [Strategies: exits, reservation, reversal](https://www.tradingview.com/pine-script-docs/concepts/strategies/)
- [Migrating to v6](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/)
- [Sessions](https://www.tradingview.com/pine-script-docs/concepts/sessions/)
- [Labels](https://www.tradingview.com/pine-script-docs/visuals/text-and-shapes/)
- [Limits](https://www.tradingview.com/pine-script-docs/writing/limitations/)

The MACD-V definition, the `ta.dmi` equivalence and the built-in Ichimoku offset are from general knowledge, not these pages.
