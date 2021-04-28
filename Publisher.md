# Publisher

The publisher it's quite simple, you create a PublisherMessage instance, where you'll be able
to configure some fields, they are:
* **Message:** The object that you want to send via message bus;
* **CorrelationId:** A correlation identification of the message;
* **CancellationToken:** Allows to cancel the publishing of a message;
* **Serializer:** A object responsable to serialize **message** to bytes;
* **Routing:** The route where the **message** should be published;

*Besides these properties, you will be able to add custom data via headers;

Every **message** created, automatically has some headers, they are:
* **ExchangeName:** Exchange used on publishing;
* **RoutingKey:** Routing key used on publishing;
* **SerializerType:** Full name of serializer used by message;
* **CreatedAt:** Date and time when message was created;
* **PublishedAt:** Date and time when message was published;

## Flow

[[images/publisher-flow.svg|Publishing flow]]

