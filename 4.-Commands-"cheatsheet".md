Build the containers
* `sudo docker-compose build`

Build, (re)create, start, and link the containers
* `sudo docker-compose up`
* _Does not re-build! Build required to make local changes take effect inside container! (if no volume-connection is set up_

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

`sudo docker exec -it dockertwo_web_1 bash`

or 

`docker-compose run web bash`

Enter rails console

`root@6664b22c6e6d:/myapp# rails c`

Database migration (from `root@6664b22c6e6d:/myapp#`)

`rake db:migrate`
