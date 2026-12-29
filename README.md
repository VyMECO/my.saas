![GitHub issues](https://img.shields.io/github/issues/VyMECO/my.saas) ![GitHub](https://img.shields.io/github/license/VyMECO/my.saas) ![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/VyMECO/my.saas) ![GitHub last commit](https://img.shields.io/github/last-commit/VyMECO/my.saas)

```
  /\ "-./  \   /\ \_\ \   /\  ___\   /\  __ \   /\  __ \   /\  ___\
  \ \ \-./\ \  \ \____ \  \ \___  \  \ \  __ \  \ \  __ \  \ \___  \
   \ \_\ \ \_\  \/\_____\  \/\_____\  \ \_\ \_\  \ \_\ \_\  \/\_____\
    \/_/  \/_/   \/_____/   \/_____/   \/_/\/_/   \/_/\/_/   \/_____/
```

# MySaaS - The All-In-One SaaS Framework 

**TL;DR**
An open-source Ruby framework that accelerates SaaS development by unifying rapid app creation, automated deployment, and built-in monitoring.

## Abstract

**MySaaS** is an

- open-source, 
- extensible; and 
- scalable 

platform to develop your own Software as a Service (SaaS).

![Example of What Can You Create with My.SaaS](./docu/thumbnails/dashboard.png)

**MySaaS** provides extensions for:

- security and user management,
- invoicing and payments processing,
- affiliates tracking,
- transactional emails,
- software deployment, and
- infrastructure monitoring.

## Documentation

- [Installation](./docu/installation.md)
- [Configuration](./docu/configuration.md)
- [Sandbox Flag](./docu/sandbox-flag.md)
- [Data CleanUp](./docu/data-cleanup.md)
- [Extensibility](./docu/extensibility.md)
- [Funnel Setup](./docu/funnel-setup.md)
- [UI Components](./docu/ui-components.md)
- [Models](./docu/models.md)
- [API Publishing](./docu/api_publishing.md)
- [API Stubs](./docu/api_stubs.md)
- [User Preferences](./docu/user_preferences.md)
- Transactional Emails

_(pending to write documentation)_

- Users and Visitors Tracking - IP Geolocation
- Fake SignUps Detection
- User Storage
- Building an API
- Users Management
- Visitors Tracking
- Invoicing and Payments Processing
- Affiliates Tracking
- Content Management System
- Infrastructure Monitoring
- Building Extensions
- Distributed Processing
- White Labeling
- SSL Auto-Renew

## Local Quickstart (Tested)

The steps below were tested end-to-end on this machine (Ubuntu + Ruby 3.1.2 + PostgreSQL 14).

The commands below assume the repository is at `~/code1/my.saas`. If you cloned it somewhere else, replace `~/code1/my.saas` with your local path.

1. Install gems locally in the repository:

```bash
cd ~/code1/my.saas
bundle config set --local path 'vendor/bundle'
bundle install
```

2. Create a local runtime config:

```bash
cd ~/code1/my.saas
cp MySaaSFile config.rb
```

Then edit the active placeholders in `config.rb` for local DB usage (`!!postgres_url`, `!!postgres_port`, `!!postgres_database`, `!!postgres_username`, `!!postgres_password`), `!!session_secret`, and `!!su_api_key`. For the local quickstart, set `SU_API_KEY` to the seed super-user API key `4db9d88c-dee9-4b5a-8d36-134d38e9f763` so `SU_API_KEY` matches the seeded account. Edit the email placeholders only if you enable the transactional-email block.

3. Prepare local PostgreSQL database:

```bash
psql -d postgres -c "DO \$\$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname='pampa') THEN CREATE ROLE pampa LOGIN PASSWORD 'pampa'; END IF; END \$\$;"
dropdb --if-exists mysaas_demo
createdb mysaas_demo -O pampa
for f in $(ls sql/*.sql | sort); do PGPASSWORD=pampa psql -h 127.0.0.1 -U pampa -d mysaas_demo -v ON_ERROR_STOP=1 -f "$f"; done
```

4. Enable local sandbox mode (required for HTTP local sessions/cookies):

```bash
cd ~/code1/my.saas
touch .sandbox
```

5. Start the web app:

```bash
cd ~/code1/my.saas
export RUBYLIB=~/code1/my.saas
bundle exec ruby app.rb config=./config.rb port=3000
```

If port `3000` is already in use, pass another port (for example `port=3001`) and use that port in the URLs below.

6. Open:

- http://127.0.0.1:3000/login

Default bootstrap credentials from SQL seed:

- username: `su`
- password: `Testing123`

## Quick Health Checks

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000/login
```

Expected: `200`

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"api_key":"4db9d88c-dee9-4b5a-8d36-134d38e9f763"}' \
  http://127.0.0.1:3000/api1.0/ping.json
```

Expected: `{"status":"success","value":""}`
