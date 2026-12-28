## API Stubs

API Stubs connect My.SaaS models to remote clients in two halves:

- **Server side:** an extension registers its `Sequel::Model` classes with `BlackStack::API.set_server(classes: { ... })`. The My.SaaS core then exposes the generic JSON endpoints under `/api1.0/:object/...` (insert, update, upsert, page, get, delete, etc.).
- **Client side:** stub classes inherit from `BlackStack::Base` (defined in `blackstack-core`) and implement `self.object_name`. `BlackStack::Base` calls `BlackStack::API.post`, which sends JSON requests to the endpoints registered on the server.

`mass-client` ships the base-line stubs for the ConnectionSphere objects (leads, companies, tags, profiles, outreach, etc.) and their first-line specializations. This guide explains how to register new objects, configure the client, implement and use stub classes, and where the code lives.

- [1. Quick Start](#1-quick-start)
- [2. Client Setup](#2-client-setup)
- [3. Defining A Stub](#3-defining-a-stub)
- [4. Calling The API](#4-calling-the-api)
- [5. `BlackStack::Base` Reference](#5-blackstackbase-reference)
- [6. Server API Endpoints](#6-server-api-endpoints)
- [7. Server-Side Registration](#7-server-side-registration)
- [8. `mass-client` Stubs](#8-mass-client-stubs)
- [9. Extension `lib/stubs.rb`](#9-extension-libstubsrb)
- [10. Technical Reference](#10-technical-reference)

### 1. Quick Start

#### 1.1 Server: Register the Model

In the extension `app.rb`:

```ruby
# extensions/mass.notes/app.rb
BlackStack::API.set_server(
    classes: {
        # object_name => model class
        :note => Mass::Note,
    }
)
```

The key (`:note`) is the `:object` segment used in URL paths: `/api1.0/note/insert.json`, `/api1.0/note/page.json`, etc. The value must be a `Sequel::Model` class implementing the standard model methods (`list`, `errors`, `find`, `find2`, `insert`, `update`, `upsert`, `upsert2`, `to_h`; see [Models](models.md)).

#### 1.2 Client: Configure the Connection

Use `mass-client` (`Mass.set`) or configure `BlackStack::API` directly:

```ruby
require 'blackstack-core'

BlackStack::API.set_client(
    api_key: '4db9d88c-dee9-4b5a-8d36-134d38e9f763',
    api_url: 'http://127.0.0.1',
    api_port: 3001,
    api_version: '1.0',
    backtrace: false,
)

puts BlackStack::API.api_url
# => http://127.0.0.1
puts BlackStack::API.api_port
# => 3001
puts BlackStack::API.api_version
# => 1.0
puts BlackStack::API.backtrace
# => false
p BlackStack::API.post(endpoint: 'ping', params: {})
# => {"status"=>"success", "value"=>""}
```

#### 1.3 Define the Stub and Call It

```ruby
module Mass
    class Note < BlackStack::Base
        def self.object_name
            'note'
        end
    end
end

note = Mass::Note.upsert({
    'name' => 'Client Note',
    'body' => 'From client',
    'color_code' => 'blue',
})

puts note.class
# => Mass::Note
puts note.desc['name']
# => Client Note
puts note.desc['body']
# => From client
```

### 2. Client Setup

#### 2.1 `BlackStack::API.set_client`

| Parameter | Default | Description |
| --- | --- | --- |
| `api_key:` | required | GUID API key of the account. |
| `api_url:` | required | Scheme + host of the My.SaaS server (no trailing slash, no port). |
| `api_version:` | `'1.0'` | API version used in `/api<version>/...`. |
| `api_port:` | `nil` | Server port. Set it explicitly; a `nil` port produces `http://host:/...`. |
| `backtrace:` | `false` | Ask the server to include exception backtraces in error responses. |

#### 2.2 `Mass.set` (`mass-client`)

```ruby
require 'mass-client'

Mass.set(
    api_key: '4db9d88c-dee9-4b5a-8d36-134d38e9f763',
    api_url: 'http://127.0.0.1',
    api_port: 3001,
    backtrace: false,
    download_path: ['/tmp'],
    my_s3_url: 'http://127.0.0.1:4567',
    my_s3_api_key: 'test_api_key_123',
)

puts Mass.download_path.inspect
# => ["/tmp"]
puts Mass.my_s3_url
# => http://127.0.0.1:4567
```

`download_path` accepts a non-empty string or an array of non-empty strings; anything else raises `ArgumentError`:

```ruby
begin
    Mass.set(
        api_key: '4db9d88c-dee9-4b5a-8d36-134d38e9f763',
        api_url: 'http://127.0.0.1',
        api_port: 3001,
        download_path: 123,
    )
rescue ArgumentError => e
    puts e.message
end
# => The parameter 'download_path' must be a string or an array of strings.
```

`Mass.set` also accepts `subaccount:` (the name of a sub-account). When provided, the client calls `POST /api1.0/resolve/get.json` to replace the base credentials with the sub-account API key/URL/port. In the core My.SaaS schema the `SubAccount` model lives in the `mass.account` extension; without it, this lookup fails.

### 3. Defining A Stub

A minimal stub only implements `self.object_name`:

```ruby
module Mass
    class Note < BlackStack::Base
        def self.object_name
            'note'
        end
    end
end
```

`BlackStack::Base` provides `initialize(h)` (stores the JSON hash in `desc`) and `child_class_instance` (returns `self` by default). Override `child_class_instance` to specialize the instance based on the descriptor, as `Mass::Profile` does:

```ruby
puts Mass::Profile.new({
    'profile_type' => 'ProfileAPI',
    'profile_type_desc' => {'name' => 'ProfileAPI'},
}).child_class_instance.class
# => Mass::ProfileAPI
puts Mass::ProfileAPI.superclass
# => Mass::Profile
puts Mass::ProfileMTA.superclass
# => Mass::Profile
puts Mass::ProfileRPA.superclass
# => Mass::Profile
```

### 4. Calling The API

With `Mass.set` or `BlackStack::API.set_client` configured:

```ruby
note = Mass::Note.upsert({
    'name' => 'Client Note',
    'body' => 'From client',
    'color_code' => 'blue',
})
id = note.desc['id']

puts Mass::Note.get(id).desc['body']
# => From client
puts Mass::Note.page(page: 1, limit: 10).map { |o| o.desc['name'] }.include?('Client Note')
# => true
puts Mass::Note.count >= 1
# => true

updated = Mass::Note.update({
    'id' => id,
    'name' => 'Client Note',
    'body' => 'Updated from client',
    'color_code' => 'green',
})
puts updated.desc['body']
# => Updated from client
puts updated.update.desc['body']
# => Updated from client
puts updated.upsert.desc['body']
# => Updated from client

restored = Mass::Note.upsert2({
    'name' => 'Client Note',
    'body' => 'Upsert2 body',
    'color_code' => 'yellow',
})
puts restored.desc['body']
# => Upsert2 body

deleted = Mass::Note.delete(id)
puts deleted.desc['delete_time'].nil?
# => false

begin
    Mass::Note.get(id)
rescue => e
    puts e.message
end
# => Error calling get endpoint: note not found
```

`upsert` returns `nil` when the server responds with `'result' => {}`. `get`, `insert`, `update`, `upsert`, and `upsert2` return a stub instance; `page` returns an array of instances (each passed through `child_class_instance`); `count` returns an integer; `delete` returns the soft-deleted instance.

#### 4.1 Curl Equivalent

```bash
API_KEY='4db9d88c-dee9-4b5a-8d36-134d38e9f763'
BASE='http://127.0.0.1:3001'

curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"api_key\":\"$API_KEY\"}" \
  "$BASE/api1.0/ping.json"
# => {"status":"success","value":""}

curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"api_key\":\"$API_KEY\",\"desc\":{\"name\":\"Curl Note\",\"body\":\"Hello\",\"color_code\":\"blue\"}}" \
  "$BASE/api1.0/note/insert.json"
# => {"status":"success","result":{"id":"...","name":"Curl Note","body":"Hello","color_code":"blue",...}}

curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"api_key\":\"$API_KEY\",\"page\":1,\"limit\":10,\"filters\":{}}" \
  "$BASE/api1.0/note/page.json"
# => {"status":"success","results":[...],"total":N}
```

All `:api_key` endpoints must use `POST`; a `GET` request is rejected with `{"status":"Pages with an `api_key` parameter are only available for POST requests.","value":""}`.

### 5. `BlackStack::Base` Reference

#### 5.1 Class Methods

| Method | Request / Endpoint | Returns |
| --- | --- | --- |
| `object_name` | — | Must be overridden; raises otherwise. |
| `page(id_account: nil, promiscuous: false, page:, limit:, filters: {})` | `:object/page` | Array of stub instances. |
| `count` | `:object/count` | Integer (`result.to_i`). |
| `get(id)` | `:object/get` | Stub instance. |
| `delete(id)` | `:object/delete` | Soft-deleted stub instance. |
| `update(desc)` | `:object/update` | Updated stub instance. |
| `update_status(desc)` | `:object/update_status` | `nil` (see Known issues). |
| `insert(desc)` | `:object/insert` | Inserted stub instance. |
| `upsert(desc)` | `:object/upsert` | Updated/inserted instance, or `nil` when `result == {}`. |
| `upsert2(desc)` | `:object/upsert2` | Updated/inserted/restored instance, or `nil`. |
| `account_value(id_account: nil, field:)` | `account_value` | Account field value. |

All methods send `backtrace` from `BlackStack::API.backtrace` and `api_key` in the JSON body, and raise `RuntimeError` (`"Error calling <endpoint> endpoint: <status>"`) when the response `status` is not `'success'`.

#### 5.2 Instance Methods

| Method | Behavior |
| --- | --- |
| `initialize(h)` | Sets `self.desc = h`. |
| `child_class_instance` | Returns `self` by default; override it to return a specialized subclass instance. |
| `update` | Calls `self.class.update(self.desc)`. |
| `upsert` | Calls `self.class.upsert(self.desc)`. |
| `update_status` | Should call `self.class.update_status(self.desc)` (see Known issues). |
| `zyte_html(url, api_key:, options:, data_filename:)` | Downloads HTML via `ZyteClient`. |
| `zyte_snapshot(url, api_key:, options:, data_filename:, dropbox_folder: nil, retry_times: 3)` | Downloads HTML and uploads it to Dropbox. |

### 6. Server API Endpoints

All generic object routes live in `app.rb` and render templates under `views/api1.0/`. The `:api_key` condition:

1. reads the JSON body (must include a valid `api_key` GUID);
2. resolves `@account` from the `account` table;
3. requires `POST`;
4. sets `@return_message['status'] = 'success'` (symbol key) and each view returns JSON.

For sysowner accounts (`SU_API_KEY`), write operations require `desc['id_account']`; for normal accounts the server forces `desc['id_account']` to the authenticated account. `page` requires `id_account` or `promiscuous: true` for sysowners.

| Endpoint | Body parameters | Behavior |
| --- | --- | --- |
| `/api1.0/ping.json` | `api_key` | Returns `{"status":"success","value":""}`. |
| `/api1.0/:object/page.json` | `page`, `limit`, `filters`, `order`, `asc`, `id_account`, `promiscuous` | Calls `cls.page(a, page:, limit:, filters:)`, orders and paginates, returns `results` (array of `to_h`) and `total`. |
| `/api1.0/:object/count.json` | `api_key` | Non-sysowner: count of `id_account` active rows. Sysowner: count of all active rows. |
| `/api1.0/:object/get.json` | `id` (guid) | Returns one active row as `result`. |
| `/api1.0/:object/insert.json` | `desc` | Calls `cls.insert(desc).to_h`. |
| `/api1.0/:object/update.json` | `desc` with `id` | Finds row, calls `o.update(desc)`, returns `result`. |
| `/api1.0/:object/delete.json` | `id` (guid) | Sets `delete_time = now` (and `active = false` if boolean `active` exists), returns `result`. |
| `/api1.0/:object/delete_many.json` | `ids` (array) | Soft-deletes rows with a single SQL `UPDATE`; returns `{"status":"success"}`. |
| `/api1.0/:object/upsert.json` | `desc` | Calls `cls.upsert(desc)`, returns `result` (jobs may use `to_h_compact`). |
| `/api1.0/:object/upsert2.json` | `desc` | Calls `cls.upsert2(desc).to_h`. |
| `/api1.0/account_value.json` | `field`, `id_account` (sysowner) | Returns `@account[field.to_sym]`. |
| `/api1.0/resolve/get.json` | `name` (subaccount) | Resolves sub-account API key, URL and port. |
| `/api1.0/subaccount/*` | varies | Super-user operations: `get`, `create`, `delete`, `get_subaccount_assigned_to_profile`. |

### 7. Server-Side Registration

`BlackStack::API.set_server(classes: { ... })` merges new entries into the `BlackStack::API.classes` map:

```ruby
class DummyModel; end

BlackStack::API.set_server(classes: { :dummy => DummyModel })

puts BlackStack::API.classes[:dummy] == DummyModel
# => true
```

In an extension, place the registration in `extensions/<extension>/app.rb`; My.SaaS requires every extension `app.rb` at boot. Each registered class must implement the standard model methods described in [Models](models.md).

### 8. `mass-client` Stubs

`mass-client` (`~/code1/extras/mass-client/lib/mass-client.rb`) requires `blackstack-core` and defines `Mass.set` plus stub classes in `lib/base-line/` and `lib/first-line/`.

#### 8.1 Base-Line Stubs

Each base-line class inherits `BlackStack::Base` and only overrides `self.object_name` (plus special initializers where noted):

| Class | `object_name` |
| --- | --- |
| `Mass::AIAgent` | `ai_agent` |
| `Mass::Channel` | `channel` |
| `Mass::Company` | `company` |
| `Mass::ConnectionCheck` | `connectioncheck` |
| `Mass::DataType` | `data_type` |
| `Mass::Enrichment` | `enrichment` |
| `Mass::EnrichmentType` | `enrichment_type` |
| `Mass::Event` | `event` |
| `Mass::Headcount` | `headcount` |
| `Mass::InboxCheck` | `inboxcheck` |
| `Mass::Industry` | `industry` |
| `Mass::Job` | `job` |
| `Mass::Lead` | `lead` |
| `Mass::Location` | `location` |
| `Mass::Outreach` | `outreach` |
| `Mass::OutreachType` | `outreach_type` |
| `Mass::Profile` | `profile` |
| `Mass::ProfileType` | `profile_type` |
| `Mass::Request` | `request` |
| `Mass::Revenue` | `revenue` |
| `Mass::Rule` | `rule` |
| `Mass::Source` | `source` |
| `Mass::SourceType` | `source_type` |
| `Mass::Tag` | `tag` |
| `Mass::Unsubscribe` | `unsubscribe` |

Example using the built-in `Mass::Tag` stub (the server must expose a `tag` object):

```ruby
tag = Mass::Tag.upsert({'name' => 'testing', 'color_code' => 'orange'})
puts tag.class
# => Mass::Tag
puts tag.desc['name']
# => testing
puts tag.desc['color_code']
# => orange
puts Mass::Tag.page(page: 1, limit: 10).map { |o| o.desc['name'] }.include?('testing')
# => true
```

Special base-line classes:

- `Mass::Profile`: resolves `type` from `profile_type_desc`; `child_class_instance` maps `desc['profile_type']` to `Mass::<profile_type>`; provides `running?`, `inboxcheck`, `connectioncheck`, and cloud upload helpers (`upload_file_to_s3`, `create_s3_folder`, `download_image`, `download_image_0`).
- `Mass::Outreach`: initializes `type`, `profile`, `lead`, `company`, `profile_type`; `child_class_instance` maps `desc['outreach_type']` to `Mass::<outreach_type>`.
- `Mass::Enrichment`: initializes `type`, `profile`, `lead`, `company`, `profile_type`; `child_class_instance` maps `desc['enrichment_type']` to `Mass::<enrichment_type>`; `do(logger:)` is a placeholder to override.
- `Mass::Job`: initializes `profile` and `source`; overrides `upsert` to submit `events` individually; `do` delegates to `source.do`; `can_download_images?` checks profile/source flags.
- `Mass::ConnectionCheck` / `Mass::InboxCheck`: resolve `profile` with `Mass::Profile.get(id_profile)`.
- `Mass::Request`: `perform(l)`, `start_browser(l)`, `stop_browser(l)` helpers.

#### 8.2 First-Line Stubs

`first-line/` contains subclasses of `Mass::Profile` for specific access types:

- `Mass::ProfileAPI < Mass::Profile` (stub currently empty; override as needed for API access profiles).
- `Mass::ProfileMTA < Mass::Profile` (IMAP `inboxcheck` implementation).
- `Mass::ProfileRPA < Mass::Profile` (Selenium/AdsPower automation helpers: `resolve_dual_url`, `start_headless_server`, `driver`, `screenshot`, `snapshot`, `scroll_down`, `one_tab`, `automatic_downloads`, `wait_for_file`).

### 9. Extension `lib/stubs.rb`

My.SaaS core loads its own `lib/stubs.rb` (extension and funnel stubs). ConnectionSphere extensions (`mass.account`, `mass.commons`, `mass.subaccount`) include an `extensions/<extension>/lib/stubs.rb` placeholder with this comment:

```ruby
# All stub classes are defined in the repositories: mass-client and mass-sdk.
```

Extension background processes explicitly require these files (for example `require 'extensions/mass.commons/lib/stubs'` and `require 'extensions/mass.subaccount/lib/stubs'`). In the current `app.rb`, extension `lib/stubs.rb` files are not required automatically during app boot (only root `lib/stubs.rb`, extension `main.rb`, extension `lib/skeletons.rb` and extension `app.rb` are loaded).

If your extension defines its own stub classes, put them in `extensions/<extension>/lib/stubs.rb` (and require any per-file stub classes from there):

```ruby
# extensions/mass.notes/lib/stubs.rb
require 'blackstack-core'

module Mass
    class Note < BlackStack::Base
        def self.object_name
            'note'
        end
    end
end
```

Then require that file from your client script:

```ruby
require 'extensions/mass.notes/lib/stubs'

puts Mass::Note.object_name
# => note
```

### 10. Technical Reference

1. **URL composition:** `BlackStack::API.post(endpoint:, params: {})` posts JSON to `#{api_url}:#{api_port}/api#{api_version}/#{endpoint}.json`, adding `params['api_key'] = api_key`.
2. **Error handling:** `BlackStack::API.post` rescues transport/JSON errors and returns `{'status' => e.message, 'value' => e.to_console}`. `BlackStack::Base` raises `RuntimeError` when `ret['status'] != 'success'`.
3. **Object keys:** `self.object_name` must match the symbol key registered with `BlackStack::API.set_server` (e.g., `'note'` ↔ `:note`).
4. **Soft delete:** `delete.json` sets `delete_time` and `active = false` (when boolean); `get`/`page`/`count` exclude rows with `delete_time` set.
5. **Known server/client bugs (pending fix):**
   - `/api1.0/:object/errors.json` routes to `views/api1.0/errors.erb`, but the file is named `views/api1.0/error.erb`; the endpoint raises `Errno::ENOENT`.
   - `views/api1.0/get_many.erb` has a syntax error (`a = []]`) and returns 500.
   - `views/api1.0/update_status.erb` has a syntax error (`class.status_code` instead of `cls.status_code`) and returns 500.
   - `views/api1.0/account_value.erb` sets `a = @account.id` for non-sysowner accounts and then calls `a[field.to_sym]`, raising `TypeError: no implicit conversion of Symbol into Integer`; it should use `@account`.
   - `BlackStack::Base` has no class method `errors`, although the `errors` endpoint exists; calling `Mass::Note.errors(...)` raises `NoMethodError`.
   - `BlackStack::Base#update_status` (instance) calls `self.class.update(self.desc)` instead of `self.class.update_status(self.desc)`.
   - `views/api1.0/error.erb` uses a string `'status'` key while `@return_message` starts with a symbol `:status` key, so error JSON responses can contain duplicate `status` keys.
   - `Mass.set(subaccount:)` calls `/api1.0/resolve/get.json`, which requires `BlackStack::MySaaS::SubAccount`; that model is defined by the `mass.account` extension, not by the core repository.
