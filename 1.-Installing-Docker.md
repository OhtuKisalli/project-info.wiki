# Installing docker

[Original instructions](http://prakhar.me/docker-curriculum/)

Just the commands for a speedy installation:

```
sudo apt-get update

sudo apt-get install curl \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual

sudo apt-get install apt-transport-https \
                       ca-certificates

curl -fsSL https://yum.dockerproject.org/gpg | sudo apt-key add -

apt-key fingerprint 58118E89F3A912897C070ADBF76221572C52609D

sudo apt-get install software-properties-common
sudo add-apt-repository \
       "deb https://apt.dockerproject.org/repo/ \
       ubuntu-$(lsb_release -cs) \
       main"

sudo apt-get update

sudo apt-get -y install docker-engine=1.13.0-0~ubuntu-xenial

sudo docker run hello-world

```

You have installed docker! You should now see following message:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

## Trying out docker
* You can run ubuntu on docker with:
`sudo docker run -it ubuntu bash`  

* Try `sudo docker ps -a` to see a list of containers you have ran. 
* Delete stray containers with `docker rm 305297d7a235` where the end is the `CONTAINER ID` of the container you want to delete.

## Prakhar-example

* pull container
  * `sudo docker pull prakhar1989/static-site`
* Run application with a specified port and a nickname
  * `sudo docker run -d -p 8002:80 --name anynickname prakhar1989/static-site`
  * `-p 8002:80`: forward connections from host (ubuntu) port 8002 to container port 80. Application running on container is listening on port 80.
  * `-d`: run in _detached mode_ (in the backround)
  * `--name anynickname` sets gives the container a name: _"anynickname"_
  * now try [http://localhost:8002/](http://localhost:8002/)
  * or `curl localhost:8002`
* See containers ports
  * `sudo docker port anynickname`
  * should show: `80/tcp -> 0.0.0.0:8002`
  * which mean that container port `80/tcp` is forwarded to hostmachines `8002`
* Stop detached container
  * `sudo docker stop anynickname`
* Re-start a stopped container
  * `sudo docker start anynickname`
* Sharing your application to the world
  * To allow access to your _anynickname_ application from the internet, you need to open your host machines port for tcp trafic
  * You need [ufw](https://help.ubuntu.com/lts/serverguide/firewall.html)
    * `sudo ufw enable`
  * You must allow connections to your host ubuntus port 8002
    * `sudo utf allow 8002/tcp`
  * Now `anynickname`-application is online!
  * Go to [http://hostmachine-external-ip-or-address:8002/](http://hostmachine-external-ip-or-address:8002/)
  * Check your external ip: `curl ipinfo.io/ip`
  * If you are in a home network you need to make some configuration for this to work