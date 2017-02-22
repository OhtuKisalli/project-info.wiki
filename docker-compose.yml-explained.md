## Notes on docker-compose.yml file

Full file:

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
    #volumes:
    #  - .:/myapp
    ports:
      - "3000:3000"
    depends_on:
      - db
```

## Web build

```
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    #volumes:
    #  - .:/myapp
```

* `build`
  * location of _build-files_
* `command`
  * command used to build application from _build-files_
* `volumes`
  * creates a connection between local files and the ones in the container
  * `- .:/myapp`: connect local folder `.` to docker's folder `/myapp`
  * Now changes made in local folder will appear in docker!
    * Great for developing! No need to even restart server!
    * Do not use this in production!
  * Two-way realtime tunnel
