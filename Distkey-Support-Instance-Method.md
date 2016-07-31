Distkey support to instance method.

## Example

database.yml:

```yaml
production_user_001:
  <<: *default
  database: db/user001.sqlite3

production_user_002:
  <<: *default
  database: db/user002.sqlite3

production_user_003:
  <<: *default
  database: db/user003.sqlite3

production_character_001:
  <<: *default
  database: db/character001.sqlite3

production_character_002:
  <<: *default
  database: db/character002.sqlite3

production_character_003:
  <<: *default
  database: db/character003.sqlite3
```

initializer:

```ruby
ActiveRecord::ShardFor.configure do |config|
  config.define_cluster(:user) do |cluster|
    cluster.register(0, :production_user_001)
    cluster.register(1, :production_user_002)
    cluster.register(2, :production_user_003)
  end

  config.define_cluster(:character) do |cluster|
    cluster.register(0, :production_character_001)
    cluster.register(1, :production_character_002)
    cluster.register(2, :production_character_003)
  end
end
```

schema:

```ruby
create_table "characters", force: :cascade do |t|
  t.integer  "user_id"
  t.string   "name"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index ["user_id"], name: "index_characters_on_user_id"
end

create_table "users", force: :cascade do |t|
  t.string   "name"
  t.integer  "age"
  t.string   "email"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.integer  "shard_no"
end
```

AR model:

```ruby
class User < ApplicationRecord
  include ActiveRecord::ShardFor::Model

  use_cluster :user, :hash_modulo
  def_distkey :email
end

class Character < ApplicationRecord
  include ActiveRecord::ShardFor::Model
  use_cluster :character, :distkey
  def_distkey :shard_no
  belongs_to :user

  delegate :shard_no, to: :user, allow_nil: true
end
```

use case:

```ruby
User.put!(name: 'alice', mail: 'alice@example.com', shard_no: 1)
user = User.shard_for('alice@example.com').find_by(mail: 'alice@example.com')
Character.put!(user: user, name: 'character1')
# => Create character to shard1
```