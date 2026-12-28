## User Preferences

My.SaaS stores per-user preferences in the `preference` table through `BlackStack::MySaaS::Preference` and exposes them with `BlackStack::MySaaS::User#preference` (and the keyword wrapper `User#pref`). Preferences are typed values (string, integer, float or boolean) scoped to a single user, created automatically on first access, and used for UI layout state, filters, pagination, sorting, selections and service selection. A client-side helper layer (`PREFERENCE_MODE` in the header templates) can mirror layout preferences into `sessionStorage` or persist them through the `/ajax/*preference*.json` endpoints.

- [1. Quick Start](#1-quick-start)
- [2. Preference Model And Table](#2-preference-model-and-table)
- [3. Reading And Writing Preferences](#3-reading-and-writing-preferences)
- [4. Data Types And Coercion](#4-data-types-and-coercion)
- [5. Validation And Errors](#5-validation-and-errors)
- [6. Patterns Used By My.SaaS](#6-patterns-used-by-mysaas)
- [7. AJAX Preference Endpoints](#7-ajax-preference-endpoints)
- [8. Client-Side `PREFERENCE_MODE`](#8-client-side-preference_mode)
- [9. Technical Reference](#9-technical-reference)

### 1. Quick Start

In authenticated My.SaaS views/controllers, the current user is `@login.user`; anywhere else you can load a `BlackStack::MySaaS::User` directly. The examples below assume a variable `user` referencing a `BlackStack::MySaaS::User`:

```ruby
puts user.preference('theme', 'light')
# => light

puts user.preference('theme', 'light', 'dark')
# => dark

puts user.preference('theme', 'light')
# => dark

puts user.pref(name: 'theme', default: 'light', value: 'blue')
# => blue
```

The first call creates the preference with the default value (`'light'`) and the type inferred from it (`String`). Passing a third argument (`x`) updates and persists the value. Passing `nil` as the third argument only reads it. The keyword wrapper `pref(name:, default:, value: nil)` calls `preference(name, default, value)`.

### 2. Preference Model And Table

DDL in `sql/0.schema.ddl.1.sql`:

```sql
CREATE TABLE IF NOT EXISTS public.preference (
	id uuid NOT NULL,
	id_user uuid NOT NULL,
	create_time timestamp NOT NULL,
	"name" varchar(500) NOT NULL,
	"type" int8 NOT NULL,
	value_string varchar(8000) NULL,
	value_int int8 NULL,
	value_float float8 NULL,
	value_bool bool NULL,
	CONSTRAINT "primary_preference" PRIMARY KEY (id),
	CONSTRAINT fk_id_user_ref_user FOREIGN KEY (id_user) REFERENCES public."user"(id)
);
```

`BlackStack::MySaaS::Preference` is a `Sequel::Model(:preference)` with `many_to_one :user` (key `id_user`); `BlackStack::MySaaS::User` has `one_to_many :preferences` (key `id_user`). The table also has an empty `preference_history` table in the schema (not written by the current model).

Type constants, `type_of` and `type_name`:

```ruby
p BlackStack::MySaaS::Preference::TYPE_STRING
# => 1
p BlackStack::MySaaS::Preference::TYPE_INT
# => 2
p BlackStack::MySaaS::Preference::TYPE_FLOAT
# => 3
p BlackStack::MySaaS::Preference::TYPE_BOOL
# => 4

p BlackStack::MySaaS::Preference.type_of('light')
# => 1
p BlackStack::MySaaS::Preference.type_of(25)
# => 2
p BlackStack::MySaaS::Preference.type_of(1.5)
# => 3
p BlackStack::MySaaS::Preference.type_of(true)
# => 4
p BlackStack::MySaaS::Preference.type_of(nil)
# => nil
p BlackStack::MySaaS::Preference.type_of(:sym)
# => nil

p BlackStack::MySaaS::Preference.type_name(BlackStack::MySaaS::Preference::TYPE_STRING)
# => "String"
p BlackStack::MySaaS::Preference.type_name(BlackStack::MySaaS::Preference::TYPE_INT)
# => "Integer"
p BlackStack::MySaaS::Preference.type_name(BlackStack::MySaaS::Preference::TYPE_FLOAT)
# => "Float"
p BlackStack::MySaaS::Preference.type_name(BlackStack::MySaaS::Preference::TYPE_BOOL)
# => "Boolean"
p BlackStack::MySaaS::Preference.type_name(99)
# => "Unknown"
```

### 3. Reading And Writing Preferences

`User#preference(name, default, x=nil)`:

1. Infers `type` from `default` using `Preference.type_of(default)`. If the default is not a `String`, `Integer`, `Float`, `true` or `false`, it raises before touching the database.
2. Looks up `Preference` by `name` and `id_user = self.id`.
3. If it does not exist, creates it with a new GUID, `create_time = now`, the inferred `type` and the default value.
4. Validates that the stored record has the same `type` as the default (otherwise raises).
5. If `x` is not `nil`, calls `set_value(x)` and saves the record.
6. Returns `get_value` (the stored typed value).

Reads and writes are scoped by `id_user`; each user has independent preference values for the same name. A read without an existing record still performs a write (it creates the default), so using stable names and typed defaults is important.

Namespaced names are widely used to avoid collisions between screens (for example `profiles.q`, `settings.users.pagination.page`, `dashboard.pagination.page`):

```ruby
puts user.preference('profiles.q', '', 'john')
# => john
puts user.preference('profiles.q', '')
# => john
puts user.preference('dashboard.pagination.page', 1, '2')
# => 2
puts user.preference('dashboard.pagination.page', 1)
# => 2
```

Passing `nil` as `x` keeps the stored value, which is useful for views that only sometimes receive a query parameter. Passing an empty string updates a string preference to `""` (a common way to reset a filter).

### 4. Data Types And Coercion

Strings:

```ruby
p user.preference('theme', 'light')
# => "light"
p user.preference('theme', 'light', 'dark')
# => "dark"
p user.preference('theme', 'light', nil)
# => "dark"
p user.preference('theme', 'light', '')
# => ""
```

Integers (values such as `'50'` from HTTP params are converted with `to_i`; `0` is persisted because only `nil` skips the update):

```ruby
puts user.preference('page.size', 25)
# => 25
puts user.preference('page.size', 25, '50')
# => 50
puts user.preference('page.size', 25, 0)
# => 0
```

Floats (`to_f`; an integer passed as `x` is stored as a float):

```ruby
puts user.preference('zoom', 1.0)
# => 1.0
puts user.preference('zoom', 1.0, '2.5')
# => 2.5
puts user.preference('zoom', 1.0, 3)
# => 3.0
```

Booleans (`set_value` treats the strings `'true'`, `'yes'` and `'on'` as `true`; any other value is stored as `false`):

```ruby
puts user.preference('notify', true)
# => true
puts user.preference('notify', true, false)
# => false
puts user.preference('notify', true, 'yes')
# => true
puts user.preference('notify', true, 'on')
# => true
puts user.preference('notify', true, '1')
# => false
puts user.preference('notify', true, 'false')
# => false
```

`Preference#set_value(x)` writes to the column matching the stored type (`value_string`, `value_int`, `value_float` or `value_bool`); `Preference#get_value` returns that column. Note that `'1'`/`'0'` are not treated as booleans by `set_value`; use actual booleans or `'true'`/`'false'` (or `'yes'`/`'no'`).

### 5. Validation And Errors

An unsupported default value type raises before any record is created:

```ruby
[nil, ['a'], :sym].each do |bad|
    begin
        user.preference('bad', bad)
    rescue => e
        puts "#{bad.inspect}: #{e.message}"
    end
end
```

```
nil: Invalid default value for preference. Expected String, Integer, Float, or Boolean.
["a"]: Invalid default value for preference. Expected String, Integer, Float, or Boolean.
:sym: Invalid default value for preference. Expected String, Integer, Float, or Boolean.
```

The stored type is fixed on creation. Calling the same name with a default of another type raises:

```ruby
begin
    user.preference('theme', 1)
rescue => e
    puts e.message
end
# => Invalid default value for preference. Expected String.
```

Use the same default type everywhere you access a preference name (for example always `1` for page numbers, never `'1'`).

### 6. Patterns Used By My.SaaS

| Use case | Example call | Notes |
| --- | --- | --- |
| Current service | `@login.user.preference('service', SERVICE_NAME.to_s, params[:service])` | In authenticated `before` filter; remembers the selected service. |
| Dark mode / layout | `@login.user.preference('dark', 'no', params[:dark])` | In `views/templates/header.erb`; values `'yes'`/`'no'`; also `#{path}_tab`, `#{path}_pool1..3`. |
| Search/filter | `@login.user.preference('settings.users.filter.name', '', params[:name])` | Store text query from `params`; pass `nil` when unchanged. |
| Pagination | `@login.user.preference('settings.users.pagination.page', 1, params[:number].nil? ? nil : params[:number].to_i)` | Convert params to the same type as the default before passing `x`. |
| Page size | `@login.user.preference('settings.users.pagination.size', 25, params[:size].nil? ? nil : params[:size].to_i)` | Integer preference. |
| Sorting | `@login.user.preference('settings.users.order.column', 'name', params[:column])` / `'settings.users.order.direction', 'asc', params[:direction]` | String preferences. |
| Selected rows | `@login.user.preference('monitoring.users.selected_ids', '', nil)` | Reads without updating when `x` is `nil`; another filter/view can update it. |
| Reset filter | `@login.user.preference('content.seminar.new.name', '', '')` | Writing `''` resets a string preference. |
| Write-only marker | `@login.user.preference('real_user', true, true)` | Passing a literal value persists the flag on each request. |

A filter/pagination example with a `params` hash:

```ruby
params = {'q' => 'acme', 'number' => '2'}
q = user.preference('dashboard.q', '', params['q'].nil? ? nil : params['q'].to_s)
page_number = user.preference('dashboard.pagination.page', 1, params['number'].nil? ? nil : params['number'].to_i)
puts q
# => acme
puts page_number
# => 2
puts user.preference('dashboard.pagination.page', 1, nil)
# => 2
```

Recommended naming: `screen.section.field` (for example `profiles.q`, `leasing.transactions.type`, `content.section.edit.name`), keeping each screen's keys independent.

### 7. AJAX Preference Endpoints

The authenticated AJAX endpoints (`:auth => true`, session cookie, POST JSON body) call `@login.user.preference`:

| Endpoint | Body | Response / limits |
| --- | --- | --- |
| `POST /ajax/set_preference.json` | `name` (String), `default` (non-nil), `value` (non-nil, same type as default; booleans can be `true`/`false`) | `{"status":"success"}` or error message in `status`. |
| `POST /ajax/get_preference.json` | `name` (String), `default` (non-nil) | `{"status":"success","value":<typed value>}`. |
| `POST /ajax/set_many_preference.json` | `preferences`: array (max 25) of `{name, default, value}` | Sets all; validates each hash and type. |
| `POST /ajax/get_many_preference.json` | `preferences`: array (max 25) of `{name, default}` | `{"status":"success","values":{"name":value,...}}`. |

Example session and calls:

```bash
curl -s -c /tmp/pref.cookies -X POST -d 'email=su&password=Testing123' \
  http://127.0.0.1:3001/login

curl -s -b /tmp/pref.cookies -X POST -H 'Content-Type: application/json' \
  -d '{"name":"ajax.theme","default":"light","value":"dark"}' \
  http://127.0.0.1:3001/ajax/set_preference.json
# => {"status":"success"}

curl -s -b /tmp/pref.cookies -X POST -H 'Content-Type: application/json' \
  -d '{"name":"ajax.theme","default":"light"}' \
  http://127.0.0.1:3001/ajax/get_preference.json
# => {"status":"success","value":"dark"}

curl -s -b /tmp/pref.cookies -X POST -H 'Content-Type: application/json' \
  -d '{"preferences":[{"name":"ajax.a","default":"","value":"A"},{"name":"ajax.b","default":0,"value":5}]}' \
  http://127.0.0.1:3001/ajax/set_many_preference.json
# => {"status":"success"}

curl -s -b /tmp/pref.cookies -X POST -H 'Content-Type: application/json' \
  -d '{"preferences":[{"name":"ajax.a","default":""},{"name":"ajax.b","default":0},{"name":"ajax.missing","default":true}]}' \
  http://127.0.0.1:3001/ajax/get_many_preference.json
# => {"status":"success","values":{"ajax.a":"A","ajax.b":5,"ajax.missing":true}}
```

Integer, float and boolean preferences work through the same endpoints, for example `{"name":"ajax.count","default":10,"value":42}` returns `42`, and `{"name":"ajax.flag","default":false,"value":true}` returns `true`. `get_preference`/`get_many_preference` create missing preferences using `default` when read.

### 8. Client-Side `PREFERENCE_MODE`

`MySaaSFile` defines `PREFERENCE_MODE` (default `:session`). The header templates render it as `window.PREFERENCE_MODE` and implement `setPreference`/`getPreference`/`getManyPreferences`/`setManyPreferences`:

| Mode | Behavior |
| --- | --- |
| `:nothing` | No persistence; `getPreference` returns the default and `setPreference` resolves without saving. |
| `:session` | Persists in browser `sessionStorage` under `preference_<name>` as JSON `{value}`. |
| `:database` | Calls the AJAX endpoints from section 7 (`/ajax/set_preference.json`, `/ajax/get_preference.json`, `/ajax/set_many_preference.json`, `/ajax/get_many_preference.json`). |

The header also uses server-side preferences for layout (`dark`, `#{path}_tab`, `#{path}_pool1..3`) and defines JS helpers such as `setDarkMode`, `chooseTab`, `openPanel` and `closePanel` that call `setPreference`.

### 9. Technical Reference

1. **Lookup:** `User#preference` queries `Preference.where(name: name, id_user: self.id).first`; it is per-user, not per-account.
2. **Creation:** a missing record is inserted on read with the default value and type; subsequent reads return the stored value regardless of default changes (unless the type changed, which raises).
3. **Type rules:** String → `value_string`, Integer → `value_int`, Float → `value_float`, Boolean → `value_bool`. Coercion uses `to_s`, `to_i`, `to_f`, and for booleans `x.to_s.downcase` in `['true','yes','on']`.
4. **`x = nil`:** skips `set_value`/save and returns the current value. `false`, `0`, `0.0` and `''` are not `nil`, so they do update the preference.
5. **`pref` alias:** `pref(name:, default:, value: nil)` is a keyword-argument wrapper around `preference`.
6. **Persistence:** each update calls `p.save`; there is no in-memory cache between calls.
7. **Known issues:**
   - The AJAX preference views (`get_preference.erb`, `set_preference.erb`, `get_many_preference.erb`, `set_many_preference.erb`) initialize `return_message['status'] = 'success'` but set `return_message[:status]` in `rescue`, producing duplicate JSON `status` keys on errors (e.g. `{"status":"success","status":"value and default must be of the same type"}`).
   - These AJAX endpoints respond with `Content-Type: text/html;charset=utf-8` instead of `application/json`.
   - `views/templates/header.erb` and `views/templates.classic/header.erb` contain leftover debug `console.log` statements (for example `console.log("HOLA-1-a")`) in the preference JS.
   - The `preference_history` table exists in the schema but is not populated by the current `Preference` model.
