# Wickless Candles Indicator

A TradingView Pine Script indicator for detecting and tracking wickless candles (price imbalances) and their subsequent fills.

## What Are Wickless Candles?

Wickless candles represent market imbalances:
- **Bullish wickless**: Price never retraced below the open (no lower wick) - `open == low`
- **Bearish wickless**: Price never retraced above the open (no upper wick) - `open == high`

These candles show strong directional momentum with zero rejection, creating an imbalance that price often returns to "fix."

## Features

- **Real-time Detection**: Automatically identifies wickless candles on any timeframe
- **Fix Tracking**: Monitors when price returns to fill the imbalance
- **Visual Connections**: Draws lines/boxes connecting wickless candles to their fixes
- **Time Analytics**: Shows how long each imbalance took to fill (bars + real time)
- **Statistics Dashboard**: Displays counts, percentages, and average fix times
- **Outlier Filtering**: Removes extreme cases for realistic average calculations

## Settings

### Detection
- **Wickless Threshold**: Tolerance for "nearly wickless" candles (default: 0.01%)

### Display
- **Show Wickless Labels**: Toggle up/down arrows on wickless candles
- **Show Fix Candles**: Highlight candles that fill imbalances
- **Connection Type**: Choose between Lines, Boxes, IDs, or Lines + IDs
- **Show Fix Time on Lines**: Display time-to-fix labels on connection lines
- **Fix Time Label Format**: Show as Bars, Time (h/m), or Both

### Statistics
- **Filter Outliers**: Exclude extreme outliers from average calculations
- **Max Bars for Average**: Set threshold for outlier filtering (default: 100)

## Usage

1. Add indicator to TradingView chart
2. Wickless candles are marked with ↑ (bullish) or ↓ (bearish)
3. When filled, a line connects the wickless candle to the fix candle
4. View statistics in the table (top-right by default)

## Example Output
```
Wickless Candles
Bullish:         273
Bearish:         273
Fixed:           534
Unfixed:         10
Percentage:      4.6%
Avg Fix (Bars)*: 6
Avg Fix (Time):  3h
Excluded:        50 (>50)
```

## License

MIT
