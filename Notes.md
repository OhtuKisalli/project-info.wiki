### Configuring notes

* docker-compose.yml configured

```
version: '2'
services:
  db:
    environment:
      PGDATA: /data/postgres_db
    volumes:
      - /data/postgres_data/docker_ohturubypg:/data/postgres_db
    image: postgres:9.5
    restart: unless-stopped
  web:
    build: .
    command: rails s -p 3001 -b 0.0.0.0 Puma
    ports:
      - "3001:3000"
    depends_on:
      - db
    environment:
      RAILS_ENV: production
    restart: unless-stopped
```
* database.yml configured
```
development:
  adapter: postgresql
  encoding: unicode
  database: ohturubypg
  pool: 5
  username: postgres
  password:
  host: db

test:
  adapter: sqlite3
  database: db/test.sqlite3
  pool: 5
  timeout: 5000

production:
  adapter: postgresql
  encoding: unicode
  database: ohturubypg
  pool: 5
  username: postgres
  password:
  host: db
```
* /etc/host configured
```
>sudo nano hosts
juhapekm@dhcp-asv-114:/etc$ 
>cat hosts
127.0.0.1	localhost
127.0.1.1	dhcp-asv-114.helsinki.fi	dhcp-asv-114
127.0.0.1	db

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
* Error:
```
>sudo docker-compose up
Starting docker_db_1
Starting docker_web_1
Attaching to docker_db_1, docker_web_1
db_1   | LOG:  database system was shut down at 2017-02-11 08:09:00 UTC
db_1   | LOG:  MultiXact member wraparound protections are now enabled
db_1   | LOG:  database system is ready to accept connections
db_1   | LOG:  autovacuum launcher started
web_1  | => Booting Puma
web_1  | => Rails 5.0.1 application starting in production on http://0.0.0.0:3001
web_1  | => Run `rails server -h` for more startup options
web_1  | Puma starting in single mode...
web_1  | * Version 3.7.0 (ruby 2.3.3-p222), codename: Snowy Sagebrush
web_1  | * Min threads: 5, max threads: 5
web_1  | * Environment: production
web_1  | * Listening on tcp://0.0.0.0:3000
web_1  | Use Ctrl-C to stop
web_1  | 2017-02-11 08:10:00 +0000: Rack app error handling request { GET / }
web_1  | #<RuntimeError: Missing `secret_key_base` for 'production' environment, set this value in `config/secrets.yml`>
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:513:in `validate_secret_key_config!'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:246:in `env_config'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:693:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:521:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:521:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/configuration.rb:226:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:578:in `handle_request'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:415:in `process_client'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:275:in `block in run'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/thread_pool.rb:120:in `block in spawn_thread'
web_1  | 2017-02-11 08:10:00 +0000: Rack app error handling request { GET /favicon.ico }
web_1  | #<RuntimeError: Missing `secret_key_base` for 'production' environment, set this value in `config/secrets.yml`>
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:513:in `validate_secret_key_config!'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:246:in `env_config'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:693:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:521:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:521:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/configuration.rb:226:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:578:in `handle_request'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:415:in `process_client'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:275:in `block in run'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/thread_pool.rb:120:in `block in spawn_thread'
web_1  | 2017-02-11 08:10:29 +0000: Rack app error handling request { GET / }
web_1  | #<RuntimeError: Missing `secret_key_base` for 'production' environment, set this value in `config/secrets.yml`>
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:513:in `validate_secret_key_config!'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:246:in `env_config'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:693:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:521:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:521:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/configuration.rb:226:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:578:in `handle_request'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:415:in `process_client'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:275:in `block in run'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/thread_pool.rb:120:in `block in spawn_thread'
web_1  | 2017-02-11 08:10:29 +0000: Rack app error handling request { GET /favicon.ico }
web_1  | #<RuntimeError: Missing `secret_key_base` for 'production' environment, set this value in `config/secrets.yml`>
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:513:in `validate_secret_key_config!'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:246:in `env_config'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:693:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/application.rb:521:in `build_request'
web_1  | /usr/local/bundle/gems/railties-5.0.1/lib/rails/engine.rb:521:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/configuration.rb:226:in `call'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:578:in `handle_request'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:415:in `process_client'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/server.rb:275:in `block in run'
web_1  | /usr/local/bundle/gems/puma-3.7.0/lib/puma/thread_pool.rb:120:in `block in spawn_thread'
```
* Reading from http://stackoverflow.com/questions/23180650/how-to-solve-error-missing-secret-key-base-for-production-environment-rai
* `bundle install`
* `RAILS_ENV=production rake secret`
* Got: `6e3a4197e2f6912184635f96da9e6862dcc298304b79fb0fffe25d2a9d8b504ec9cf73d1dfcecec230cc3afa6d424bc4cbc238fe9f0f38224b301663a5555dbc`
* 