Another to way, `ActiveRecord::ShardFor` supported to [octopus](https://github.com/thiagopradi/octopus) like shard accessor.

```ruby
# `using(shard_key)` be access to specific shard model.
User.using(0).create!(user_attributes)

UserReadonly.using(0) do |model|
  user_ids = model.find_by(name: 'alice').pluck(:id)
  model.switch(:master).where(id: user_ids).delete_all
end
```

More example. Symbol access by `using`:

```ruby
ActiveRecord::ShardFor.configure do |config|
  config.define_cluster(:user) do |cluster|
    cluster.register(:user1, :production_user_001)
    cluster.register(:user2, :production_user_002)
    cluster.register(:user3, :production_user_003)
  end

  config.define_cluster(:user_readonly) do |cluster|
    cluster.register(:user1, :development_user_readonly_001)
    cluster.register(:user2, :development_user_readonly_002)
    cluster.register(:user3, :development_user_readonly_003)
  end
end

User.using(:user1).create(name: 'alice')

# trancation
shard = User.using(:user1)
shard.transaction do
  shard.create(name: 'alice')
  shard.create(name: 'bob')
  shard.create(name: 'charlie')
end

# with relication
UserReadonly.using(:user1) do |readonly|
  user_ids = readonly.where(name: 'alice').pluck(:id)
  readonly.switch(:master).where(id: user_ids).delete_all
end
```