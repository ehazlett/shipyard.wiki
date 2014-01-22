This explains the process of migrating to the new Shipyard Agent setup.  The Shipyard Agent (https://github.com/shipyard/shipyard-agent) gathers Docker information (containers, images, etc.) and sends it to Shipyard.

This guide assumes you are running Shipyard as a Docker container (`shipyard/shipyard`).

# Backup Database
The first thing is to make sure you backup your Shipyard database.  If you are using SQLite you can just copy the `shipyard.db` file.  If you are using Postgres or MySQL make sure you back them up using the appropriate tools.

# Backup Current Shipyard
You will need to stop and remove the existing container if you are using links as there can only be one container with the name.

To be safe, you might want to commit your existing Shipyard container to a temporary image just in case you need to get it back (`docker commit <container-id> shipyard-backup`).  As a convenience, we have created the `shipyard/shipyard:legacy` image that is the latest master revision before the agent.  You should be able to use this to recover in the event of a problem.

Once you are comfortable with your backups, you will need to remove the existing container:

```
docker stop <shipyard-container-id-or-name>
# you only need to rm if you are using links and the container is named
docker rm <shipyard-container-id-or-name>
```

# Update Image
Next, we will pull the latest Shipyard image from the Docker Index:

```
docker pull shipyard/shipyard
```

# Start New Container

## Using Docker links
If you are using Docker links to connect a `shipyard/db` container with your `shipyard/shipyard` container, you simply need to run a new `shipyard/shipyard` instance and link it to the DB.  The database will be automatically migrated.

You can start the new container as follows (add/replace any extra parameters you need):

```
docker run -i -t -d -name shipyard -p 8000:8000 -link shipyard_db:db -link shipyard_redis:redis shipyard/shipyard app master-worker
```

## Using External Database
If you are using an external database you will need to pass the environment variables to the new Shipyard container (via `docker run`) and the database will be migrated.

## Using SQLite Database
If you are using a SQLite database, you will need to do the following:

```
# copy old database
docker cp <old-shipyard-container-id>:/opt/apps/shipyard/shipyard.db /data
# start new shipyard container with host volume and specify path to old db
docker run -i -t -P -d -v /data:/data -e DB_NAME=/data/shipyard.db shipyard/shipyard
```

This will copy the old database, start a new container with a host volume to `/data`, configure Shipyard to use the `/data/shipyard.db` SQLite db, and finally migrate the database.

If you need help, consult the Docker help or feel free to jump in IRC.

# Agent
When you login to your updated Shipyard instance you will not see any containers, images, applications, hosts, etc.  **This is normal.**  Your applications are OK.  There is a data migration that takes care of keeping the applications assigned to the correct containers but we need the agent to report those back to Shipyard so they show up.

## Installation
Download and install the Shipyard Agent (visit https://github.com/shipyard/shipyard-agent/releases for the latest release):

`curl https://github.com/shipyard/shipyard-agent/releases/download/<release>/shipyard-agent -L -o /usr/local/bin/shipyard-agent`

You may need to make it executable:

`chmod +x /usr/local/bin/shipyard-agent`

Test to make sure the agent is working:

`shipyard-agent -version`

Register with your Shipyard instance:

`shipyard-agent -url http://myshipyardhost -register`

It will output an "agent key".  You will then need to authorize the host in 
Shipyard.  Login to your Shipyard instance and select "Hosts".  Click on the 
action menu for the host and select "Authorize Host".

## Access
Make sure you have port 4500 (configurable on command line) in order for Shipyard to communicate with the agent for proxy requests to Docker.

## Authorization
Once authorized, you can start the agent:

`shipyard-agent -url http://myshipyardhost -key 1234567890qwertyuiop`

You should now be able to see all containers, images, applications, etc.  and the applications will still have the same container mappings, etc.

It is recommended to run the Shipyard Agent with a process manager such as supervisor.  Contact us in IRC if you have questions.

# Help
If you run into issues, please do not hesitate to jump on IRC (`#shipyard` on freenode)