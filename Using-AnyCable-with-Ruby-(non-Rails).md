AnyCable can be used without Rails, thus allowing you to use ActionCable-like functionality in your app.

## Lite Cable

There is a ready-to-go framework – [Lite Cable](https://github.com/palkan/litecable) – which can be used for application logic. It also supports AnyCable out-of-the-box.

See [Lite Cable Sinatra example](https://github.com/palkan/litecable/tree/master/examples/sinatra).

## Custom Backend Framework

You can build your own framework to use as _logic-handler_ for AnyCable.

AnyCable initiates a _connection_ object for every request using user-provided factory:

```ruby
# Specify factory
AnyCable.config.connection_factory = MyConnectionFactory

# And then AnyCable calls .create method on your factory
connection = factory.create(socket, options)
```

Where:

- `socket` – is an object, representing client's socket (say, _socket stub_) (see [socket.rb](https://github.com/anycable/anycable/blob/master/lib/anycable/socket.rb))

- `options` may contain:
  - `identifiers` – a JSON string returned by `connection.identifiers_json` on connection (see below)
  - `subscriptions` – a list of channels identifiers for the connection.

Connection interface:

```ruby
class Connection
  # Called on connection
  def handle_open
  end
  
  # Called on disconnection
  def handle_close
  end
  
  # Called on incoming message.
  # Client send a JSON-encoded message of the form { "identifier": ..., "command": ..., "data" ... }.
  # - identifier – channel identifier (e.g. `{"channel":"chat","id":1}`)
  # - command – e.g. "subscribe", "unsubscribe", "message"
  # - any additional data
  def handle_channel_command(identifier, command, data)
    ...
  end
end
```

See [test factory](https://github.com/anycable/anycable/blob/master/spec/support/test_factory.rb) for example.
