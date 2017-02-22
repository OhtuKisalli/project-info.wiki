# Docker-compose
## Multi-container docker setup
Following this tutorial [https://docs.docker.com/compose/rails/](https://docs.docker.com/compose/rails/)  
Tested on Ubuntu Ubuntu 14.04.5 LTS  
Refer to original tutorial for more information.
[https://prakhar.me/docker-curriculum/](https://prakhar.me/docker-curriculum/)

## Steps

### Composer and project folder
* [Install composer](https://docs.docker.com/compose/install/)
* Make a folder for your app
  * `mkdir ror-docker-tutorial`, `cd ror-docker-tutorial`

### Create 4 files and build the project:
* `nano Dockerfile`
* add following:
```
FROM ruby:2.3.3
RUN apt-get update -qq && apt-get install -y build-essential libpq-dev nodejs
RUN mkdir /myapp
WORKDIR /myapp
ADD Gemfile /myapp/Gemfile
ADD Gemfile.lock /myapp/Gemfile.lock
RUN bundle install
ADD . /myapp
```
  * `nano Gemfile`
  * add following:
  ```
source 'https://rubygems.org'
gem 'rails', '5.0.0.1'
```
  * `touch Gemfile.lock`
  * `nano docker-composer.yml`
  * add following:
 
```
version: '2'
services:
  db:
    image: postgres
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    volumes:
      - .:/myapp
    ports:
      - "3000:3000"
    depends_on:
      - db
```

### Build the project

* `sudo docker-compose run web rails new . --force --database=postgresql --skip-bundle`
* `sudo chown -R $USER:$USER .` 
  * `$USER` is your ubuntu username
* `sudo docker-compose build`

### Connect the database

* Replace the contents of `config/database.yml` with:
```
development: &default
  adapter: postgresql
  encoding: unicode
  database: myapp_development
  pool: 5
  username: postgres
  password:
  host: db

test:
  <<: *default
  database: myapp_test
```
* boot up the app with `sudo docker-compose up`
* open an another terminal window and run:
* `docker-compose run web rake db:create`
* Now you should see a 'hello world' on (http://localhost:3000/)[http://localhost:3000/]

### Stop and restart

* Stop the application
  * `sudo docker-compose stop`
* What containers do we have?
  * `sudo docker ps -a`
  * might look something like this:
  ```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                     PORTS               NAMES
b05e419f5253        docker_web          "rails db:create"        7 minutes ago       Exited (0) 7 minutes ago                       docker_web_run_2
9a66818b49fb        docker_web          "bundle exec rails..."   8 minutes ago       Exited (0) 2 seconds ago                       docker_web_1
dce2bb6bb2ea        postgres            "/docker-entrypoin..."   37 hours ago        Exited (0) 2 seconds ago                       docker_db_1
```
* Remove other container expect the one's you just stopped
  * `sudo docker rm b05e41`
* Start the app in _detached mode_ (run in the baackround)
  * `sudo docker-compose up -d`
* Now try
  * `sudo docker ps -a` and
  * `sudo docker-compose ps`
* For more compose commands visit:
  * [https://docs.docker.com/compose/reference/](https://docs.docker.com/compose/reference/)

### Advanced

* Compose has created some networks, take a look
  * `sudo docker network ls`
