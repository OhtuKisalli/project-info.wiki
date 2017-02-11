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
* error solved
* Database error:
```
>sudo docker-compose run web rails db:create
could not connect to server: No such file or directory
	Is the server running locally and accepting
	connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
Couldn't create database for {"adapter"=>"postgresql", "encoding"=>"unicode", "pool"=>5, "database"=>"myapp_development"}
rails aborted!
PG::ConnectionBad: could not connect to server: No such file or directory
	Is the server running locally and accepting
	connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:671:in `initialize'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:671:in `new'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:671:in `connect'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:217:in `initialize'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:37:in `new'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/postgresql_adapter.rb:37:in `postgresql_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:729:in `new_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:773:in `checkout_new_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:752:in `try_to_checkout_new_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:713:in `acquire_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:490:in `checkout'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:364:in `connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:883:in `retrieve_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_handling.rb:128:in `retrieve_connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/connection_handling.rb:91:in `connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/postgresql_database_tasks.rb:6:in `connection'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/postgresql_database_tasks.rb:15:in `create'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:109:in `create'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:129:in `block in create_current'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:292:in `block in each_current_configuration'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:291:in `each'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:291:in `each_current_configuration'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/tasks/database_tasks.rb:128:in `create_current'
/usr/local/bundle/gems/activerecord-5.0.1/lib/active_record/railties/databases.rake:27:in `block (2 levels) in <top (required)>'
/usr/local/bundle/gems/railties-5.0.1/lib/rails/commands/rake_proxy.rb:14:in `block in run_rake_task'
/usr/local/bundle/gems/railties-5.0.1/lib/rails/commands/rake_proxy.rb:11:in `run_rake_task'
/usr/local/bundle/gems/railties-5.0.1/lib/rails/commands/commands_tasks.rb:51:in `run_command!'
/usr/local/bundle/gems/railties-5.0.1/lib/rails/commands.rb:18:in `<top (required)>'
bin/rails:4:in `require'
bin/rails:4:in `<main>'
Tasks: TOP => db:create
(See full trace by running task with --trace)
juhapekm@dhcp-asv-114:~/Git_projects/OhtuProjekti/Docker$ 
>sudo docker-compose stop
Stopping docker_web_1 ... done
Stopping docker_db_1 ... done
juhapekm@dhcp-asv-114:~/Git_projects/OhtuProjekti/Docker$
```