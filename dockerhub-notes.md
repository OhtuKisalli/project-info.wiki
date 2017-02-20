## Image dockerhubiin

Setup:
* Docker-compose, 2 containeria
  * Postgres imagesta
  * Ruby-applikaatio buildataan lokaaleista tiedostoista

docker-compose.yml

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

> Tavoitteena muuttaa rails-applikaatio myös DockerHubista ladattavaksi imageksi.

## Imagen luonti

* `docker build -t juhapekka/helloratebeer .`
  * _(huomaa piste, viittaa nykyiseen kansioon jonka sisällöstä image buildataan)_
* Katso, että imagen luonti onnistui:
  * `docker images`
* Kirjauduttava dockerhub tunnuksella:  
  * `docker login`
* Pushataan luotu image  
  * `docker push`

* Nyt voi käynnistää sovelluksen missä tahansa komennolla
  * `docker run -it -p 3000:3000 juhapekka/helloratebeer bash`
  * ja dockerin sisältä: (`root@86d0471f6ecd:/dockerbeerapp#`) `rails server`
* Saat tosin errorin:
  * `PG::ConnectionBad (could not translate host name "db" to address: Name or service not known
):`

## Palvelimelle pullaus:

Pullattu image kansiossa: `juhapekkam@mluukkai:~/docker-pull-test$`  

Palvelimella törmäsin ongelmaan:

```
juhapekkam@mluukkai:~/docker-pull-test$ sudo docker run -it -p 3000:3000 juhapekka/helloratebeer
Killed
```

Ilmeisesti muisti loppuu sovellusta avatessa. Seuraavalla komennolla sain selattu jonkinlaista virhelokia:

```
dmesg | grep -E -i -B100 'killed process'
```

Näyte:
```
[231301.285911] [19079]     0 19079     3986      336      12       3        0          -500 runc:[0:PARENT]
[231301.285913] [19080]     0 19080     3986       67      11       3        0          -500 runc:[1:CHILD]
[231301.285915] Out of memory: Kill process 18992 (docker) score 28 or sacrifice child
[231301.287227] Killed process 18992 (docker) total-vm:143052kB, anon-rss:3968kB, file-rss:10456kB
--
[231322.858279] aufs au_opts_verify:1597:dockerd[18824]: dirperm1 breaks the protection by the permission bits on the lower branch
```

Rajoittamalla muistia pääsin containerin bashiin:

```
juhapekkam@mluukkai:~/docker-pull-test$ sudo docker run -it -m 4M juhapekka/helloratebeer bash
[sudo] password for juhapekkam: 
WARNING: Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.
root@f331a9f0b61e:/dockerbeerapp#
```

Mutta sovelluksen käynnistäminen ei onnistu:
```
root@f331a9f0b61e:/dockerbeerapp# rails server
Killed
```

## Seuraavaksi

Paikallisesti sain tämän kuitenkin toimimaan, joten seuraava vaihe olisi:
* paikallisesti docker-compose.yml konfiguraatio käyttämään DockerHubista löytyvää imagea [juhapekka/helloratebeer](https://hub.docker.com/r/juhapekka/helloratebeer/)