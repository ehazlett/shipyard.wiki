This lays out the general direction the project is heading.  It is not strict by any means.  It is more of a brainstorm.  Below are the ideas followed by descriptions.

* applications (groups of containers exposing an app)
* integration with hipache
* gitreceive deployments (like dokku)
* finer grained access control
* container statistics
* multi-host container sync
* application heartbeat with failover

* API (almost complete -- need docs)
* Container Health Checks (monitor specified ports and have simple view showing current alerts with basic notifications)
* Container Statistics (phase 1: cpu/mem) prereq: shipyard agent
* Container Hooks (pre/post action hooks i.e. run something on host, etc. when container is started, stopped, etc.)
* Container Migration (move a container to a new docker host)
* more :)