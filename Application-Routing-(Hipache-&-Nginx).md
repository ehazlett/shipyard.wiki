# Overview
Shipyard uses a combination of Nginx and Hipache for load balancing and application routing.  Shipyard uses Hipache for application routing and load balancing.  When you create a Shipyard application and bind containers to it, Shipyard adds a the config to the Redis instance behind Hipache.  When a request comes in with that host header Hipache routes the request to the appropriate containers.

For attaching to the containers via the web terminal Nginx is configured to accept and forward those websocket requests.  This enables the web terminal without having to open up the Docker hosts to each IP that would need to access the terminal.  Shipyard simply proxies the request to the Docker host stream via Nginx.

By default everything is setup for the above scenario.  However, Shipyard also supports SSL to the backends via Hipache as well.  This is recommended for production environments.

# SSL
To enable SSL pass the `HIPACHE_SSL_CERT` and `HIPACHE_SSL_KEY` environment variables to the Shipyard container.  For maximum security we don't allow these to be downloaded.  For example, `docker run -e HIPACHE_SSL_CERT=/etc/ssl/mycert.crt -e HIPACHE_SSL_KEY=/etc/ssl/mycert.key shipyard`.  The `/etc/ssl` directory is marked as a Docker VOLUME in the Shipyard container.  Start another container using the volumes from the Shipyard container (`docker run -v /path/to/certs:/mnt -volumes-from <CONTAINER_ID> base /bin/bash`).  From there you can copy your certificate and key from `/mnt` on the temporary container to the `/etc/ssl` directory and it will be available to Shipyard.  Here is an example:

This assumes `mycert.crt` and `mycert.key` are in a local directory called `/tmp/certs`.

* `SHIPYARD_ID=$(docker run -i -t -d -e HIPACHE_SSL_CERT=/etc/ssl/mycert.crt -e HIPACHE_SSL_KEY=/etc/ssl/mycert.key ehazlett/shipyard)`
* `docker run -i -t -v /tmp/certs:/mnt -volumes-from=$SHIPYARD_ID base /bin/bash`
* (in container) `cp -r /mnt/mycert.* /etc/ssl/`
* (in container) `exit` (this will stop the temporary container)
* `docker restart $SHIPYARD_ID`

This will create the Shipyard container, create a temporary container to copy the certs, and finally restart the Shipyard container to take effect.