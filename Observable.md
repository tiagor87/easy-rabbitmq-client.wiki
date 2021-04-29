# About

The library will notify you of everthing that happens inside of it. For this, it requires
[Observer](https://docs.microsoft.com/pt-br/dotnet/api/system.iobserver-1?view=net-5.0) implementation.

# Publisher

The publisher asks for an **IObserver\<IPublisherMessageBatching>** object. And will notifies 3 events, they are:
* **Next:** Called for success messages sent;
* **Error:** Called for failure messages. It will send **PublishingException** or **PublishingNotConfirmedException**;
* **Complete:** Called when publisher is disposed.

> **PublishingException** and **PublishingNotConfirmedException** has **"Batching"** property, that contains failed messages.

## How to subscribe

```c#
var publisher = _services.GetRequiredService<IPublisher>();
var observer = new Observer();
publisher.Subscribe(observer);
```

## How to unsubscribe

Just need to dispose **subscription object**, returned on subscribe.

```c#
var subscription = publisher.Subscribe(observer);

subscription.Dispose();
```