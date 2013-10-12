Applications are a collection of containers accessible by a domain name.  Currently, Shipyard uses [Hipache](https://github.com/dotcloud/hipache) to handle load balancing and routing as well as dead node detection, etc.  Shipyard configures application domain names in Redis which is used by Hipache for its routing.

## Details
Applications are configured with a domain name, backend port, and protocol.  

### Name / Description
These are freeform fields allowing you to put additional information into the Application instance. These will be visible from the Application list.

### Domain Name
The domain name record must point at the server where Hipache is installed as it does the routing.

### Backend Port
The application backend port is the port that is exposed by the container(s).  For example, if you have a container that listens on port 80, port 80 will be the application backend port.

To find out the port you need to use, check the Container details from the Containers view.

### Protocol
The application protocol is what Hipache uses to route the traffic.  You will most likely want to use HTTP.

### Containers
This is the list of containers you want this application to use. The selection shows the Docker container IDs, these can be referenced from the Containers view within Shipyard.
