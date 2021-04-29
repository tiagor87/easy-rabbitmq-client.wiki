# About

The library implements resilience in connection and channel.

The connection uses AutoRecoveryConnection implemented by RabbitMq.Client.

But when we talk about channel, we have a self implementing resilience, where client
subscribe to shutdown event from channel, and when it's an unexpected shutdown, we start
a trying to reconnect channel. The resilience is not not implemented for publishing, because
a brand new channel is created every publish, so it's not worthy to attempt to reconnect.
For subscribers, the library will attempt to reconnect until application shutdown.

# Flow

[[images/channel-resilience.svg|Channel resilience]]