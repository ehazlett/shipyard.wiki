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
two Docker hosts with the specified IPs.  Substitute your own for your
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

* `docker run -i -t -d -p 6379:6379 -v /data
