# Shipyard Production Deployment
This provides the minimum recommended deployment for a production setup.

This guide assumes you have two hosts with Docker installed.  See
http://www.docker.io/gettingstarted/ if you need help.

# Overview
For a basic production setup two hosts is recommended.  Both hosts run
Docker and use containers for the services.  We also will deploy using
host volume mappings to externalize various data.  We plan to release a
utility that will automate almost this entire process.  However, we believe it 
is best practice to know how the system is configured underneath.

This is a simple graph of the base production setup.  This assumes you have
two Docker hosts with the specified IPs and a `/data` directory on the hosts
for persistent externalized data.  Substitute your own for your
environment.

```

        +-----------------------+
        |                       | Host Port Mappings:
        |   shipyard/redis      | 
        |   shipyard/lb         | 80   (shipyard/lb)
        |                       | 443  (shipyard/lb)
        |   IP: 10.0.0.5        | 6379 (shipyard/redis)
        +-----------+-----------+ 
                    |
        +-----------v-----------+
        |                       |
        |   shipyard/router     |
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
    -p 6379:6379 
    -name shipyard_redis \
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

Host: `10.0.0.10`

```
docker run -i -t -d \
    -p 80 \
    -e REDIS_HOST=10.0.0.5 \
    -e REDIS_PORT=6379 \
    -name shipyard_router \
    shipyard/router
```

This will create a new `shipyard/router` container with the environment
variables needed to connect to the `shipyard/redis` container and expose the
container port `80` as a NAT port.

We will need the NAT port of the router for use with the Shipyard Load
Balancer.

Host: `10.0.0.10`

```
docker port shipyard_router 80
```

This will output somethink similar to `0.0.0.0:<PORT>`.  Make note of the
`<PORT>` number (i.e. 49153) for later.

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
    -link shipyard_redis:redis
    -e APP_ROUTER_UPSTREAMS=10.0.0.10:<PORT_FROM_APP_ROUTER_SETUP_ABOVE> \
    -name shipyard_lb \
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
    -link shipyard_redis:redis
    -e APP_ROUTER_UPSTREAMS=10.0.0.10:<PORT_FROM_APP_ROUTER_SETUP_ABOVE> \
    -name shipyard_lb \
    -v /opt/ssl:/opt/ssl \
    -e SSL_CERT_PATH=/opt/ssl/mycert.crt \
    -e SSL_KEY_PATH=/opt/ssl/mycert.key \
    shipyard/lb
```

This will create a new `shipyard/lb` container with the environment variables
needed to connect to the `shipyard/router`container.  It will also use the
`link` functionality to automatically connect to the `shipyard/redis`
container.  It exposes the host ports `80` and optionally `443` if you enabled
SSL.

# Part 4: Shipyard Database
Shipyard uses PostgreSQL for the database.  You can use other database engines.
See the `run.sh` in the [Shipyard](https://github.com/shipyard/shipyard)
repository for the environment variables.

## Launch Shipyard Database
Note: You can specify the database username and password if you do not want
the autogenerated ones.  See `run.sh` in the [Shipyard DB](https://github.com/shipyard/docker-shipyard-db)
repository for details.

Host: `10.0.0.10`

```
docker run -i -t -d \
    -p 5432 \
    -name shipyard_db \
    shipyard/db
```

If you do not specify the database username and password these will be
provided and initialized during launch.  The password is autogenerated.  To get
the connection details, view the `shipyard/db` container logs:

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

You will also need the NAT port for Postgres:

```
docker port shipyard_db 5432
```

This will output somethink similar to `0.0.0.0:<PORT>`.  Make note of the
`<PORT>` number (i.e. 49153) for later.

Make note of the connection details as we will use them for the Shipyard
container.

# Part 5: Shipyard
Now that we have all of the supporting components we can launch the final
Shipyard application container.

The Shipyard image is built to be very flexible.  By default, it runs all
components of the system for demonstration and testing.  However, in the
production environment we do not need Nginx, Hipache, Redis, etc.  We can
launch Shipyard with varying arguments to just launch the `app` and `worker`, etc.
This makes it very easy to scale various components of the system.  For
example, you could launch multiple `app` frontends for capacity or several
backend `worker` instances for more queue handling.

For this guide we will launch the Shipyard container in the `app` and `worker`
configuration.  This is sufficient for most environments.

Host: `10.0.0.10`

```
docker run -i -t -d -p 5000:5000 \
    -e REDIS_HOST=10.0.0.5 \
    -e REDIS_PORT=6379 \
    -e DB_TYPE=postgresql_psycopg2 \
    -e DB_HOST=10.0.0.10 \
    -e DB_NAME=<DB_NAME_FROM_DB_SETUP_ABOVE> \
    -e DB_USER=<DB_USER_FROM_DB_SETUP_ABOVE> \
    -e DB_PORT=<DB_PORT_FROM_DB_SETUP_ABOVE> \
    -e DB_PASS=<DB_PASS_FROM_DB_SETUP_ABOVE> \
    -e ADMIN_PASS=<YOUR_OWN_SHIPYARD_ADMIN_PASSWORD> \
    -e EXTRA_CMD="apt-get install -y libpq-dev" \
    -e EXTRA_REQUIREMENTS=psycopg2 \
    shipyard/shipyard app worker
```

This will create a `shipyard/shipyard` container with the environment variables
needed to connect to `shipyard/redis` and `shipyard/db`.  Make sure to use
the connection details from the `shipyard/db` setup.  You can also use your
own database by replacing the `DB_*` settings with your own.  As you can see
in the command you can use the `-e EXTRA_CMD` option to install any extra
needed supporting packages (in our case the Postgres dev libraries) as well as
the `-e EXTRA_REQUIREMENTS` option to install any extra Python packages in the
Shipyard virtualenv (in our case the `psycopg2` Postgres bindings).  Also,
specify your own password for `-e ADMIN_PASS` as this will be used to login
to your Shipyard instance.

You should now be able to login to `http://10.0.0.10:5000` using `admin` for
the username and the password you specified for `-e ADMIN_PASS`.

