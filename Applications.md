Applications are a collection of containers accessible by a domain name.  Currently, Shipyard uses Hipache to handle load balancing and routing as well as dead node detection, etc.  Shipyard configures application domain names in Redis which is used by Hipache for its routing.

# Usage