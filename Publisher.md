# About

The publisher it's quite simple, you create a PublisherMessage instance and then you call **PublishAsync**.

When create a message, you'll be able to configure some fields, they are:
* **Message:** The object that you want to send via message bus;
* **CorrelationId:** A correlation identification of the message;
* **CancellationToken:** Allows to cancel the publishing of a message;
* **Serializer:** A object responsable to serialize **message** to bytes;
* **Routing:** The route where the **message** should be published;

>Besides these properties, you will be able to add custom data via headers;

Every **message** created, automatically has some headers, they are:
* **ExchangeName:** Exchange used on publishing;
* **RoutingKey:** Routing key used on publishing;
* **SerializerType:** Full name of serializer used by message;
* **CreatedAt:** Date and time when message was created;
* **PublishedAt:** Date and time when message was published;

# Flow

[[images/publisher-flow.svg|Publishing flow]]

# How to use

You'll be able to publish a single message or multiple messages at once.

## Single message

There are two ways to publish a message.

### First way

```c#
IPublisher publisher = services.GetService<IPublisher>();

var message = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();

await message.PublishAsync(cancellationToken);
```

### Second way

```c#
IPublisher publisher = services.GetService<IPublisher>();

var message = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();

await publisher.PublishAsync(message, cancellationToken);
```

## Multiple messages at once

### First way

```c#
IPublisher publisher = services.GetService<IPublisher>();

var message1 = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();
    
 var message2 = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();

var batch = publisher.NewBatching(message1, message2);
await batch.PublishAsync(cancellationToken);
```

### Second way

```c#
IPublisher publisher = services.GetService<IPublisher>();

var message1 = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();
    
 var message2 = publisher
    .NewMessage()
    .WithSerializer(serializer)
    .WithCorrelationId(correlationId)
    .WithRouting("exchangeName", "routingKey")
    .Build();

var batch = publisher.NewBatching(message1, message2);
await publisher.PublishAsync(batch, cancellationToken);
```