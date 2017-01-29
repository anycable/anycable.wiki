## What is AnyCable?

AnyCable is a _protocol_ for communication between your WebSocket server and your application.
The main idea of the protocol is to separate the low-level functionality (working with sockets) and the application-level business logic.

Thus we have logic-less WebSocket server. That allows us to use any technology we want to develop it (see, for example, [anycable-go](https://github.com/anycable/anycable-go) or [erlycable](https://github.com/anycable/erlycable)).

For client-server communication logic AnyCable assumes the usage of [Action Cable](http://guides.rubyonrails.org/action_cable_overview.html) protocol.
You can even use Action Cable [JS client](https://www.npmjs.com/package/actioncable) as is.

For backend logic you can:
- continue to use Action Cable channels if you're using Rails (see [anycable-rails](https://github.com/anycable/anycable-rails))
- use [Lite Cable](https://github.com/palkan/litecable) framework for _plain_ Ruby projects
- build you own AnyCable-complient framework.

## How does AnyCable work?

![](https://cdn.evilmartians.com/front/posts/anycable-actioncable-on-steroids/Scheme2-f432434.png)

AnyCable WebSocket server is responsible for handling clients, or sockets. That includes:

- low-level connections (sockets) management;
- subscriptions management;
- broadcasting messages to clients.

WebSocket server should include [gRPC](https://grpc.io) client built from AnyCable `rpc.proto`.

RPC server is a connector between Ruby application (e.g. Rails) and WebSocket server. It’s an instance of your application with a gRPC endpoint which implements `rpc.proto`.

This server is a part of the [`anycable`](https://github.com/anycable/anycable) gem.

We use Redis pub/sub to send messages from the application to the WS server, which then broadcasts the messages to clients.

We’re [discussing other options](https://github.com/anycable/anycable/issues/2) for such communication, ‘cause we don’t want to require any specific dependencies (even such popular technology as Redis).

## Why not just use Ruby?

Ruby, in my opinion, is not meant for writing scalable concurrent applications. Not yet, at least.
For more information see [these slides](https://speakerdeck.com/palkan/railsclub-moscow-2016-anycable) or the [blog post](https://evilmartians.com/chronicles/anycable-actioncable-on-steroids).

**NOTE**: Actually, you can write AnyCable server in Ruby too. If you want.

## Where to go from here?

- [Using AnyCable with Rails](Using-AnyCable-with-Rails)

- [Using AnyCable with other Ruby frameworks](Using-AnyCable-with-Ruby-(non-Rails))

- [How to write your own AnyCable WebSocket server](Writing-Custom-AnyCable-Server)

- [How to write my own AnyCable-compatible application framework](Using-AnyCable-with-Ruby-(non-Rails)#custom-backend-framework)