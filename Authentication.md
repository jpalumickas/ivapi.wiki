# Authenticating to the iv.lt API

> Now iv.lt have beta version api, so this gem must be on iv.lt server. You cannot connect to their api from other network.

Basic connection

```ruby
Ivapi::Client.new(username: 'foo', password: 'bar')
```

Or create file under `config/initializers/ivapi.rb`

```ruby
Ivapi.configure do |config|
  config.username = 'foo'
  config.password = 'bar'
  # config.server_id = 1 (Optional, for global server id setting)
end
```