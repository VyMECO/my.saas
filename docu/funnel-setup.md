## Funnel Setup

`BlackStack::Funnel` defines the user journey (funnel) URLs of a My.SaaS application and configures its Google Analytics and reCAPTCHA v2 settings.

- [1. Quick Start](#1-quick-start)
- [2. Funnel URL Options](#2-funnel-url-options)
- [3. Login-Aware URLs](#3-login-aware-urls)
- [4. Multiple Funnels](#4-multiple-funnels)
- [5. Google Analytics](#5-google-analytics)
- [6. reCAPTCHA v2](#6-recaptcha-v2)
- [7. Integration With My.SaaS](#7-integration-with-mysaas)
- [8. Technical Reference](#8-technical-reference)

### 1. Quick Start

Add the funnel configuration to your `MySaaSFile` (or another initializer loaded at boot):

```ruby
BlackStack::Funnel.set({
    :ga => nil,
    :recaptcha2_site_key => nil,
    :recaptcha2_secret_key => nil,
})

BlackStack::Funnel.add({
    :name => 'funnels.main',
    :url_landing => Proc.new do |login, *args|
        '/login'
    end,
    :url_root => Proc.new do |login, *args|
        '/welcome'
    end,
    :url_plans => Proc.new do |login, *args|
        '/plans'
    end,
    :url_after_signup => Proc.new do |login, *args|
        BlackStack::Funnel.url_plans(login, 'funnels.main')
    end,
    :url_after_login => Proc.new do |login, *args|
        BlackStack::Funnel.url_root(login, 'funnels.main')
    end,
    :url_to_go_free => Proc.new do |login, *args|
        '/welcome'
    end,
})

puts BlackStack::Funnel.url_landing(nil, 'funnels.main')
# => /login
puts BlackStack::Funnel.url_root(nil, 'funnels.main')
# => /welcome
puts BlackStack::Funnel.url_plans(nil, 'funnels.main')
# => /plans
puts BlackStack::Funnel.url_after_signup(nil, 'funnels.main')
# => /plans
puts BlackStack::Funnel.url_after_login(nil, 'funnels.main')
# => /welcome
puts BlackStack::Funnel.url_to_go_free(nil, 'funnels.main')
# => /welcome
```

The funnel name is a plain string (`'funnels.main'`) and every URL helper receives the `login` argument first.

### 2. Funnel URL Options

Every funnel descriptor passed to `BlackStack::Funnel.add` must define these keys:

| Key | Purpose |
| --- | --- |
| `:name` | Funnel identifier used by the URL helpers and by My.SaaS (`'funnels.main'`). |
| `:url_landing` | Screen used when there is no authenticated session (storefront/landing page). |
| `:url_root` | Home screen used when the user is logged in. |
| `:url_plans` | Plans/pricing screen. |
| `:url_after_signup` | Destination after a successful sign-up. |
| `:url_after_login` | Destination after a successful login. |
| `:url_to_go_free` | Destination when the user chooses the free plan. |

Each URL value is a `Proc` that receives `login` and returns a URL path as a string. Use `Proc.new do |login, *args| ... end` so extra arguments can be added in the future.

### 3. Login-Aware URLs

The `login` argument is `nil` when there is no active session, and a login object after authentication. This lets a URL depend on the current user:

```ruby
Login = Struct.new(:email)

BlackStack::Funnel.add({
    :name => 'funnels.main',
    :url_landing => Proc.new do |login, *args|
        '/'
    end,
    :url_root => Proc.new do |login, *args|
        login.nil? ? '/login' : '/app'
    end,
    :url_plans => Proc.new do |login, *args|
        login.nil? ? '/plans' : '/app/billing'
    end,
    :url_after_signup => Proc.new do |login, *args|
        '/app/onboarding'
    end,
    :url_after_login => Proc.new do |login, *args|
        BlackStack::Funnel.url_root(login, 'funnels.main')
    end,
    :url_to_go_free => Proc.new do |login, *args|
        '/app'
    end,
})

user = Login.new('user@example.com')

puts BlackStack::Funnel.url_root(nil, 'funnels.main')
# => /login
puts BlackStack::Funnel.url_root(user, 'funnels.main')
# => /app
puts BlackStack::Funnel.url_after_login(user, 'funnels.main')
# => /app
```

### 4. Multiple Funnels

You can register more than one funnel and select it by name in every call:

```ruby
BlackStack::Funnel.add({
    :name => 'funnels.main',
    :url_landing => Proc.new { |login, *args| '/login' },
    :url_root => Proc.new { |login, *args| '/welcome' },
    :url_plans => Proc.new { |login, *args| '/plans' },
    :url_after_signup => Proc.new { |login, *args| '/welcome' },
    :url_after_login => Proc.new { |login, *args| '/welcome' },
    :url_to_go_free => Proc.new { |login, *args| '/welcome' },
})

BlackStack::Funnel.add({
    :name => 'funnels.partner',
    :url_landing => Proc.new { |login, *args| '/partner' },
    :url_root => Proc.new { |login, *args| '/partner/app' },
    :url_plans => Proc.new { |login, *args| '/partner/plans' },
    :url_after_signup => Proc.new { |login, *args| '/partner/onboarding' },
    :url_after_login => Proc.new { |login, *args| '/partner/app' },
    :url_to_go_free => Proc.new { |login, *args| '/partner/free' },
})

puts BlackStack::Funnel.url_landing(nil, 'funnels.main')
# => /login
puts BlackStack::Funnel.url_landing(nil, 'funnels.partner')
# => /partner
puts BlackStack::Funnel.url_after_signup(nil, 'funnels.partner')
# => /partner/onboarding
```

### 5. Google Analytics

Use `BlackStack::Funnel.set` with the Google Analytics measurement ID in `:ga`. The layouts `views/templates/head.public.erb` and `views/templates.classic/head.public.erb` render `BlackStack::Funnel.ga_head_code` inside `<head>`.

```ruby
BlackStack::Funnel.set({
    :ga => 'G-TEST123456',
    :recaptcha2_site_key => nil,
    :recaptcha2_secret_key => nil,
})

puts BlackStack::Funnel.ga_head_code
```

```
<!-- Google tag (gtag.js) -->
      <script async src="https://www.googletagmanager.com/gtag/js?id=G-TEST123456"></script>
      <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());

        gtag('config', 'G-L6ZL9C2LRH');
      </script>
```

With `:ga => nil`, the helper returns an HTML comment instead of the script:

```ruby
BlackStack::Funnel.set({
    :ga => nil,
    :recaptcha2_site_key => nil,
    :recaptcha2_secret_key => nil,
})

puts BlackStack::Funnel.ga_head_code
# => <!-- NO GA CONFIGURED -->
```

> **Known issue:** in the current `ga_head_code` implementation, `:ga` is interpolated only in the `gtag/js?id=...` script URL; the `gtag('config', '...')` line still contains the hardcoded measurement ID `G-L6ZL9C2LRH`. Until this is fixed, configuring a different `:ga` value does not change that line.

### 6. reCAPTCHA v2

Set both reCAPTCHA v2 keys with `BlackStack::Funnel.set`:

```ruby
BlackStack::Funnel.set({
    :ga => nil,
    :recaptcha2_site_key => '6LcEXAMPLEsitekey',
    :recaptcha2_secret_key => '6LcEXAMPLEsecretkey',
})

puts BlackStack::Funnel.recaptcha2_site_key
# => 6LcEXAMPLEsitekey
puts BlackStack::Funnel.recaptcha2_secret_key
# => 6LcEXAMPLEsecretkey
```

When `:recaptcha2_site_key` is present, the `signup` and `recover` views render the reCAPTCHA widget and keep the submit button disabled until the callback runs. The signup filter requires a non-empty `recaptcha_response` when the key is configured and the application is not in sandbox mode; the recover filter requires it whenever the key is configured. In the core, `:recaptcha2_secret_key` is exposed through `BlackStack::Funnel.recaptcha2_secret_key` for custom server-side validation or extensions.

`set` replaces all three settings each time it is called; a key omitted from the hash is reset to `nil`:

```ruby
BlackStack::Funnel.set({
    :ga => 'G-TEST123456',
    :recaptcha2_site_key => '6LcEXAMPLEsitekey',
    :recaptcha2_secret_key => '6LcEXAMPLEsecretkey',
})

BlackStack::Funnel.set({ :ga => 'G-TEST123456' })

puts BlackStack::Funnel.recaptcha2_site_key.inspect
# => nil
puts BlackStack::Funnel.recaptcha2_secret_key.inspect
# => nil
```

### 7. Integration With My.SaaS

My.SaaS consumes the `funnels.main` funnel in these places:

| Moment | Helper called |
| --- | --- |
| `GET /` with no session | `url_landing(login, 'funnels.main')` |
| `GET /` with an active session | `url_root(login, 'funnels.main')` |
| Successful `POST /login` | `url_after_login(login, 'funnels.main')` |
| Successful `POST /signup` | `url_after_signup(login, 'funnels.main')` |
| Public and classic layouts | `ga_head_code` |
| Signup and recover screens | `recaptcha2_site_key` |

`url_plans` and `url_to_go_free` are available to funnel procs, extensions, and custom screens (for example, to chain `url_after_signup` to `url_plans`). The login and signup filters honor a `session['redirect_on_success']` value before falling back to the funnel URL.

> **Known issue:** in the current `views/filter_signup.erb`, `redirect_on_success` is initialized with `url_root` when `redirect_on_error` is empty, so `url_after_signup` may be bypassed after sign-up if `url_after_signup` differs from `url_root`.

### 8. Technical Reference

`BlackStack::Funnel` is defined in `models/stub/funnels/funnel.rb` and loaded by `lib/stubs.rb`.

| Method | Behavior |
| --- | --- |
| `BlackStack::Funnel.set(h)` | Sets `:ga`, `:recaptcha2_site_key`, and `:recaptcha2_secret_key` from the hash (`nil` when omitted). |
| `BlackStack::Funnel.recaptcha2_site_key` | Returns the configured site key. |
| `BlackStack::Funnel.recaptcha2_secret_key` | Returns the configured secret key. |
| `BlackStack::Funnel.ga_head_code` | Returns `"<!-- NO GA CONFIGURED -->"` when `:ga` is `nil`; otherwise returns the gtag HTML snippet. |
| `BlackStack::Funnel.add(h)` | Appends the funnel descriptor to the in-memory funnel list; it does not validate the descriptor. |
| `BlackStack::Funnel.url_landing(login, name)` | Calls the `:url_landing` proc of the first funnel named `name`. |
| `BlackStack::Funnel.url_root(login, name)` | Calls the `:url_root` proc. |
| `BlackStack::Funnel.url_plans(login, name)` | Calls the `:url_plans` proc. |
| `BlackStack::Funnel.url_after_signup(login, name)` | Calls the `:url_after_signup` proc. |
| `BlackStack::Funnel.url_after_login(login, name)` | Calls the `:url_after_login` proc. |
| `BlackStack::Funnel.url_to_go_free(login, name)` | Calls the `:url_to_go_free` proc. |

Notes:

1. URL helpers look up the funnel with `find` on the exact string `name`; if no funnel matches, a `NoMethodError` is raised (the internal `find` result is `nil`).
2. If two funnels share the same `:name`, the first one added wins.
3. URL procs are called with a single argument (`login`). Use `Proc.new { |login, *args| ... }`. A lambda with two required parameters raises `ArgumentError`.
4. `BlackStack::Funnel` keeps settings in class variables; it has no persistence and must be configured on every process boot.
