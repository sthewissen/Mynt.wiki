You can send/receive notifications using an implementation of the `INotificationManager` interface. Currently the default implementation uses Azure Notification Hubs to send these notifications to all devices registered within the configured Notification Hub. To implement your own custom notifications such as e.g. receiving an e-mail you can implement the `INotificationManager` interface and pass it into the `TradeManager` instance within the `TradeTimer` Azure Function.

Supported notification managers are:

- Push notification in the accompanying mobile app
- Slack channel using WebHooks
- Telegram chat using WebHooks