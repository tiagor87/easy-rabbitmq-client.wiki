# About

EasyRabbitMq.Client is an attempt to improve the resilience in the use of RabbitMQ, as well as facilitating its use and making publishing and subscription routines more flexible. The library allows you to add any type of behavior between RabbitMQ and the application. Making it possible to add to the processing pipeline: log, retry logic, buffering logic, persistence in the database or anything you deem necessary.

# What the library covers?

The library has only two implementations by now. They are:

* **[Publisher](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Publisher):** you'll be able to send messages to RabbitMQ;
* **[Subscriber](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Subscriber):** you'll be able to listening to some Queue on RabbitMQ.

# Features

* **[Connection resilience](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Resilience):** RabbitMQ connection is resilient, as is the channel;
* **[Observable](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Observable):** you'll be able to observe any change in the processing;
* **[Retry](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Retry):** you'll be able to synchronous retry any failure;
* **[Behavior](https://github.com/tiagor87/easy-rabbitmq-client/wiki/Behavior):** you'll be able to customize the processing pipeline.




