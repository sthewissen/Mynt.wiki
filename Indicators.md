### Indicators

All indicators use a .NET wrapper of the TA-Lib library. They are implemented as extension methods on `List<Candle>`. These candles can be used for every type of technical analysis because they also contain high, low, close, open and volume indicators for that moment in time. Not all indicators that are present in TA-Lib are implemented however. You can always submit a PR for a new indicator if you need it.

| Indicator | Default values | Extension method |
| ------ | ------ | ------ |
| Average Directional Movement Index | Period: 14 | Adx()
| Awesome Oscillator | Return RAW data: false | AwesomeOscillator()
| Bollinger Bands | Period: 5, Deviation up: 2, Deviation down: 2 | Bbands()
| Bear/Bull | N/A | BearBull()
| Commodity Channel Index | Period: 14 | Cci()
| Chande Momentum Oscillator | Period: 14 | Cmo()
| Derivative Oscillator | | DerivativeOscillator()
| Exponential Moving Average | Period: 30, Candle variable: Close | Ema()
| Fisher Ehlers | Period: 10 | Fisher()
| Moving Average Convergence/Divergence | Fast period: 12, Slow period: 26, Signal period: 9 | Macd()
| MESA Adaptive Moving Average | Fast period: 12, Slow period: 26, Signal period: 9 | Mama()
| Momentum Flow Index | Period: 14 | Mfi()
| Minus Directional Indicator | Period: 14 | MinusDI()
| Momentum | Period: 10 | Mom()
| Plus Directional Indicator | Period: 14 | PlusDI()
| Relative Strength Index | Period: 14 | Rsi()
| SAR | Acceleration factor: 0.02, Max. acceleration factor: 0.2 | Sar()
| Simple Moving Average | Period: 30, Candle variable: Close | Sma()
| Stochastics | Fast K period: 5, Slow K period: 3, Slow MA type: SMA, Slow D period: 3, Slow D MA type: SMA | Stoch()
| Stochastics Fast | Fast K period: 5, Fast D period: 3, Fast D MA type: SMA | StochFast()
| Stochastic RSI | Period: 14, Candle variable: Close, Fast K period: 3, Fast D period: 3, Fast D MA type: SMA | StochRsi()
| Triple Exponential Moving Average | Period: 20, Candle variable: Close | Tema()
| Weighted Moving Average | Period: 30, Candle variable: Close | Wma()
