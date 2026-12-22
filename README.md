# Butterworth TRIX (TradingView, Pine Script v6)

TRIX with a 3-pole Butterworth filter instead of three EMAs. It turns about as often as the classic version, reacts a few
bars sooner, and takes back far fewer of its turns.

![Butterworth TRIX under a BTCUSDT 4h chart, classic TRIX in gray](screenshot.png)

## Measured against classic TRIX(15)
Closed candles from Binance: BTC, ETH, SOL and BNB against USDT, on 1h, 4h and 1D, 31,823 bars in 7 series.

| | Classic TRIX(15) | Butterworth(34) | Butterworth(40) |
|---|---|---|---|
| Turns | 2,106 | 2,173 | 1,895 |
| Turns reversed within 3 bars | 378 | 144 | 119 |
| Delay, bars | 15 to 18 | 12 to 13 | 14 to 15 |

Delay is the shift that fits the line best to a centered average of the price, which knows the future and so has no delay.
The range covers three widths of that average. For very long waves classic TRIX(15) follows the shape better than
Butterworth(34). These numbers describe the line. They say nothing about profit.

## What it does
- One line, green when it rises and red when it falls
- Marks for turns and zero-line crosses, four alerts
- Optional filter: only turns in the direction of a higher timeframe
- Optional classic TRIX for comparison

**No repainting.** Every value uses past bars only. Marks and alerts appear after the bar has closed. The higher timeframe
uses its last closed bar. The line of the open bar moves with the price until the bar closes, like any indicator.

## Add it to your chart
1. Open a chart on [TradingView](https://www.tradingview.com/) and open **Pine Editor**.
2. Paste the contents of [`butterworth_trix.pine`](butterworth_trix.pine) and click **Add to chart**.
3. For alerts: **Alert** → Condition: **BW TRIX** → pick one of the four.

The filter formulas are by John F. Ehlers.

## More indicators
Free: [pine-ema-ribbon](https://github.com/chaboss-work/pine-ema-ribbon).
Paid: [Pine Script Indicator Pack](https://3d-room.exz.info/p/pine-indicator-pack), six other indicators with alerts and
full source.

## Disclaimer
An analysis tool, not financial advice. It does not guarantee any result.

## License
MIT
