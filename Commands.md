Builds, (re)creates, starts, and links the container 
* `sudo docker-compose up`

List a docker-compose services
* `sudo docker-compose ps`

Stop a docker containers
* `sudo docker-compose stop`

> Try now `sudo docker-compose ps`

"List normal containers"
* `sudo docker ps`

Restart stopped docker containers
* `sudo docker-compose stop`

Stop containers and remove containers, networks, volumes, and images created by up.
* `sudo docker-compose down`

---

Enter docker bash

`sudo docker exec -it dockertwo_web_1 /bin/bash`

Enter rails console

`root@6664b22c6e6d:/myapp# rails c`

Database migration (from `root@6664b22c6e6d:/myapp#`)

`rake db:migrate`

### TODO

- [x] Docker hello world tutoriaali
- [x] Docker-compose (rails+postgres) tutoriaali
- [x] Postgres tietokanta tallentaa railsin tietoa
- [ ] Tietokanta pysyy tallessa dockerin uudelleen käynnistyksessä
- [ ] Image docker hubiin
- [ ] Yo. toiminnot palvelimella
- [ ] Dev ja production ympäristöt
- [ ] Kisalli.server koodi paikallisesti dockerin sisään
- [ ] Imagen päivittäminen
- [ ] Image palvelimelle
- [ ] Testi commit paikallisesti
- [ ] Testi ajaminen localhost
- [ ] Testi ajaminen dockerin sisältä lokaalisti `docker-compose up`
- [ ] Deployment pipeline suunnitelma
- [ ] Travis käyttäminen dockerin kanssa?
- [ ] Tuotantopalvelimelle deploy
- [ ] Staging versio (Herokun tilalle)
- [ ] Deployment pipeline dokumentaatio
- [ ] Tutoriaali ja cheatsheet