Mynt has support for multiple exchanges. All functionality that Mynt offers is available for them. However there are some caveats when it comes to using some of these. These are described in this wiki page.

Currently the support exchanges are:

* [Binance](https://www.binance.com/?ref=10838676)
* [Bitfinex](https://www.bitfinex.com)
* [Bittrex](https://www.bittrex.com)
* [Cryptopia](https://www.cryptopia.co.nz/)
* [Gdax](https://www.gdax.com)
* [HitBTC](https://www.hitbtc.com)
* [Huobi](https://www.huobi.pro)
* [Kucoin](https://www.kucoin.com)
* [OKEx](https://www.okex.com)
* [Poloniex](https://www.poloniex.com)

## Caveats
When using either **Huobi** or **OKEx** it will take a long time to gather the necessary market information. These exchanges do not have an API endpoint to receive all tickers simultaneously so each ticker will need to be queried separately. This means that retrieving all the market information will degrade performance. Sadly at this point there is no way around this.