This page documents my attempt to get shipyard running on a totally new ubuntu 12.04 installation.

## docker install
The installation instructions for docker were followed exactly: 
http://docs.docker.io/en/latest/installation/ubuntulinux/

These steps are just copied from there, you can skip to next heading if you already have installed docker
* First I installed ubuntu 12.04
* Then I installed the backported kernel

`sudo apt-get update`

`sudo apt-get install linux-image-generic-lts-raring linux-headers-generic-lts-raring`

* Then I needed to reboot  
     `sudo reboot`
* Add docker key
`sudo sh -c "curl https://get.docker.io/gpg | apt-key add -"`
* add repo
`sudo sh -c "echo deb http://get.docker.io/ubuntu docker main > /etc/apt/sources.list.d/docker.list"`
* update sources
`sudo apt-get update`
* Install docker 
`sudo apt-get install lxc-docker`

## Docker config

So in order for shipyard to be able to control and talk to docker we need to tell docker to listen to a port. This is a security risk since then anyone connecting to that port will have access to all of your machines. Docker is being developed very rapidly so this is an issue that will be addressed in the future. For now don't do this on an internet server. Here I just write a list of what I needed to do to get everything working for me.

* edit docker config
`sudo nano /etc/init/docker.conf`
* Change the /usr/bin/docker -d line 
    * we add -H flag so it listens to port 4243
    * use 127.0.0.1 to only listen to localhost
    * use 0.0.0.0 to listen on all interfaces.
    * `/usr/bin/docker -d -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock`

## Run Shipyard

Make a note of the ip address of the ubuntu host machine.

* Then start up shipyard
`sudo docker -H=tcp://127.0.0.1:4243 run -p :8000 ehazlett/shipyard`

Now you can open a browser and navigate to http://ubuntuhostmachine:8000/
* login admin / shipyard
* Click on Hosts and then Add
* Hostname should be set to the ip address of the ubuntu host machine.
* Port is 4243

Once the host is added you should then see a list of all of the images that are in the repository, until the host is added this list was blank. 

On the Containers page you should then see that image ehazlett/shipyard is running (i.e. the web interface).
