Applications are a collection of containers accessible by a domain name.  Currently, Shipyard uses [Hipache](https://github.com/dotcloud/hipache) to handle load balancing and routing as well as dead node detection, etc.  Shipyard configures application domain names in Redis which is used by Hipache for its routing.

## Details
Applications are configured with a domain name, backend port, and protocol.  

### Domain Name
The domain name record must point at the server where Hipache is installed as it does the routing.

### Backend Port
The application backend port is the port that is exposed by the container(s).  For example, if you have a container that listens on port 80, port 80 will be the application backend port.

### Protocol
The application protocol is what Hipache uses to route the traffic.  You will most likely want to use HTTP.