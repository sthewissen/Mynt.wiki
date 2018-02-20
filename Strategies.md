At the heart of this bot sit the strategies. These are all implementations of the `BaseStrategy` class and contain a `Prepare()` method that expects a `List<Candle>` object. This method returns a list of `ITradeAdvice` values containing any of these three values:

- `TradeAdvice.Sell` - This is a sell signal.
- `TradeAdvice.Buy` - This is a buy signal
- `TradeAdvice.Hold` - This is the signal to do absolutely nothing.

Within this preparation method you are free to use any type of indicator you want to determine what action to take at a specific moment in time. A sample strategy that uses a Simple Moving Average crossover looks like this:

    public class SmaCrossover : BaseStrategy
    {
        public override string Name => "SMA Crossover";
        public override int MinimumAmountOfCandles => 26;
        public override Period IdealPeriod => Period.Hour;

        public override List<ITradeAdvice> Prepare(List<Candle> candles)
        {
            {
                var result = new List<ITradeAdvice>();

                var sma12 = candles.Sma(12);
                var sma26 = candles.Sma(26);

                for (int i = 0; i < candles.Count; i++)
                {
                    // Since we look back 1 candle, the first candle can never be a signal.
                    if (i == 0)
                        result.Add(new SimpleTradeAdvice(TradeAdvice.Hold));
                    // When the fast SMA moves above the slow SMA, we have a positive cross-over
                    else if (sma12[i] < sma26[i] && sma12[i - 1] > sma26[i])
                        result.Add(new SimpleTradeAdvice(TradeAdvice.Buy));
                    // When the slow SMA moves above the fast SMA, we have a negative cross-over
                    else if (sma12[i] > sma26[i] && sma12[i - 1] < sma26[i])
                        result.Add(new SimpleTradeAdvice(TradeAdvice.Sell));
                    else
                        result.Add(new SimpleTradeAdvice(TradeAdvice.Hold));
                }

                return result;
            }
        }

        public override ITradeAdvice Forecast(List<Candle> candles)
        {
            return Prepare(candles).LastOrDefault();
        }
    }