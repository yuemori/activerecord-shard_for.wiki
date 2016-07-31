If you need to advanced connection routing, implement router class and register this.

## Built-in routers

|name|class|description|
|:---:|:---:|:---|
|:hash_modulo|[HashModuloRouter](https://github.com/yuemori/activerecord-shard_for/blob/master/lib/activerecord/shard_for/hash_modulo_router.rb)|use `hash(key) mod connection_count`|
|:distkey|[DistkeyRouter](https://github.com/yuemori/activerecord-shard_for/blob/master/lib/activerecord/shard_for/distkey_router.rb)|use `distkey` at it is|

Connection Routers specific with cluster in AR model.

```ruby
class User < ActiveRecord::Base
  include ActiveRecord::ShardFor::Model
  use_cluster :user, :hash_modulo # use hash_modulo
  def_distkey :email
end

class Character < ActiveRecord::Base
  include ActiveRecord::ShardFor::Model
  use_cluster :character, :distkey # use distkey at it is
  def_distkey :shard_no
end
```

## Implement Plugin router

Reference a interface to [HashModuloRouter](https://github.com/yuemori/activerecord-shard_for/blob/master/lib/activerecord/shard_for/hash_modulo_router.rb), [DistkeyRouter](https://github.com/yuemori/activerecord-shard_for/blob/master/lib/activerecord/shard_for/distkey_router.rb) and [ConnectionRouter](https://github.com/yuemori/activerecord-shard_for/blob/master/lib/activerecord/shard_for/connection_router.rb).

Example, simple modulo router:

```ruby
class SimpleModuloRouter < ActiveRecord::ShardFor::ConnectionRouter
  def route(key)
    key.to_i % connection_count
  end
end
```

Your initializer for activerecord-shard_for might be like this:

```ruby
ActiveRecord::ShardFor.configure do |config|
  config.register_connection_router(:modulo, SimpleModuloRouter)
end
```

And specify router in your AR model.

```ruby
class User < ActiveRecord::Base
  include ActiveRecord::ShardFor::Model
  use_cluster :user, :modulo
  def_distkey :id

  def self.generate_unique_id
    # Implement to generate unique id
  end

  before_put do |attributes|
    attributes[:id] = generate_unique_id unless attributes[:id]
  end
end
```
