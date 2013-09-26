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