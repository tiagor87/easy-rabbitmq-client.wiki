# EasyRabbitMQ.Client

EasyRabbitMq.Client is an attempt to improve the resilience in the use of RabbitMQ, as well as facilitating its use and making publishing and subscription routines more flexible. The library allows you to add any type of behavior between RabbitMQ and the application. Making it possible to add to the processing pipeline: log, retry logic, buffering logic, persistence in the database or anything you deem necessary.

## What the library covers?

The library has only two implementations by now. They are:

* **[Publisher](Publisher.md):** you'll be able to send messages to RabbitMQ.
* **[Subscriber](Subscriber.md):** you'll be able to listening to some Queue on RabbitMQ.

