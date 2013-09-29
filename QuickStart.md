This will get you up and running Shipyard.

# Docker
In order to use Shipyard you will need [Docker](http://docker.io).  The setup
of Docker itself is out of scope here.  Check http://www.docker.io/gettingstarted/
for details.  Once you have at least one Docker host, come back.

# Docker Host Configuration
Before we can use Shipyard you must configure the Docker host(s).  Since Shipyard
is meant for multi-host management, we need to make sure that Docker is setup
to listen on TCP so Shipyard can management them remotely.

To setup the Docker host for remote management, start Docker with the following
options:

`-d -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock`

This will enable both the socket support and TCP.

If you are installing on Ubuntu you can edit `/etc/init/docker.conf` and change
how it starts to above.

### Security Note
Currently there is no authentication in Docker itself.  Since Shipyard needs
to remotely manage the hosts, you must make sure to keep them on a private network
otherwise any host will be able to connect to them.

# Shipyard
Once you have Docker installed and running, pull in the latest Shipyard image:

`docker pull ehazlett/shipyard`

`docker run -i -t -d -p 80:80 ehazlett/shipyard`


