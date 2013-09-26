This page documents all of the steps to get a totally fresh ubuntu 12.04 machine to run shipyard.

## docker install
Instructions taken from http://docs.docker.io/en/latest/installation/ubuntulinux/ (check for updates in those instructions)

* Update apt
`sudo apt-get update`
* Install backported kernel
`sudo apt-get install linux-image-generic-lts-raring linux-headers-generic-lts-raring`
* Reboot 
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
The default install of docker set it up as a daemon process. However for shipyard to be able to control docker we need to get it to listen for commands on a port. This is a security risk since anyone connecting to that port will have access to all of your containers. This page just details how to get something up and running, once you have that you will need to investigate the security implications and ensure that you lock down the servers.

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
