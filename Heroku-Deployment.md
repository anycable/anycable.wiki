**NOTE:** this Wiki is for versions < 0.6.0; for versions 0.6.0+ see the [official docs](https://docs.anycable.io/#/heroku).

# The Problems

Deploying applications using AnyCable on Heroku is a little bit tricky due to the following limitations.

## Missing HTTP/2 support

AnyCable relies on HTTP/2 ('cause it uses [gRPC](https://grpc.io)).

## The only `web` service

It is not possible to have two HTTP services within one application (only `web` service is open the world).

# The Workaround

The only way (for now) to run AnyCable applications on Heroku is to have two separate applications sharing some resources: the fist one is a typical web application responsible for general HTTP and the second is a websocket server plus AnyCable RPC server.

We have to use the same `Procfile` for both applications ('cause we're using the same repo) but run different commands for the `web` service. That can be achieved through a custom script (from [this post](http://techtime.getharvest.com/blog/deploying-multiple-heroku-apps-from-a-single-repo)):

```sh
#!/bin/bash

if [ "$ANYCABLE_DEPLOYMENT" == "true" ]; then
  bundle exec ./bin/anycable
else
  bundle exec rails server -p $PORT -b 0.0.0.0  
fi
```

Put this script, for example, into `bin/heroku-web` (and don't forget to `chmod +x`). Then in your `Procfile`:

```yml
web: ANYCABLE_REDIS_URL=$REDIS_URL REDIS=$REDIS_URL ADDR="0.0.0.0:$PORT" CABLE_URL='wss://anycable-demo-rpc.herokuapp.com/cable' bin/heroku-web
```

We need all this env vars manipulation to correctly configure AnyCable and Rails (i.e. `config.action_cable.url = ENV['CABLE_URL']`).

Steps to setup both applications (using [anycable_demo](https://github.com/anycable/anycable_demo) as an example):

```sh
# Create new heroku application
heroku create anycable-demo

# Add necessary addons
# NOTE: we need at least Redis
heroku addons:create heroku-postgresql 
heroku addons:create heroku-redis

# Deploy application
git push heroku master

# Run migrations or other postdeployment scripts
heroku run "rake db:migrate"

# Create WS+RPC application
heroku create anycable-demo-rpc --remote rpc

# Get list of the first app addons
heroku addons -a anycable-demo

# Attach addons to the second app
heroku addons:attach postgresql-closed-12345 -a anycable-demo-rpc
heroku addons:attach redis-regular-12345 -a anycable-demo-rpc

# Add anycable-go buildpack
heroku buildpacks:add https://github.com/anycable/heroku-anycable-go -a anycable-demo-rpc

# Add ruby buildpack
heroku buildpacks:add heroku/ruby -a anycable-demo-rpc

# Set config var
heroku config:set ANYCABLE_DEPLOYMENT=true -a anycable-demo-rpc
# Don't forget to add RAILS_ENV if using Rails
heroku config:set RAILS_ENV=production -a anycable-demo-rpc 

# And don't forget to push code to the RPC app
git push rpc master

# NOTE: you should update both applications every time,
# i.e. run `git push heroku master && git push rpc master`
```

Then, we have to tweak our `anycable` script to automatically launch `anycable-go`:

```ruby
# bin/anycable

...
# Before starting Anycable server
if ENV['ANYCABLE_DEPLOYMENT']
  # A very naive way to run external process (but that should be enough for Heroku)
  go_thread = Thread.new do
    Process.wait Process.spawn('anycable-go')
    raise "Anycable-Go failed!"
  end

  go_thread.abort_on_exception = true
end

Anycable::Server.start
```

See complete example: [code](https://github.com/anycable/anycable_demo) and [deployed application](http://heroku-demo.anycable.io/).


# Troubleshooting

### My WebSocket connection fails with "Auth failed" error

It's likely that you're using cookie-based authentication. Make sure that your cookies are accessible from both domain (HTTP server and WebSocket server). For example:

```ruby
# session_store.rb
Rails.application.config.session_store :cookie_store,
    key: '_any_cable_session',
    domain: :all # or domain: '.example.com'

# anywhere setting cookie
cookies[:val] = { value: '1', domain: :all }
```

**NOTE**: It's impossible to set cookies for `.herokuapp.com`. [Read more](https://devcenter.heroku.com/articles/cookies-and-herokuapp-com).

### I see a lot of `too many open files` errors in the log

Congratulations! You have a lot (thousands) of simultaneous connections (and you hit the max open files limit).

Heroku _standard_ dynes have limit (both soft and hard) of 10000 open files and _performance_ dynes have limit of 1048576.

Does this mean that the theoretical limit of connections is 10k for standard dynos? Yes, but only theoretical.
But in practice, the process doesn't free open files (sockets in our case) immediately after disconnection, it waits for TCP close handshake to finish (and you can find such sockets in `CLOSE_WAIT` state).

So, if a lot of clients dropping connections, the actual limit on the number of active connections could be much less at the specific moment.

## More questions/problems?

Feel free to [open an issue](https://github.com/anycable/anycable/issues).