# TradingView Pine Script Indicators

A collection of technical analysis indicators for [TradingView](https://www.tradingview.com/), written in **Pine Script v6**. The focus is on price-action chart types (Heikin Ashi, Kagi, Renko, Line Break), box/range structures and classic pivot and Fibonacci tools.

## Indicators

| Indicator | What it shows |
|---|---|
| [Candle Anatomy Box](indicators/candle-anatomy-box.pine) | Body and wick structure of a reference candle drawn as a box on the chart |
| [Candle Body Power](indicators/candle-body-power.pine) | Strength of candle bodies relative to their range (separate pane) |
| [Daily Fibonacci Box](indicators/daily-fibonacci-box.pine) | Fibonacci levels of the previous day's range, direction-aware |
| [Darvas Box](indicators/darvas-box.pine) | Classic Darvas boxes from confirmed tops and bottoms |
| [Fibonacci Extension Breakout](indicators/fibonacci-extension-breakout.pine) | Extension targets projected after a range breakout |
| [Fibonacci Extension Breakout Pro](indicators/fibonacci-extension-breakout-pro.pine) | Extended version with more levels and options |
| [Gann Solar Noon Candles](indicators/gann-solar-noon-candles.pine) | Highlights time-of-day candles, converted across market time zones |
| [Gann Square of 9 Box](indicators/gann-square-of-9-box.pine) | Square of 9 support and resistance zones around an anchor price |
| [HA Kagi Signal](indicators/ha-kagi-signal.pine) | Signals when Heikin Ashi and Kagi direction agree |
| [HA TrendFollow ADX](indicators/ha-trendfollow-adx.pine) | Heikin Ashi trend follower with an ADX-adjusted ATR multiplier |
| [Heikin Ashi SuperTrend](indicators/heikin-ashi-supertrend.pine) | SuperTrend calculated on Heikin Ashi data |
| [Kagi Shoulder and Waist Levels](indicators/kagi-shoulder-waist-levels.pine) | Kagi shoulders (local highs) and waists (local lows) as levels |
| [Line Break Signal](indicators/line-break-signal.pine) | Three Line Break reversals marked on a regular chart |
| [Mariashi System R](indicators/mariashi-system-r.pine) | ATR-based Renko brick logic with trend and trailing-stop display |
| [Renko Mariashi System](indicators/renko-mariashi-system.pine) | Adaptive Renko zones with a dynamic trailing stop and info panel |
| [Peak and Valley Detection](indicators/peak-valley-detection.pine) | Swing highs and lows, optionally from a higher timeframe |
| [Pivot Box](indicators/pivot-box.pine) | Pivot levels drawn as zones instead of single lines |
| [Trend Line: Lower Highs and Higher Lows](indicators/trendline-lower-highs-higher-lows.pine) | Automatic trend lines through lower highs and higher lows |
| [Woodie Pivot Points](indicators/woodie-pivot-points.pine) | Woodie pivot point levels |

## Usage

1. Open TradingView and go to **Pine Editor**.
2. Paste the contents of a `.pine` file.
3. Click **Add to chart**.

Some indicators contain Turkish labels or comments.

## Related

The [mql5-expert-advisors](https://github.com/oguz-ozturk9241/mql5-expert-advisors) repository contains MetaTrader 5 versions of some of these ideas, including a port of the Mariashi system.

## Disclaimer

These indicators are for education and research. They are not financial advice. Test any idea thoroughly before trading real money.

## License

[Mozilla Public License 2.0](LICENSE)
