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

`docker pull shipyard/shipyard`

`docker run -i -t -d -p 80:80 -p 8000:8000 shipyard/shipyard`

Shipyard will be accessable via port `8000`, and port `80` will be redirected to the `hipache` instance allowing you to use the [Applications](Applications) feature within Shipyard.

If you wish to run without the Applications functionality, then remove `-p 80:80` from your run command.

Once you have Shipyard running, login using the default credentials:

* Username: `admin`
* Password: `shipyard`

!! It is recommended to change the admin password after logging in.

### Note
If you have trouble connecting to the Shipyard container make sure you have update UFW (http://docs.docker.io/en/latest/installation/ubuntulinux/#docker-and-ufw).

## Hosts
Shipyard is intended to manage remote hosts.  To add one, click "Hosts" on the left.
Enter a name, hostname/ip (use the public or an internal accessible address or name, *not*
127.0.0.1) and the port and click "Add".  You can now manage that host with
Shipyard.

## Images
Shipyard can manage docker images.  You can either import from the Docker registry
or build from a repo url (uploading a `Dockerfile` will be supported in the future).

Pull a sample image by logging into Shipyard and navigating to the "Images" link
on the left.  On the right, click the "Import" button.  Enter `ehazlett/py-helloworld`
and click "Import".  It will take a few min depending on your network speed (total
download is about 300MB if you do not have any of the base images).
You can refresh the page to check the import.

Once the import is complete, click the "Containers" link.  On the right click
"Create".  In the first dropdown, select the `ehazlett/py-helloworld` image.  In the "Ports" text field enter 8000".  Scroll to the bottom and in the "Hosts" section, select your docker host and click "Create".
After launch you will see the new container in the "Containers" section.  Click
on the ID to see details.  In the bottom left the port mappings are listed.
Click on the "Mapping" link.  This should open a new tab to the application.  You
should see something like "Hello World from Flask".

