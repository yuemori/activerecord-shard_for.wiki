If you need to advanced connection routing, implement router class and register this.

## Embeded routers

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