At the heart of this bot sit the strategies. These are all implementations of the `ITradingStrategy` interface and contain a `Prepare()` method that expects a `List<Candle>` objects. This method returns a list of integer values containing any of these three values:

- `-1` - This is a sell signal.
- `1` - This is a buy signal
- `0` - This is the signal to do absolutely nothing.

Within this preparation method you are free to use any type of indicator you want to determine what action to take at a specific moment in time. A sample strategy that uses a Simple Moving Average crossover looks like this:

    public class SmaCross : ITradingStrategy
    {
        public string Name => "SMA Cross";
        public List<Candle> Candles { get; set; }

        public SmaCross()
        {
            this.Candles = new List<Candle>();
        }

        public List<int> Prepare()
        {
            var result = new List<int>();

            var sma12 = Candles.Sma(12);
            var sma26 = Candles.Sma(26);

            for (int i = 0; i < Candles.Count; i++)
            {
                // Since we look back 1 candle, the first candle can never be a signal.
                if (i == 0)
                    result.Add(0);
                // When the fast SMA moves above the slow SMA, we have a positive cross-over
                else if (sma12[i] < sma26[i] && sma12[i - 1] > sma26[i])
                    result.Add(1);
                // When the slow SMA moves above the fast SMA, we have a negative cross-over
                else if (sma12[i] > sma26[i] && sma12[i - 1] < sma26[i])
                    result.Add(-1);
                else
                    result.Add(0);
            }

            return result;
        }
    }