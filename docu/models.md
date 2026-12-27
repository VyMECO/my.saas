## Models

My.SaaS models are `Sequel::Model` classes that map PostgreSQL tables defined by extension DDL files. They use reusable modules from `lib/skeletons.rb` for persistence, serialization, validation, colors, storage, statuses, domain protocols and tristates, and expose a consistent set of methods (`list`, `errors`, `find`, `update`, `to_h`, etc.) that My.SaaS screens and APIs use.

- [1. Quick Start](#1-quick-start)
- [2. Model Methods](#2-model-methods)
- [3. Reusable Modules](#3-reusable-modules)
- [4. Validation Reference](#4-validation-reference)
- [5. Storage, Status and Other Modules](#5-storage-status-and-other-modules)
- [6. Technical Reference](#6-technical-reference)

### 1. Quick Start

#### 1.1 Table DDL

Define the table in `extensions/<your-extension>/sql/0.schema.ddl.1.sql`:

```sql
create table if not exists note (
    id uuid not null primary key,
    id_account uuid not null references account(id),
    id_user uuid null references "user"(id),
    create_time timestamp not null,
    update_time timestamp null,
    delete_time timestamp null,
    name varchar(500) not null,
    body varchar(8000) null,
    color_code varchar(50) not null default 'blue',
    color bigint not null default 255
);
```

Every table in the example models follows the same base columns: `id` (uuid), `id_account`, `id_user`, `create_time`, `update_time` and `delete_time`.

#### 1.2 Model Class

Create the model in `extensions/mass.notes/models/skeleton/note.rb`:

```ruby
module Mass
  class Note < Sequel::Model(:note)
    extend BlackStack::Palette
    extend BlackStack::Storage
    extend BlackStack::Validation
    extend BlackStack::InsertUpdate
    include BlackStack::Serialize

    many_to_one :account, :class => 'BlackStack::MySaaS::Account', :key => :id_account
    many_to_one :user, :class => 'BlackStack::MySaaS::User', :key => :id_user

    # Return a Sequel dataset used by list screens and APIs.
    def self.list(account, filters: {})
      err = key_errors(filters, allowed_keys: [:name])
      ds = base_list(account, filters: filters)
      filters.each do |k, v|
        if k.to_s == 'name'
          ds = ds.where(Sequel.ilike(:name, "%#{v}%"))
        else
          err << "Unknown filter #{k} for #{self.name}.list method."
        end
      end
      raise err.join("\n") if err.size > 0
      ds
    end

    # Return an array of validation error messages.
    def self.errors(h = {})
      ret = []
      ret += key_errors(h, allowed_keys: [:id_account, :id_user, :name, :body, :color_code])
      ret += naming_errors(h)
      ret += ownership_errors(h)
      ret += color_errors(h)
      ret
    end

    # Find an active record by id, or by name.
    def self.find(h = {})
      o = nil
      o = where(:id_account => h['id_account'], :id => h['id'], :delete_time => nil).first if h['id']
      o ||= where(:id_account => h['id_account'], :name => h['name'], :delete_time => nil).first if h['name']
      o
    end

    # Find a record including soft-deleted rows (required by upsert2).
    def self.find2(h = {})
      o = nil
      o = where(:id_account => h['id_account'], :id => h['id']).first if h['id']
      o ||= where(:id_account => h['id_account'], :name => h['name']).first if h['name']
      o
    end

    # Insert or update a record and return the object.
    def update(h = {}, in_memory_only: false, upsert_children: true)
      o = base_update(h, upsert_children: upsert_children)
      o.name = h['name']
      o.body = h['body'] if h.key?('body')
      o.color_code = h['color_code'] if h['color_code']
      o.color = self.class.rgb_to_int(self.class.pallette[o.color_code.to_sym]) if o.color_code
      o.save unless in_memory_only
      o
    end

    # Return the hash descriptor used by screens and APIs.
    def to_h
      ret = to_h_base
      ret['name'] = name unless name.nil?
      ret['body'] = body unless body.nil?
      ret['color_code'] = color_code.to_sym unless color_code.nil?
      ret
    end
  end
end
```

#### 1.3 Require Every Model File In The Extension

Every model file of an extension **must** be required in the extension's `lib/skeletons.rb` (`extensions/<extension>/lib/skeletons.rb`). My.SaaS only loads that file during boot (`app.rb` requires `extensions/<name>/lib/skeletons` for every appended extension); a model file that is not required there is never loaded.

```ruby
# extensions/mass.notes/lib/skeletons.rb

require 'extensions/mass.notes/models/skeleton/note'
# require 'extensions/mass.notes/models/skeleton/note_tag'
# ... require every other model in extensions/mass.notes/models/skeleton/
```

Add a `require` line for every new model file (models, join tables and any other `Sequel::Model` class) in the extension.

#### 1.4 Load Test Fixtures

The rest of this guide assumes `account` is an `Account` instance and `user` is a `User` that belongs to that account:

```ruby
require 'mysaas'
require 'lib/stubs'
require './config'

DB = BlackStack.db_connect
require 'lib/skeletons'

account = BlackStack::MySaaS::Account.first
user = BlackStack::MySaaS::User.where(:id_account => account.id).first
Mass::Note.where(:id_account => account.id).delete

puts account.id.guid?
# => true
puts user.id.guid?
# => true
```

#### 1.5 Create, Find and Query

`insert` validates the hash, assigns `id`, `create_time`, `update_time` and returns the saved model. Keys in `h` must be strings, matching Sinatra's `params`:

```ruby
note = Mass::Note.insert({
    'id_account' => account.id,
    'id_user' => user.id,
    'name' => 'Welcome',
    'body' => 'Hello world',
    'color_code' => 'blue',
})

puts note.id.guid?
# => true
puts note.name
# => Welcome
puts note.body
# => Hello world
puts note.color
# => 255
puts note.create_time.nil?
# => false

found = Mass::Note.find('id_account' => account.id, 'name' => 'Welcome')
puts found.id == note.id
# => true
```

Validation failures raise `RuntimeError` with the errors joined by newlines:

```ruby
begin
  Mass::Note.insert({'id_account' => account.id, 'name' => '', 'bad_key' => 'x'})
rescue => e
  puts e.message
end
```

```
The key 'bad_key' is not allowed in Note.
The name for Note is required.
```

Use `in_memory_only: true` to build the object without persisting it:

```ruby
memory_note = Mass::Note.insert({
    'id_account' => account.id,
    'id_user' => user.id,
    'name' => 'In Memory',
    'body' => 'Not saved',
    'color_code' => 'green',
}, in_memory_only: true)

puts memory_note.id.guid?
# => true
puts memory_note.update_time.nil?
# => true
puts Mass::Note.find('id_account' => account.id, 'name' => 'In Memory').nil?
# => true
```

### 2. Model Methods

#### 2.1 `list`, `count` and `page`

`BlackStack::InsertUpdate` provides `base_list`, `count` and `page`. The model implements `self.list(account, filters:)` on top of `base_list`. `base_list` filters by `id_account` (unless `account` is `nil`) and always excludes rows with `delete_time` set.

```ruby
Mass::Note.insert({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Second Note', 'body' => 'Body 2', 'color_code' => 'red'})
Mass::Note.insert({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Third Note', 'body' => 'Body 3', 'color_code' => 'yellow'})

puts Mass::Note.list(account, filters: {}).order(:name).all.map(&:name).inspect
# => ["Second Note", "Third Note", "Welcome"]
puts Mass::Note.list(account, filters: {'name' => 'second'}).all.map(&:name).inspect
# => ["Second Note"]
puts Mass::Note.list(nil, filters: {}).count
# => 3
puts Mass::Note.count(account, filters: {'name' => 'Note'})
# => 2
puts Mass::Note.page(account, page: 1, limit: 2, filters: {}).order(:name).all.map(&:name).inspect
# => ["Second Note", "Third Note"]
puts Mass::Note.page(account, page: 2, limit: 2, filters: {}).order(:name).all.map(&:name).inspect
# => ["Welcome"]

begin
  Mass::Note.list(account, filters: {'unknown' => 'x'})
rescue => e
  puts e.message
end
```

```
The key 'unknown' is not allowed in Note.
Unknown filter unknown for Mass::Note.list method.
```

`count` and `page` call `self.list` internally, so any custom filter logic in `self.list` also applies to them.

#### 2.2 `errors`

Each model implements `self.errors(h = {})` by chaining the reusable validation helpers and, when needed, its own cross-table checks. `insert`, `upsert` and `update` (via `base_update`) call `self.errors` automatically.

```ruby
p Mass::Note.errors({'id_account' => account.id, 'bad' => 'x'})
# => ["The key 'bad' is not allowed in Note.", "The name for Note is required."]
```

#### 2.3 `upsert`

`upsert` calls `self.find(h)`: if a record exists it updates it; otherwise it calls `insert` and returns the new object.

```ruby
updated = Mass::Note.upsert({
    'id_account' => account.id,
    'id_user' => user.id,
    'name' => 'Welcome',
    'body' => 'Updated body',
    'color_code' => 'yellow',
})

puts updated.body
# => Updated body
puts updated.color
# => 16776960
puts Mass::Note.where(:id_account => account.id, :name => 'Welcome').count
# => 1
```

#### 2.4 `upsert2` and `find2`

`upsert2` calls `self.find2(h)` instead of `find`. A model using `upsert2` must implement `find2` and include soft-deleted rows. When an existing deleted record is found, `upsert2` restores it by setting `delete_time` to `nil`.

```ruby
deleted = Mass::Note.find('id_account' => account.id, 'name' => 'Third Note')
deleted.delete_time = now
deleted.save

puts Mass::Note.find('id_account' => account.id, 'name' => 'Third Note').nil?
# => true
puts Mass::Note.find2('id_account' => account.id, 'name' => 'Third Note').nil?
# => false

restored = Mass::Note.upsert2({
    'id_account' => account.id,
    'id_user' => user.id,
    'name' => 'Third Note',
    'body' => 'Restored body',
    'color_code' => 'blue',
})

puts restored.delete_time.nil?
# => true
puts restored.body
# => Restored body
puts restored.id == deleted.id
# => true
```

#### 2.5 `insert_update_many`

`insert_update_many(array, logger: nil)` iterates an array of hashes and calls `upsert` for each one. Without a logger it uses `BlackStack::DummyLogger`.

```ruby
Mass::Note.insert_update_many([
    {'id_account' => account.id, 'id_user' => user.id, 'name' => 'Batch One', 'body' => 'B1', 'color_code' => 'blue'},
    {'id_account' => account.id, 'id_user' => user.id, 'name' => 'Batch Two', 'body' => 'B2', 'color_code' => 'green'},
])

puts Mass::Note.where(:id_account => account.id, :name => ['Batch One', 'Batch Two']).count
# => 2
```

#### 2.6 `update` and `base_update`

Models implement `update(h = {}, in_memory_only: false, upsert_children: true)`. `base_update(h, upsert_children:, manage_done_time:)`:

- normalizes `h` (see `normalize`) and validates it with `self.errors`;
- when `manage_done_time: true`, sets `done_time = now` the first time a record leaves the `:pending` status;
- returns `self` so the model can assign its own columns, save unless `in_memory_only`, and return the object.

```ruby
note = Mass::Note.find('id_account' => account.id, 'name' => 'Welcome')
updated = note.update({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Welcome', 'body' => 'Saved by update', 'color_code' => 'blue'})
puts updated.body
# => Saved by update
puts updated.is_a?(Mass::Note)
# => true
```

#### 2.7 `to_h` and `to_h_base`

`to_h_base` returns the common serialized fields. Models extend it with their specific columns:

```ruby
note = Mass::Note.find('id_account' => account.id, 'name' => 'Welcome')
h = note.to_h

p h.keys
# => ["id", "id_account", "id_user", "create_time", "update_time", "delete_time", "create_time_ago", "update_time_ago", "delete_time_ago", "name", "body", "color_code"]
puts h['name']
# => Welcome
puts h['body']
# => Saved by update
puts h['color_code'].inspect
# => :blue
puts h['create_time_ago'].end_with?('ago')
# => true
```

#### 2.8 `save` and `update_time`

`BlackStack::Serialize#save` sets `update_time = now` on every save before calling Sequel's `save`:

```ruby
note = Mass::Note.find('id_account' => account.id, 'name' => 'Welcome')
before = note.update_time
sleep 0.05
note.body = 'Touched'
note.save
puts note.update_time != before
# => true
```

### 3. Reusable Modules

| Module | How to load it in a model | Purpose |
| --- | --- | --- |
| `BlackStack::InsertUpdate` | `extend` | `base_list`, `count`, `page`, `insert`, `upsert`, `upsert2`, `insert_update_many`. |
| `BlackStack::Serialize` | `include` | `base_update`, `to_h_base`, `save`. |
| `BlackStack::Palette` | `extend` | RGB/hex conversions and named palette helpers. |
| `BlackStack::Storage` | `extend` | Uploads remote/local files to My.S3 (`store`). |
| `BlackStack::Status` | `extend` | `statuses`, `status_colors`, `status_code`. |
| `BlackStack::DomainProtocol` | `extend` | `domain_protocols`, `domain_protocols_code`. |
| `BlackStack::Tristate` | `extend` | `tristates`, `tristate_code`. |
| `BlackStack::Validation` | `extend` | All validators and normalizers described in section 4. |

#### 3.1 `BlackStack::Palette`

```ruby
puts Mass::Note.rgb_to_int([255, 165, 0])
# => 16753920
puts Mass::Note.rgb_to_hex([255, 165, 0])
# => #ffa500
p Mass::Note.int_to_rgb(16753920)
# => [255, 165, 0]
puts Mass::Note.int_to_hex(16753920)
# => #ffa500
p Mass::Note.pallette.keys
# => [:red, :green, :blue, :yellow, :orange, :cyan, :magenta, :white, :gray, :maroon, :olive, :navy, :purple, :teal, :light_blue, :light_green, :light_red, :black]
puts Mass::Note.pallette_to_hex(:orange)
# => #ffa500
p Mass::Note.pallette_to_rgb(:blue)
# => [0, 0, 255]
puts Mass::Note.pallette_to_int(:blue)
# => 255
```

### 4. Validation Reference

All methods below are class methods available when the model does `extend BlackStack::Validation`. Hash keys must be strings (`h['name']`, not `h[:name]`).

#### 4.1 `normalize`, `key_errors`, `mandatory_errors`

- `normalize(h)` trims and downcases `id_account` and `id_user` in place and returns the same hash.
- `key_errors(h, allowed_keys:)` rejects unknown keys; `id`, `create_time`, `update_time`, `delete_time`, `backtrace` and the `*_ago` keys are always allowed.
- `mandatory_errors(h, keys:)` reports missing or empty-string values (`nil` and `""`).

```ruby
h = {'id_account' => '  ABC-DEF  ', 'id_user' => ' User-ID '}
p Mass::Note.normalize(h).equal?(h)
# => true
p h
# => {"id_account"=>"abc-def", "id_user"=>"user-id"}

p Mass::Note.key_errors({'name' => 'x', 'id' => 'y', 'bad' => 'q'}, allowed_keys: [:name])
# => ["The key 'bad' is not allowed in Note."]

p Mass::Note.mandatory_errors({'name' => ''}, keys: [:name, :body])
# => ["The name is required for Note.", "The body is required for Note."]
```

#### 4.2 `url_errors`

`url_errors(h, keys:)` accepts `http://`/`https://` URLs, `file://` URIs and existing local file paths. HTTP errors (including 4xx/5xx) and connection failures are reported as not reachable. The examples below use a local HTTP server on `127.0.0.1:18080` serving `ok.txt`.

```ruby
p Mass::Note.url_errors({}, keys: [:web])
# => []
p Mass::Note.url_errors({'web' => 'file:///tmp/avatar.png'}, keys: [:web])
# => []
p Mass::Note.url_errors({'web' => 'file:///tmp/missing.png'}, keys: [:web])
# => ["The web 'file:///tmp/missing.png' for Note is not reachable."]
p Mass::Note.url_errors({'web' => 'not a url'}, keys: [:web])
# => ["The web 'not a url' for Note is not a valid URL or File."]
p Mass::Note.url_errors({'web' => 'http://127.0.0.1:18080/ok.txt'}, keys: [:web])
# => []
p Mass::Note.url_errors({'web' => 'http://127.0.0.1:18080/missing.txt'}, keys: [:web])
# => ["The web 'http://127.0.0.1:18080/missing.txt' for Note is not reachable. (HTTP 404)"]
```

#### 4.3 `email_errors`

```ruby
p Mass::Note.email_errors({'email' => 'user@example.com'}, keys: [:email])
# => []
p Mass::Note.email_errors({'email' => 'bad@'}, keys: [:email])
# => ["The email 'bad@' for Note must be a valid Email."]
p Mass::Note.email_errors({'email' => ''}, keys: [:email])
# => ["The email '' for Note must be a valid Email."]
p Mass::Note.email_errors({}, keys: [:email])
# => []
```

#### 4.4 LinkedIn and LinkedIn Company URLs

```ruby
puts Mass::Note.normalize_linkedin_url('linkedin.com/in/john-doe/?trk=x#top')
# => https://www.linkedin.com/in/john-doe
p Mass::Note.linkedin_errors({'linkedin' => 'https://www.linkedin.com/in/john-doe'}, keys: [:linkedin])
# => []
p Mass::Note.linkedin_errors({'linkedin' => 'https://www.linkedin.com/company/acme'}, keys: [:linkedin])
# => ["The linkedin 'https://www.linkedin.com/company/acme' for Note must be a valid LinkedIn URL."]

puts Mass::Note.normalize_linkedin_company_url('linkedin.com/company/acme?x=1#y')
# => https://www.linkedin.com/company/acme
p Mass::Note.linkedin_company_errors({'linkedin' => 'https://www.linkedin.com/company/acme'}, keys: [:linkedin])
# => []
p Mass::Note.linkedin_company_errors({'linkedin' => 'https://www.linkedin.com/in/john'}, keys: [:linkedin])
# => ["The linkedin 'https://www.linkedin.com/in/john' for Note must be a valid LinkedIn URL."]
```

#### 4.5 Indeed and Apollo URL Normalization

```ruby
puts Mass::Note.normalize_indeed_company_url('https://www.indeed.com/cmp/Acme?fccid=1')
# => https://www.indeed.com/cmp/Acme
p Mass::Note.indeed_company_errors({'indeed' => 'https://www.indeed.com/cmp/Acme'}, keys: [:indeed])
# => []
p Mass::Note.indeed_company_errors({'indeed' => 'https://www.linkedin.com/company/acme'}, keys: [:indeed])
# => ["The indeed 'https://www.linkedin.com/company/acme' for Note must be a valid Indeed URL."]

puts Mass::Note.normalize_apollo_company_url('https://app.apollo.io/#/organizations/123?x=1')
# => https://app.apollo.io/#/organizations/123
p Mass::Note.apollo_company_errors({'apollo' => 'https://app.apollo.io/#/organizations/123'}, keys: [:apollo])
# => []
p Mass::Note.apollo_company_errors({'apollo' => 'https://www.apollo.io/company/123'}, keys: [:apollo])
# => ["The apollo 'https://www.apollo.io/company/123' for Note must be a valid Apollo URL."]
```

#### 4.6 `tristate_errors`

```ruby
p Mass::Note.tristate_errors({'flag' => 'yes'}, keys: [:flag])
# => []
p Mass::Note.tristate_errors({'flag' => :no}, keys: [:flag])
# => []
p Mass::Note.tristate_errors({'flag' => 'maybe'}, keys: [:flag])
# => ["The flag 'maybe' for Note must be a valid tristate (any,yes,no)."]
p Mass::Note.tristate_errors({'flag' => nil}, keys: [:flag])
# => []
```

#### 4.7 Facebook and Facebook Company URLs

```ruby
puts Mass::Note.normalize_facebook_url('https://www.facebook.com/profile.php?id=100092915187620')
# => https://web.facebook.com/100092915187620
puts Mass::Note.normalize_facebook_url('facebook.com/john.doe/?ref=x#y')
# => https://web.facebook.com/john.doe
p Mass::Note.facebook_errors({'facebook' => 'https://www.facebook.com/john.doe'}, keys: [:facebook])
# => []
p Mass::Note.facebook_errors({'facebook' => 'https://www.facebook.com/john.doe/posts/123'}, keys: [:facebook])
# => ["The facebook 'https://www.facebook.com/john.doe/posts/123' for Note must be a valid Facebook URL."]

puts Mass::Note.normalize_facebook_company_url('https://www.facebook.com/acme?x=1')
# => https://web.facebook.com/acme
p Mass::Note.facebook_company_errors({'facebook' => 'https://web.facebook.com/acme'}, keys: [:facebook])
# => []
```

#### 4.8 Email and Domain Normalizers

```ruby
puts Mass::Note.normalize_email('  User@Example.COM ')
# => user@example.com
puts Mass::Note.normalize_domain('HTTPS://WWW.Example.com/path?x=1#frag')
# => example.com/path
puts Mass::Note.normalize_domain('example.com/')
# => example.com
```

> **Known limitation:** `normalize_domain` removes the scheme, `www.`, query string, fragment and trailing slash, but it keeps the URL path (`example.com/path` in the example above).

#### 4.9 `string_errors` and `domain_errors`

```ruby
p Mass::Note.string_errors({'s' => 'ok'}, keys: [:s])
# => []
p Mass::Note.string_errors({'s' => 5}, keys: [:s])
# => ["The s '5' for Note must be a string."]
p Mass::Note.domain_errors({'d' => 'example.com'}, keys: [:d])
# => []
p Mass::Note.domain_errors({'d' => 'not a domain'}, keys: [:d])
# => ["The d 'not a domain' for Note must be a valid domain."]
```

#### 4.10 `int_errors` and `float_errors`

`int_errors` accepts `Integer` values inclusive of `min` and `max`. `float_errors` accepts only `Float` values (an `Integer` is reported as not a float) and is also inclusive.

```ruby
p Mass::Note.int_errors({'n' => 5}, min: 1, max: 10, keys: [:n])
# => []
p Mass::Note.int_errors({'n' => 0}, min: 1, max: 10, keys: [:n])
# => ["The n '0' for Note must be greater than 1."]
p Mass::Note.int_errors({'n' => 11}, min: 1, max: 10, keys: [:n])
# => ["The n '11' for Note must be less than 10."]
p Mass::Note.int_errors({'n' => '5'}, min: 1, max: 10, keys: [:n])
# => ["The n '5' for Note must be an integer."]
p Mass::Note.int_errors({'n' => 10}, min: 1, max: 10, keys: [:n])
# => []

p Mass::Note.float_errors({'f' => 1.5}, min: 0.0, max: 2.0, keys: [:f])
# => []
p Mass::Note.float_errors({'f' => 2}, min: 0.0, max: 2.0, keys: [:f])
# => ["The f '2' for Note must be a float."]
p Mass::Note.float_errors({'f' => 3.0}, min: 0.0, max: 2.0, keys: [:f])
# => ["The f '3.0' for Note must be less than 2.0."]
```

#### 4.11 `date_errors` and `boolean_errors`

`date_errors` uses Ruby's `Date.parse`; `boolean_errors` accepts only `true` and `false`. `nil` values are skipped, and any other non-boolean value fails.

```ruby
p Mass::Note.date_errors({'d' => '2026-12-27'}, keys: [:d])
# => []
p Mass::Note.date_errors({'d' => 'not-a-date'}, keys: [:d])
# => ["The d 'not-a-date' for Note must be a date."]
p Mass::Note.date_errors({'d' => ''}, keys: [:d])
# => ["The d '' for Note must be a date."]

p Mass::Note.boolean_errors({'b' => true}, keys: [:b])
# => []
p Mass::Note.boolean_errors({'b' => 'yes'}, keys: [:b])
# => ["The b 'yes' for Note must be a boolean."]
p Mass::Note.boolean_errors({'b' => nil}, keys: [:b])
# => []
```

#### 4.12 `ownership_errors`

`ownership_errors` requires `id_account` to be a guid that exists in `account`; `id_user` is optional, but when present it must be a guid that exists in `user` and belongs to the account.

```ruby
p Mass::Note.ownership_errors({})
# => ["The id_account for Note is required."]
p Mass::Note.ownership_errors({'id_account' => account.id})
# => []
p Mass::Note.ownership_errors({'id_account' => account.id, 'id_user' => user.id})
# => []
p Mass::Note.ownership_errors({'id_account' => '00000000-0000-0000-0000-000000000000'})
# => ["The id_account for Note must exist."]
p Mass::Note.ownership_errors({'id_account' => account.id, 'id_user' => '00000000-0000-0000-0000-000000000000'})
# => ["The id_user for Note must exist.", "The user for Note must belong to the account."]
```

#### 4.13 `naming_errors` and `color_errors`

`naming_errors` requires `name` and checks that it is a string shorter than 255 characters. Uniqueness is not checked by this helper (the code is commented out in the current implementation); enforce uniqueness with a database constraint or extension logic when needed.

```ruby
p Mass::Note.naming_errors({})
# => ["The name for Note is required."]
p Mass::Note.naming_errors({'name' => 123})
# => ["The name for Note must be a string."]
p Mass::Note.naming_errors({'name' => 'x' * 256})
# => ["The name for Note must be less than 255 characters."]
p Mass::Note.naming_errors({'name' => 'ok'})
# => []

p Mass::Note.color_errors({'color_code' => :blue})
# => []
p Mass::Note.color_errors({'color_code' => :notacolor})
# => ["The color_code for Note must be a valid key from the palette."]
p Mass::Note.color_errors({'color_code' => 123})
# => ["The color_code for Note must be a symbol or string."]
```

> **Known limitations:** `color_errors` only validates palette membership when `color_code` is a `Symbol`; an unknown `String` value such as `'notacolor'` returns `[]`. Also, the model must `extend BlackStack::Palette` before calling `color_errors`, otherwise a `Symbol` value raises `NameError` because `pallette` is not defined.

### 5. Storage, Status and Other Modules

#### 5.1 `BlackStack::Storage`

Extend the model with `BlackStack::Storage` and configure the `MY_S3_URL` and `MY_S3_API_KEY` constants in `MySaaSFile`. The example assumes `/tmp/avatar.png` exists and a local My.S3 server is listening on `http://127.0.0.1:4567`.

```ruby
# MY_S3_URL and MY_S3_API_KEY are configured in MySaaSFile.
url = Mass::Note.store(
    url: 'file:///tmp/avatar.png',
    filename: 'avatar.png',
    dropbox_folder: 'notes/avatars'
)

puts url
# => http://127.0.0.1:4567/notes/avatars/avatar.png

begin
  Mass::Note.store(
      url: 'ftp://127.0.0.1/avatar.png',
      filename: 'avatar.png',
      dropbox_folder: 'notes'
  )
rescue BlackStack::Storage::MyS3StorageError => e
  puts e.message
end
# => Unsupported URL schema for ftp://127.0.0.1/avatar.png
```

`http://` and `https://` URLs are downloaded and uploaded to My.S3; `file://` URLs are read from the local filesystem. If `MY_S3_URL` is missing, `store` raises `BlackStack::Storage::MyS3StorageError` with `MY_S3_URL is not configured`.

#### 5.2 `BlackStack::Status` and `manage_done_time`

This example uses a second table and model:

```sql
create table if not exists task (
    id uuid not null primary key,
    id_account uuid not null references account(id),
    id_user uuid null references "user"(id),
    create_time timestamp not null,
    update_time timestamp null,
    delete_time timestamp null,
    name varchar(500) not null,
    status int not null default 0,
    done_time timestamp null
);
```

```ruby
module Mass
  class Task < Sequel::Model(:task)
    extend BlackStack::Status
    extend BlackStack::DomainProtocol
    extend BlackStack::Tristate
    extend BlackStack::Palette
    extend BlackStack::Validation
    extend BlackStack::InsertUpdate
    include BlackStack::Serialize

    def self.errors(h = {})
      []
    end

    def self.find(h = {})
      o = nil
      o = where(:id_account => h['id_account'], :id => h['id']).first if h['id']
      o ||= where(:id_account => h['id_account'], :name => h['name']).first if h['name']
      o
    end

    def update(h = {}, in_memory_only: false, upsert_children: true)
      o = base_update(h, upsert_children: upsert_children, manage_done_time: true)
      o.name = h['name'] if h['name']
      o.status = self.class.status_code(h['status']) if h['status']
      o.save unless in_memory_only
      o
    end
  end
end
```

Status helpers:

```ruby
p Mass::Task.statuses
# => [:pending, :running, :performed, :failed, :aborted, :canceled]
p Mass::Task.status_colors
# => [:gray, :blue, :green, :red, :black, :black]
puts Mass::Task.status_code(:pending)
# => 0
puts Mass::Task.status_code('performed')
# => 2
puts Mass::Task.status_code(:unknown).inspect
# => nil
```

`base_update(..., manage_done_time: true)` sets `done_time` only when the record moves out of `:pending` for the first time:

```ruby
Mass::Task.where(:id_account => account.id).delete
task = Mass::Task.insert({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Task 1'})
task.status = Mass::Task.status_code(:pending)
task.done_time = nil
task.save

puts task.done_time.nil?
# => true

task = Mass::Task.upsert({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Task 1', 'status' => 'running'})
puts task.status
# => 1
puts task.done_time.nil?
# => false
first_done_time = task.done_time

sleep 0.02
task = Mass::Task.upsert({'id_account' => account.id, 'id_user' => user.id, 'name' => 'Task 1', 'status' => 'performed'})
puts task.status
# => 2
puts task.done_time == first_done_time
# => true
```

#### 5.3 `BlackStack::DomainProtocol`

```ruby
p Mass::Task.domain_protocols
# => [:http, :https]
puts Mass::Task.domain_protocols_code(:http)
# => 0
puts Mass::Task.domain_protocols_code('https')
# => 1
puts Mass::Task.domain_protocols_code(:ftp).inspect
# => nil
```

#### 5.4 `BlackStack::Tristate`

```ruby
p BlackStack::Tristate.tristates
# => [:any, :yes, :no]
p Mass::Task.tristates
# => [:any, :yes, :no]
puts Mass::Task.tristate_code(:any)
# => 0
puts Mass::Task.tristate_code('yes')
# => 1
puts Mass::Task.tristate_code(:no)
# => 2
```

### 6. Technical Reference

1. **String keys:** validators and model methods look up `h['key']` using strings. Sinatra params and API payloads provide string keys; convert symbols before calling `insert`, `errors`, `update` or `upsert`.
2. **`extend` vs `include`:** modules that expose class methods (`InsertUpdate`, `Validation`, `Palette`, `Storage`, `Status`, `DomainProtocol`, `Tristate`) must be loaded with `extend`. `BlackStack::Serialize` exposes instance methods (`base_update`, `to_h_base`, `save`) and must be loaded with `include`.
3. **Soft delete:** `base_list` and `find` examples filter `delete_time => nil`. Use `find2` (without that filter) when implementing `upsert2`.
4. **Validation chain:** `self.errors(h)` should return an array of human-readable messages. `insert`, `upsert` and `base_update` raise or return them; do not call `save` when `in_memory_only` is true.
5. **`manage_done_time`:** only models with `status` and `done_time` columns should pass `manage_done_time: true` to `base_update`.
6. **`status_code(nil)`:** `Status.status_code`, `DomainProtocol.domain_protocols_code` and `Tristate.tristate_code` call `key.to_sym`; passing `nil` raises `NoMethodError`. Guard optional values with `if h['status']` as shown in the example models.
7. **`normalize_domain`:** strips scheme, `www.`, query, fragment and trailing slash, but keeps any path segment (see Known limitation in section 4.8).
8. **Naming uniqueness:** `naming_errors` validates presence, string type and length; uniqueness is not enforced by the helper in the current implementation.
9. **Module loading:** every model file under `extensions/<extension>/models/skeleton/` must be explicitly required in `extensions/<extension>/lib/skeletons.rb`. My.SaaS requires all extension `lib/skeletons.rb` files during boot; model files not required there are not loaded.
