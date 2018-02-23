The project also contains a console application that can be used to backtest your strategies. It uses the 5 minute candle data for a few popular crypto currencies. The data is distributed over a 20 day period and was gathered using the public Bittrex API. If you want more data or want to backtest using additional currencies you can use the backtester to retrieve the data.

The console application contains a few of the same variables (such as stoploss percentage) as the Azure Function that handles trading so you can also tweak these to change the results of your backtest.

![](https://github.com/sthewissen/Mynt/blob/master/img/backtester.png?raw=true)