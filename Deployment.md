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
docker run -i -t -d -name shipyard_redis -p 6379:6379 shipyard/redis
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
docker run -i -t -p 80 -d -e REDIS_HOST=10.0.0.5 -e REDIS_PORT=6379 -name shipyard_router shipyard/router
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
docker run -i -t -d -p 80:80 -e REDIS_HOST=10.0.0.5 -e REDIS_PORT=6379 -e APP_ROUTER_UPSTREAMS=10.0.0.10:<PORT_FROM_APP_ROUTER_SETUP_ABOVE> -name shipyard_lb shipyard/lb
```

However, for public production installations it is strongly recommended to
enable SSL support.  To do this, upload your SSL certificate and SSL key
to a host directory (we will use `/opt/ssl` for this guide and assume that
the certificate is named `mycert.crt` and the private key is `mycert.key`).
When launched, this will create a host volume mapping to `/opt/ssl` in the
container and thus making it available to Nginx.

```
docker run -i -t -d -p 80:80 -p 443:443 -e REDIS_HOST=10.0.0.5 -e REDIS_PORT=6379 -e APP_ROUTER_UPSTREAMS=10.0.0.10:<PORT_FROM_APP_ROUTER_SETUP_ABOVE> -name shipyard_lb -v /opt/ssl:/opt/ssl -e SSL_CERT_PATH=/opt/ssl/mycert.crt -e SSL_KEY_PATH=/opt/ssl/mycert.key shipyard/lb
```

This will create a new `shipyard/lb` container with the environment variables
needed to connect to the `shipyard/redis` container and expose the host
ports `80` and optionally `443` if you enabled SSL.
