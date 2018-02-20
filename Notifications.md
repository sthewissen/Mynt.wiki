You can send/receive notifications using an implementation of the `INotificationManager` interface. To implement your own custom notifications such as e.g. receiving an e-mail you can implement the `INotificationManager` interface and pass it into the `TradeManager` instance within the `BuyTimer` and `SellTimer` Azure Function.

Supported notification managers are:

- Discord channel using WebHooks
- Slack channel using WebHooks
- Telegram chat using WebHooks