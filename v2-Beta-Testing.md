Use this to test the new v2 environment.  Please join the Shipyard IRC channel when testing (#shipyard on freenode)

Note: v2 is still in heavy active development.  There will be bugs.  This is testing :)

Note: the web UI is still very early.  You will need to be familiar with command line tools to test fully.

# Setup
There are two Docker images that can be used in the test environment so you don't have to build things manually.  These are created almost daily and sometimes multiple times daily.

* Start RethinkDB: `docker run -it -P -d --name shipyard-rethinkdb shipyard/rethinkdb`
* Get the port of the RethinkDB container: `docker port shipyard-rethinkdb 28015`
* Start Shipyard: `docker run -it -P -d --name shipyard shipyard/shipyard:v2 -rethinkdb-addr <your-host-ip>:<rethinkdb-port-from-above>`
* Get the port of Shipyard: `docker port shipyard 8080`

You can then use the CLI or Web UI to login.  I recommend the CLI to get familiar with the commands as the web UI is still early.

# Usage

## CLI

Show Commands and Help

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 -h`

Add an Engine (the Docker daemon must be listening on TCP)

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 add-engine --id test --addr http://<docker-host-ip>:<docker-port> --cpus 2.0 --memory 2048 --label test --label local`

List Engines

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 engines`

Remove an Engine

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 remove-engine test`

List Containers

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 containers`

Run a Container

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 run --name "ehazlett/go-demo" --label local`  (use `run -h` to see all options)

Inspect Container

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 inspect <container-id>`

Destroy a Container

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 destroy <container-id>`

View Cluster Info

Inspect Container

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 info`

View Cluster Events

Inspect Container

`docker run -it --rm -e SHIPYARD_URL=http://<your-host-ip>:<shipyard-port> shipyard/cli:v2 events`

# Known Issues
Currently you can only be logged in to either the CLI or Web UI.  This is being fixed.  The easiest workaround is to create two accounts for testing.  Use `add-account` to create new accounts.

The web UI is "view only" at the moment.  You cannot add anything or launch containers.  This is the focus of the current development.  Use the CLI for those operations.