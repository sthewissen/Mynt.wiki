You can send/receive notifications using an implementation of the `INotificationManager` interface. To implement your own custom notifications such as e.g. receiving an e-mail you can implement the `INotificationManager` interface and pass it into the `GenericTradeManager` instance within the `BuyTimer` and `SellTimer` Azure Function.

## Notification support

Supported notification managers are:

- Discord channel using WebHooks
- Slack channel using WebHooks
- Telegram chat using WebHooks

Each of these notification managers requires you to set additional parameters for them to work, such as a WebHook Token. Please refer to the appropriate documentation of the different platforms to see how to setup a WebHook.