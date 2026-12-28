## API Publishing

API Publishing is the server-side counterpart of [API Stubs](api_stubs.md). It explains how a My.SaaS extension publishes HTTP APIs:

- registers `Sequel::Model` classes with `BlackStack::API.set_server(classes: { ... })` so the core exposes the generic `/api1.0/:object/...` CRUD endpoints;
- declares custom endpoints, webhooks and versioned routes in `extensions/<extension>/app.rb`, rendering JSON responses from ERB views under `extensions/<extension>/views/api1.0/...`.

The canonical example is `BlackStack::API.set_server` in `~/code1/slave/extensions/mass.subaccount/app.rb`, which publishes `Mass::Lead`, `Mass::Company`, `Mass::Tag`, `Mass::Job`, `Mass::Outreach`, `Mass::Enrichment` and other models.

- [1. Quick Start](#1-quick-start)
- [2. Publishing Models With `BlackStack::API.set_server`](#2-publishing-models-with-blackstackapiset_server)
- [3. Publishing Custom Endpoints](#3-publishing-custom-endpoints)
- [4. Authentication, Scoping And Permissions](#4-authentication-scoping-and-permissions)
- [5. Webhooks And API Call Tracking](#5-webhooks-and-api-call-tracking)
- [6. Versioned APIs](#6-versioned-apis)
- [7. Route Ordering And Naming](#7-route-ordering-and-naming)
- [8. Technical Reference](#8-technical-reference)

### 1. Quick Start

#### 1.1 Publish a Model and a Custom Endpoint

In `extensions/mass.notes/app.rb`:

```ruby
BlackStack::API.set_server(
    classes: {
        :note => Mass::Note,
    }
)

post '/api1.0/note/summary.json', :api_key => true do
    erb :'/extensions/mass.notes/views/api1.0/note/summary'
end
```

Create the view `extensions/mass.notes/views/api1.0/note/summary.erb`:

```erb
<%
@return_message[:status] = 'success'
begin
    @return_message[:result] = {
        'total' => Mass::Note.count(@account),
        'names' => Mass::Note.list(@account, filters: {}).order(:name).all.map(&:name),
    }
rescue => e
    @return_message[:status] = @body['backtrace'] ? e.to_console : e.message
end
return @return_message.to_json
%>
```

Call the published endpoints:

```bash
API_KEY='4db9d88c-dee9-4b5a-8d36-134d38e9f763'
ACC='897b4c5e-692e-400f-bc97-8ee0e3e1f1cf'
BASE='http://127.0.0.1:3001'

curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"api_key\":\"$API_KEY\",\"desc\":{\"id_account\":\"$ACC\",\"name\":\"Published Note 1\",\"body\":\"Body\",\"color_code\":\"blue\"}}" \
  "$BASE/api1.0/note/insert.json"
# => {"status":"success","result":{"id":"...","name":"Published Note 1",...}}

curl -s -X POST -H 'Content-Type: application/json' \
  -d "{\"api_key\":\"$API_KEY\"}" \
  "$BASE/api1.0/note/summary.json"
# => {"status":"success","result":{"total":1,"names":["Published Note 1"]}}
```

### 2. Publishing Models With `BlackStack::API.set_server`

`BlackStack::API.set_server(classes: {})` merges a hash of `object_name` symbols to `Sequel::Model` classes into the global `BlackStack::API.classes` registry:

```ruby
class NoteModel; end
class OtherModel; end

BlackStack::API.set_server(classes: { :note => NoteModel })
BlackStack::API.set_server(classes: { :other => OtherModel })

puts BlackStack::API.classes[:note] == NoteModel
# => true
puts BlackStack::API.classes[:other] == OtherModel
# => true
```

Each key becomes the `:object` segment of the generic endpoints implemented by `app.rb` and `views/api1.0/`: `page.json`, `count.json`, `get.json`, `get_many.json`, `errors.json`, `insert.json`, `update.json`, `delete.json`, `delete_many.json`, `update_status.json`, `upsert.json` and `upsert2.json`.

The registered class must implement the standard model methods described in [Models](models.md): `self.list(account, filters:)`, `self.errors(h)`, `self.find(h)`, `self.find2(h)` (for `upsert2`), `update(h, in_memory_only:, upsert_children:)`, `to_h`, and the `BlackStack::InsertUpdate` class methods (`insert`, `upsert`, etc.). The request/response details of these endpoints and the client stubs that consume them are documented in [API Stubs](api_stubs.md).

In `~/code1/slave/extensions/mass.subaccount/app.rb` the registration publishes the ConnectionSphere models:

```ruby
BlackStack::API.set_server(
    classes: {
        :lead => Mass::Lead,
        :company => Mass::Company,
        :tag => Mass::Tag,
        :job => Mass::Job,
        :outreach => Mass::Outreach,
        :enrichment => Mass::Enrichment,
        # ... 
    }
)
```

Registration happens when `app.rb` requires each extension `app.rb` (at boot, after the core generic routes are defined). Calling `set_server` again with the same key overwrites that entry.

### 3. Publishing Custom Endpoints

Custom endpoints are regular Sinatra routes declared in `extensions/<extension>/app.rb`. The route delegates to an ERB view stored under the extension and the view returns JSON with `return @return_message.to_json`.

#### 3.1 Authenticated Endpoint (`:api_key => true`)

```ruby
post '/api1.0/note/summary.json', :api_key => true do
    erb :'/extensions/mass.notes/views/api1.0/note/summary'
end
```

The `:api_key` condition:

1. parses the JSON request body into `@body`;
2. requires `api_key` (a GUID) and resolves `@account` from the `account` table;
3. sets `@return_message = {}` and `@return_message[:status] = 'success'`;
4. rejects non-`POST` requests with `{"status":"Pages with an `api_key` parameter are only available for POST requests.","value":""}`.

The view receives `@account` and `@body`, fills `@return_message[:result]` (or sets `@return_message[:status]` to an error on `rescue`), and returns the JSON string. The example above returns:

```json
{"status":"success","result":{"total":1,"names":["Published Note 1"]}}
```

Use the same key type (`Symbol`) for `:status` in the `rescue` branch to avoid duplicate `status` keys in the generated JSON.

#### 3.2 Super-User Endpoint (`:api_key => true, :su => true`)

```ruby
post '/api1.0/note/admin_stats.json', :api_key => true, :su => true do
    erb :'/extensions/mass.notes/views/api1.0/note/admin_stats'
end
```

```erb
<%
@return_message[:status] = 'success'
begin
    @return_message[:result] = {
        'is_sysowner' => @account.sysowner?,
        'total' => Mass::Note.count(nil),
    }
rescue => e
    @return_message[:status] = @body['backtrace'] ? e.to_console : e.message
end
return @return_message.to_json
%>
```

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"api_key":"4db9d88c-dee9-4b5a-8d36-134d38e9f763"}' \
  http://127.0.0.1:3001/api1.0/note/admin_stats.json
# => {"status":"success","result":{"is_sysowner":true,"total":1}}
```

The `:su` condition requires the body `api_key` to equal `SU_API_KEY`; otherwise it returns `{"status":"api_key of the super-user only is allowed for this access point.","value":""}`.

#### 3.3 Custom Endpoint Conventions

- Use `/api1.0/<resource>/<action>.json` paths that differ from the generic CRUD action names (see section 7).
- Return JSON through `@return_message` and `return @return_message.to_json`.
- Business errors are returned in the `status` field (typically HTTP 200); unhandled exceptions produce the Sinatra 500 response.
- Pass `"backtrace": true` in the request body to return `e.to_console` instead of `e.message` (the pattern used in the extensions).

### 4. Authentication, Scoping And Permissions

The core `app.rb` defines three route conditions used by published endpoints:

| Condition | Require | Body / behavior |
| --- | --- | --- |
| `:api_key` | `POST` + JSON body with GUID `api_key` | Looks up `@account = Account.where(api_key: ...).first`; initializes `@return_message[:status] = 'success'`. Rejects invalid/unknown keys and non-POST requests. |
| `:su` | Used after `:api_key` | Requires the body `api_key` to match `SU_API_KEY`. Used by `/api1.0/subaccount/*` and monitoring `/api2.0/*` endpoints. |
| `:api_track` | Any method, no `api_key` required | Parses body (tolerates invalid JSON), inserts an `api_call` row and updates it in the `after` filter. Does not initialize `@return_message`. |

Scoping rules in the generic model endpoints:

- Non-sysowner accounts: `insert`/`upsert`/`upsert2` force `desc['id_account'] = @account.id`; read/update/delete queries are filtered by `id_account = @account.id`.
- Sysowner accounts (`account.sysowner?` compares `api_key` with `SU_API_KEY`): `desc['id_account']` is required for writes; `page` requires `id_account` or `promiscuous: true`; `account_value` requires `id_account`; `get`/`update`/`delete` accept any account's id.
- `page` accepts `page` (default 1), `limit` (default 25), `filters` (hash), `order` (default `'id'`), `asc` (default `true`) and returns `{"status":"success","results":[...],"total":N}`.
- `count` returns the active row count for the account (or all accounts for a sysowner).

### 5. Webhooks And API Call Tracking

Use `:api_track => true` for public webhooks or feed endpoints that do not require an `api_key` and should be logged in `api_call`.

```ruby
post '/api1.0/hooks/note_touched.json', :api_track => true do
    erb :'/extensions/mass.notes/views/api1.0/hooks/note_touched'
end
```

```erb
<%
@return_message = {
    'status' => 'success',
    'result' => { 'received' => @body['note'], 'method' => request.request_method },
}
return @return_message.to_json
%>
```

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"note":"abc","event":"touched"}' \
  http://127.0.0.1:3001/api1.0/hooks/note_touched.json
# => {"status":"success","result":{"received":"abc","method":"POST"}}
```

Because `:api_track` does not initialize `@return_message`, the view must initialize it itself (the example above uses string keys consistently). Each tracked request inserts a row into `api_call` (table created by `sql/20250430.1.622.sql`) and the `after` filter updates `response_status`, `response_body` and `duration_ms`:

| Column | Example value |
| --- | --- |
| `endpoint_url` | `http://127.0.0.1:3001/api1.0/hooks/note_touched.json` |
| `http_method` | `POST` |
| `api_key` | `""` (empty for webhooks) |
| `request_body` | `{"note": "abc", "event": "touched"}` |
| `response_status` | `200` |
| `response_body` | `{"result": {"method": "POST", "received": "abc"}, "status": "success"}` |
| `duration_ms` | `13` (varies) |

If the request body contains a valid `api_key`, `api_track` resolves `id_account` for the row automatically; otherwise `id_account` is `NULL`. The `api_call` table must exist (apply the SQL migrations) before using `:api_track`.

### 6. Versioned APIs

The generic model endpoints live under `/api1.0`. Custom routes can be published under another version prefix, as the `monitoring` extension does with `/api2.0/node/*`, `/api2.0/node_alert/*` and `/api2.0/general_int_parameter/*`.

```ruby
post '/api2.0/note/ping.json', :api_key => true do
    erb :'/extensions/mass.notes/views/api2.0/note/ping'
end
```

```erb
<%
@return_message[:status] = 'success'
@return_message[:result] = { 'version' => '2.0' }
return @return_message.to_json
%>
```

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"api_key":"4db9d88c-dee9-4b5a-8d36-134d38e9f763"}' \
  http://127.0.0.1:3001/api2.0/note/ping.json
# => {"status":"success","result":{"version":"2.0"}}
```

Versioning is a path convention only: the core generic routes remain `/api1.0/:object/*`; extension routes can define `/api2.0/...` (or any other path) and reuse the same conditions (`:api_key`, `:su`, `:api_track`).

### 7. Route Ordering And Naming

My.SaaS defines the generic `/api1.0/:object/{page,count,get,get_many,errors,insert,update,delete,delete_many,update_status,upsert,upsert2}.json` routes in `app.rb` **before** requiring each extension `app.rb`. Sinatra dispatches the first matching route, so:

- custom endpoints must use paths that do not match a generic action, for example `/api1.0/note/summary.json`, `/api1.0/outreach/conversations.json` or `/api1.0/profile/get2.json`;
- a custom route such as `/api1.0/note/get.json` in an extension would be shadowed by the core generic route;
- registering a new object name with `BlackStack::API.set_server` automatically enables all generic endpoint paths for that object.

### 8. Technical Reference

1. **`BlackStack::API.set_server(classes: {})`** merges entries into the class variable `@@classes`; `BlackStack::API.classes` exposes the current map. It has no validation and no per-account scoping.
2. **Extension route loading:** `app.rb` requires `extensions/<extension>/main.rb`, `extensions/<extension>/lib/skeletons.rb`, then `extensions/<extension>/app.rb` (inside the boot `begin/rescue LoadError`), after core routes.
3. **Response envelope:** `:api_key` conditions initialize `@return_message = {}` and `@return_message[:status] = 'success'`; views return `@return_message.to_json`. On success the JSON has `status: "success"` plus `result`/`results`/`total` fields; on rescued business errors the `status` field carries the message.
4. **Current known issues (to be fixed):**
   - JSON responses from generic and custom API endpoints are sent with `Content-Type: text/html;charset=utf-8` because the views/routes never call `content_type :json` (verified with `curl -D -`). Clients parse the body as JSON regardless, but the header should be `application/json`.
   - The `:api_key` condition rejects every non-`POST` request, so `GET` routes declared with `:api_key => true` are unreachable (e.g. `get '/api1.0/ping.json', :api_key => true` in `app.rb` and `get '/api1.0/set_openai_api_key.json', :api_key => true` in `slave/extensions/mass.subaccount/app.rb:62`).
   - Generic endpoint bugs already tracked in issue #20 (`/api1.0/:object/errors.json` missing view, `get_many.erb` and `update_status.erb` syntax errors, `account_value.erb` non-sysowner error, duplicate JSON `status` keys from mixing symbol/string keys in `@return_message`).
5. **Testing:** exercise published models with `curl` or `mass-client` ([API Stubs](api_stubs.md)); for authenticated endpoints send the `api_key` in the JSON body with `POST`, and for tracked webhooks inspect the `api_call` row.
