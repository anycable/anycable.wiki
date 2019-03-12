**NOTE:** this Wiki is for versions >= 0.5.0, < 0.6.0; for versions 0.6.0+ see the [official docs](https://docs.anycable.io/).

## Logging

By default, the AnyCable logger logs to STDOUT with `INFO` severity but can be easily configured: use `log_file` and `log_level` configuration parameters to customize logging behaviour, for example:

```sh
ANYCABLE_LOG_FILE=logs/anycable.log ANYCABLE_LOG_LEVEL=debug ruby my_anycable_server.rb
```

You can also specify your own logger instance for full control:

```ruby
Anycable.logger = MyLogger.new
```

### GRPC Logging

AnyCable does not log any GRPC internal events by default. You can turn GRPC logger on by setting `log_grpc` parameter to true:

```sh
ANYCABLE_LOG_GRPC=t ruby my_anycable_server.rb
```

### Debug Mode

You can also use a shortcut parameter `debug` to turn on GRPC logging and set log level to "debug" (i.e. log as much information as possible):

```sh
ANYCABLE_DEBUG=1 ruby my_anycable_server.rb
```

## Handling Exceptions

AnyCable captures all errors happening in your application code (i.e. your channels).

You can attach your own error handler, for example, to send notifications somewhere (Honeybadger, Sentry, etc):

```ruby
Anycable.error_handlers << Proc.new { |ex| Honeybadger.notify(ex) }
```