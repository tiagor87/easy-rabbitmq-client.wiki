# EasyRabbitMQ.Client

EasyRabbitMq.Client is an attempt to improve the resilience in the use of RabbitMQ, as well as facilitating its use and making publishing and subscription routines more flexible. The library allows you to add any type of behavior between RabbitMQ and the application. Making it possible to add to the processing pipeline: log, retry logic, buffering logic, persistence in the database or anything you deem necessary.

## How does it work?

### Publisher

[[images/publisher-flow.svg|Publishing flow]]
