# Overview
The Shipyard agent is a Go based application that provides a bridge between Shipyard, Docker, and the Docker host.  It adds a layer of security enabling Shipyard to manage a Docker instance without having to expose the Docker API to the entire network.  It also adds flexibility enabling Shipyard to perform host level operations not possible with Docker alone.  You will need to run the agent as root as it needs access to `/proc` for metrics.

# TL;DR
* Download the latest agent from https://github.com/shipyard/shipyard-agent/releases to the Docker host
* `sudo shipyard-agent -url https://my-shipyard-host:port -register`
* `sudo shipyard-agent -url https://my-shipyard-host:port -key 1234567890abcdefg`
* Authorize the host in Shipyard

# Installation
Releases are created on Github (https://github.com/shipyard/shipyard-agent/releases).  It is a single binary that can be downloaded to the Docker host.  We recommend to use a process manager such as supervisor to manage the process.

After download, you will need to run the register the agent with Shipyard:

`sudo shipyard-agent -url https://my-shipyard-host -register`

The agent will return a key from Shipyard.  This key will need to be specified when running the agent:

`sudo shipyard-agent -url https://my-shipyard-host -key 1234567890abcdefg`

# Authorization
After registering the agent, you will need to "authorize" the agent in Shipyard.  In Shipyard, navigate to "Hosts" and click on the actions icon for that specific host and select "Authorize Host".  The agent will now be authorized to report to Shipyard.  You should immediately start seeing the containers and images from the agent.  By default, the agent will report in every five (5) seconds.  This can be changed on the command line using the `-interval`flag.