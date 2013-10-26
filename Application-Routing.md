## Overview
Shipyard uses a combination of Nginx and Hipache for load balancing and application routing.  Shipyard uses Hipache for application routing and load balancing.  When you create a Shipyard application and bind containers to it, Shipyard adds a the config to the Redis instance behind Hipache.  When a request comes in with that host header Hipache routes the request to the appropriate containers.

For attaching to the containers via the web terminal Nginx is configured to accept and forward those websocket requests.  This enables the web terminal without having to open up the Docker hosts to each IP that would need to access the terminal.  Shipyard simply proxies the request to the Docker host stream via Nginx.

By default everything is setup for the above scenario.  However, Shipyard also supports SSL to the backends via Hipache as well.  This is recommended for production environments.

## SSL
To enable SSL pass the `HIPACHE_SSL_CERT` and `HIPACHE_SSL_KEY` environment variables to the Shipyard container.  You can then place your certs in a directory called `/root/ssl` on the Docker host (can be a different directory) and start Shipyard with a new volume to `/opt/ssl`.  For example, `docker run -v /root/ssl:/opt/ssl -e HIPACHE_SSL_CERT=/opt/ssl/mycert.crt -e HIPACHE_SSL_KEY=/opt/ssl/mycert.key shipyard`. This will create a Shipyard container with a host mapped volume to your certs.
