This lays out the general direction the project is heading.  It is not strict by any means.  It is more of a brainstorm.  Below are the ideas followed by descriptions.

* ~~Shipyard Agent (more secure - no requirement to open TCP ; allows for stats, etc.)~~
* Container Health Checks (#50) (monitor specified ports and have simple view showing current alerts with basic notifications)
* Container Statistics (#43) (phase 1: cpu/mem) prereq: shipyard agent _[in progress]_
* Shipyard CLI (allows for new control / blueprints, recycling, etc.) _[in progress]_
* Application Recycling (#33): creates new containers of same specs, binds to application, and removes old containers
* Container Hooks (#54) (pre/post action hooks i.e. run something on host, etc. when container is started, stopped, etc.)
* Container Migration (#49) (move a container to a new docker host)
* Image Catalog (pre-defined images for quickstart - i.e. redis, elasticsearch, pg, etc.)
* Private Registry