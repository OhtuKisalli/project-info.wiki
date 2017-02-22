Alkutilanteen docker-compose.yml

```
version: '2'
services:
  db:
    image: postgres:9.6
    ports:
      - "5432"
    environment:
      PGDATA: /data/postgres_db
    volumes:
      - /data/postgres_data:/data/postgres_db
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    volumes:
      - .:/dockerbeerapp
    ports:
      - "3000:3000"
    depends_on:
      - db
```

We'll divide this into 4 files:
  1. Basefile: `docker-compose.yml`
  2. Development-environment settings: `docker-compose.override.yml`
  3. Staging-environment settings: `docker-compose.staging.yml`
  4. Production-environment settings: `docker-compose.prod.yml`

**1. Basefile:**
```
#docker-compose.yml
version: '2'
services:
  db:
    image: postgres:9.6
    ports:
      - "5432"
    environment:
      PGDATA: /data/postgres_db
    volumes:
      - /data/postgres_data:/data/postgres_db
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    depends_on:
      - db
```

**2. Development settings:**
```
#docker-compose.override.yml
version: '2'
services:
  web:
    volumes:
      - .:/dockerbeerapp
    ports:
      - "5555:3000"
```

Explanation:
* `volumes`
  * sync host's folder `.` and container's `/dockerbeerapp`
* `ports`
  * forward host's port `5555` to container's port `3333`
  * application viewable on developer browser at [localhost:5555](http://localhost:5555/)

Running with these settings:
```
docker-compose up
```

> These are now the default settings to allow easy local developing. Docker will read `docker-compose.yml` and `docker-compose.override.yml` by default.

**3. Staging settings:**
```
#docker-compose.staging.yml
version: '2'
services:
  web:
    ports:
      - "4444:3000"
```

Explanation:
* no `volumes`
  * &rarr; source code not editable via host's localfiles
* `ports`
  * forward host's port `4444` to container's port `3333`
  * Note that port `4444` needs to be opened from host machine to allow internet access 

Running with these settings:
```
docker-compose -f docker-compose.yml -f docker-compose.staging.yml up -d
```

Explanation:
* `-f` option tells docker-compose to use specific configuration files
* all configuration files must be stated in correct order
* `docker-compose.override.yml` won't take effect because it's not stated
* `-d` will start the containers in _detached mode_

**4. Production settings:**
```
#docker-compose.production.yml
version: '2'
services:
  web:
    ports:
      - "2000:3000"
```

Explanation:
* no `volumes`
  * &rarr; source code not editable via host's localfiles
* `ports`
  * forward host's port `2000` to container's port `3333`
  * * Note that port `2000` needs to be opened from host machine to allow internet access 

Running with these settings:
```
docker-compose -f docker-compose.yml -f docker-compose.production.yml up -d
```

> Note: This should be updated to use image from dockerhub instead of building from source code on production server

> Note2: Connect docker environments to rails environments (defined in database.yml) 

```
environment:
      RAILS_ENV: production
```