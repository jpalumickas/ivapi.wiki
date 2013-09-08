# Connecting to the iv.lt API

Now iv.lt have beta version api, so this gem must be on iv.lt server. You cannot connect to their api from other network.

```ruby
require 'ivapi'

client = Ivapi::Client.new(username: 'foo', password: 'bar')
```