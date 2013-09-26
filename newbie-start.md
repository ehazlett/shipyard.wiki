This page documents my attempt to get shipyard running on a totally new ubuntu 12.04 installation.

The installation instructions for docker were followed exactly. Those instructions are here: http://docs.docker.io/en/latest/installation/ubuntulinux/

* First I installed ubuntu 12.04
* Then I installed the backported kernel

`sudo apt-get update`

`sudo apt-get install linux-image-generic-lts-raring linux-headers-generic-lts-raring`

* Then I needed to reboot  
     `sudo reboot`
* 
