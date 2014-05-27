# Shipyard Production Deployment
This provides the minimum recommended deployment for a production setup.

This guide assumes you have two hosts with Docker installed.  See
http://www.docker.io/gettingstarted/ if you need help.

# Overview
For a basic production setup two hosts is recommended.  Both hosts run
Docker and use containers for the services.  We also will deploy using
host volume mappings to externalize various data.  We plan to release a
utility that will automate this process.  However, we believe it 
is best practice to know how the system is configured underneath.

This is a simple diagram of the base production setup.  This assumes you have
two Docker hosts with the specified IPs and a `/data` directory on the hosts
for persistent externalized data.  Substitute your own for your
environment.

```

        +-----------------------+
        |                       | Host Port Mappings:
        |   shipyard/redis      | 
        |   shipyard/lb         | 80   (shipyard/lb)
        |   shipyard/router     | 443  (shipyard/lb)
        |                       | 6379 (shipyard/redis)
        |   IP: 10.0.0.5        |
        |                       |
        +-----------+-----------+ 
                    |
        +-----------v-----------+
        |                       |
        |   shipyard/db         |
        |   shipyard/shipyard   |
        |                       |
        |   IP: 10.0.0.10       |
        |                       |
        +-----------------------+

```

Each one of the components is a Docker image available in the public Docker
index.  The source for each container is also available in the
[Shipyard Github Organization](https://github.com/shipyard/).

# Part 1: Redis
Redis is used for a variety of services in the Shipyard environment.  Nginx
uses it for console session lookups (more details below), Hipache uses it 
for dynamic host lookups (Shipyard applications) and Shipyard uses it for
caching and queueing.

## Launch Redis

Host: `10.0.0.5`

```
docker run -i -t -d \
    -p 6379:6379 \
    --name shipyard_redis \
    shipyard/redis
```

This will create a new `shipyard/redis` container and map the host port `6379`
to the container port `6379`.  You now have a Redis container ready.

# Part 2: Application Router
Shipyard uses the [Hipache](https://github.com/dotcloud/hipache) project
to provide application routing (mapping a domain name to one or more
containers).  Hipache uses Redis for its backend so it makes it very easy
to add/remove containers and applications without interaction with the routing
layer.

## Launch Application Router

Host: `10.0.0.5`

```
docker run -i -t -d \
    -p 80 \
    --link shipyard_redis:redis \
    --name shipyard_router \
    shipyard/router
```

This will create a new `shipyard/router` container with the environment
variables needed to connect to the `shipyard/redis` container and expose the
container port `80` as a NAT port.

# Part 3: Load Balancer
Shipyard uses Nginx for load balancing and SSL termination as well as proxying
the Websocket requests for accessing the container terminals via websockets.

## Launch Load Balancer

Host: `10.0.0.5`

You have two options.  If you are just testing or running internally, you
can omit the SSL options and run with HTTP only:

```
docker run -i -t -d \
    -p 80:80 \
    --link shipyard_redis:redis \
    --link shipyard_router:app_router \
    --name shipyard_lb \
    shipyard/lb
```

However, for public production installations it is strongly recommended to
enable SSL support.  To do this, upload your SSL certificate and SSL key
to a host directory (we will use `/opt/ssl` for this guide and assume that
the certificate is named `mycert.crt` and the private key is `mycert.key`).
When launched, this will create a host volume mapping to `/opt/ssl` in the
container and thus making it available to Nginx.

```
docker run -i -t -d \
    -p 80:80 \
    -p 443:443 \
    --link shipyard_redis:redis \
    --link shipyard_router:app_router \
    --name shipyard_lb \
    -v /opt/ssl:/opt/ssl \
    -e SSL_CERT_PATH=/opt/ssl/mycert.crt \
    -e SSL_KEY_PATH=/opt/ssl/mycert.key \
    shipyard/lb
```

This will create a new `shipyard/lb` container with links
needed to connect automatically to the `shipyard/router` and `shipyard/redis`
containers.  It exposes the host ports `80` and optionally `443` if you enabled
SSL.

# Part 4: Shipyard Database
Shipyard uses PostgreSQL for the database.  You can use other database engines.
See the `run.sh` in the [Shipyard](https://github.com/shipyard/shipyard)
repository for the environment variables.

## Launch Shipyard Database
When launching the database container we will specify a database password.  You can also let it autogenerate one but you will need to pass the `DB_PASS` environment variable to the Shipyard container when launching. See 
`run.sh` in the 
[Shipyard DB](https://github.com/shipyard/docker-shipyard-db) repository 
for details.

Host: `10.0.0.10`

```
docker run -i -t -d \
    -p 5432 \
    -e DB_PASS=mypass \
    --name shipyard_db \
    shipyard/db
```

If you do not specify the database username and password these will be
provided and initialized during launch.  The password is autogenerated.  To get the connection details, view the `shipyard/db` container logs:

```
docker logs shipyard_db
```

This will have something similar to:

```
Info
  Username: shipyard
  Password: 299fds34f32f
  Database: shipyard
```

# Part 5: Shipyard
Now that we have all of the supporting components we can launch the final
Shipyard application container.

The Shipyard image is built to be very flexible.  By default, it runs all
components of the system for demonstration and testing.  However, in the
production environment we do not need Nginx, Hipache, Redis, etc.  We can
launch Shipyard with varying arguments to just launch the `app` and `master-worker`, etc.
This makes it very easy to scale various components of the system.  For
example, you could launch multiple `app` frontends for capacity or several
backend `worker` instances for more queue handling.

For this guide we will launch the Shipyard container in the `app` and `worker`
configuration.  This is sufficient for most environments.

Host: `10.0.0.10`

```
docker run -i -t -d -p 8000:8000 \
    -e REDIS_HOST=10.0.0.5 \
    -e REDIS_PORT=6379 \
    --link shipyard_db:db \
    -e ADMIN_PASS=<YOUR_OWN_SHIPYARD_ADMIN_PASSWORD> \
    --entrypoint /app/.docker/run.sh \
    shipyard/shipyard app master-worker
```

This will create a `shipyard/shipyard` container with the environment variables
needed to connect to `shipyard/redis` and a link to `shipyard/db`.  You can also use
your own database by specifying `DB_*` settings with your own.  See the 
`run.sh` script for details. Also, specify your own password for 
`-e ADMIN_PASS` as this will be used to login to your Shipyard instance.

You should now be able to login to `http://10.0.0.10:8000` using `admin` for
the username and the password you specified for `-e ADMIN_PASS`.

# Part 6: Agent
The Shipyard Agent is responsible for collecting local Docker information (containers, images, etc.) and pushing it to the Shipyard web app.  You will not be able to use Shipyard until you have the agent installed and you will need the agent installed on each Docker host you want to manage.  To add additional Docker hosts to Shipyard, simply install the agent and register it with Shipyard.

## Installation
Download and install the Shipyard Agent:

Check the [Shipyard Agent Releases](https://github.com/shipyard/shipyard-agent/releases) for the latest build.

`curl https://github.com/shipyard/shipyard-agent/releases/download/<release>/shipyard-agent -L -o /usr/local/bin/shipyard-agent`

You may need to make it executable:

`chmod +x /usr/local/bin/shipyard-agent`

Test to make sure the agent is working:

`shipyard-agent -version`

Note: If you are on a RedHat like distro (CentOS, Fedora, etc.) and receive this error:

```
shipyard-agent: error while loading shared libraries: libdevmapper.so.1.02.1: cannot open shared object file: No such file or directory
```

See this thread https://github.com/shipyard/shipyard/issues/134#issuecomment-33288700

Register with your Shipyard instance:

`shipyard-agent -url http://myshipyardhost:port -register`

It will output an "agent key".  You will then need to authorize the host in 
Shipyard.  Login to your Shipyard instance and select "Hosts".  Click on the 
action menu for the host and select "Authorize Host".

## Access
Make sure you have port 4500 (configurable on command line) in order for Shipyard to communicate with the agent for proxy requests to Docker.

## Authorization
Once authorized, you can start the agent:

`shipyard-agent -url http://myshipyardhost:port -key 1234567890qwertyuiop`

You should now be able to see all containers, images, applications, etc.
