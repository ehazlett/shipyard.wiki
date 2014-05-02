This document describes the Shipyard RESTful based API.

# Versions
The API is versioned.  The current version is `v1`

The url scheme for the API root is `/api/<version>/` i.e. `/api/v1/`

# Authentication

In order to authenticate you need to pass the `username` and the `api_key` as either URL params or headers.

The API key can be found on the admin page under `Tastypie->Api keys`

Example

 `curl "http://127.0.0.1:8000/api/v1/containers/?username=admin&api_key=XXXXXXX"`

or with an `Authorization` header in the format `Authorization: ApiKey <username>:<key>`

Example
`curl -H 'Authorization: ApiKey admin:12345' http://127.0.0.1:8000/api/v1/containers`

You can find your API key by sending a `POST` with username and password to `/api/login`.  For example:

`curl -d "username=admin&password=foo" http://localhost:8000/api/login`

```
{
    "api_key": "1234567890abcdefghijklmnop",
    "email": "admin@local.net",
    "status": "success",
    "username": "admin"
}
```

# Endpoints

## Containers

### GET /containers/
Get list of containers

Request

`GET /containers/ HTTP/1.1`

Response

```
{
    "meta": {
        "limit": 20,
        "next": null,
        "offset": 0,
        "previous": null,
        "total_count": 1
    },
    "objects": [
        {
            "container_id": "931e2bf72564",
            "description": "redis-dev",
            "host": "/api/v1/hosts/1/",
            "is_running": true,
            "meta": {
                "Args": [
                    "/etc/redis.conf"
                ],
                "Config": {
                    "AttachStderr": true,
                    "AttachStdin": true,
                    "AttachStdout": true,
                    "Cmd": [
                        "/etc/redis.conf"
                    ],
                    "CpuShares": 0,
                    "Dns": null,
                    "Domainname": "",
                    "Entrypoint": [
                        "/usr/local/bin/redis-server"
                    ],
                    "Env": [
                        "HOME=/",
                        "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
                    ],
                    "Hostname": "931e2bf72564",
                    "Image": "arcus/redis",
                    "Memory": 0,
                    "MemorySwap": 0,
                    "NetworkDisabled": false,
                    "OpenStdin": true,
                    "PortSpecs": [
                        "6379:6379"
                    ],
                    "Privileged": false,
                    "StdinOnce": true,
                    "Tty": true,
                    "User": "",
                    "Volumes": null,
                    "VolumesFrom": "",
                    "WorkingDir": ""
                },
                "Created": "2013-10-02T16:37:55.383153455Z",
                "HostnamePath": "/var/lib/docker/containers/931e2bf72564f5e34deea1d4106f4e2db40af7eb65bba8f2720b2ffa8138d82e/hostname",
                "HostsPath": "/var/lib/docker/containers/931e2bf72564f5e34deea1d4106f4e2db40af7eb65bba8f2720b2ffa8138d82e/hosts",
                "ID": "931e2bf72564f5e34deea1d4106f4e2db40af7eb65bba8f2720b2ffa8138d82e",
                "Image": "3fab771136a48b93feaeb56049b7f8e1ed94fcbfb1fe85f19256bb6d989177be",
                "NetworkSettings": {
                    "Bridge": "docker0",
                    "Gateway": "172.17.42.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "PortMapping": {
                        "Tcp": {
                            "6379": "6379"
                        },
                        "Udp": {}
                    }
                },
                "Path": "/usr/local/bin/redis-server",
                "ResolvConfPath": "/etc/resolv.conf",
                "State": {
                    "ExitCode": 0,
                    "Ghost": false,
                    "Pid": 1418,
                    "Running": true,
                    "StartedAt": "2013-10-04T23:18:25.756135027Z"
                },
                "SysInitPath": "/usr/bin/docker",
                "Volumes": {},
                "VolumesRW": {}
            },
            "protected": false,
            "resource_uri": "/api/v1/containers/1/"
        }
    ]
}
```

### POST /containers/
Create a container

Request

```
POST /containers/ HTTP/1.1
Content-Type: application/json

{
        "image": "myimage",
        "name": "myapp",
        "hostname": "myapp.com",
        "description": "myapp",
        "environment": [
          "APP_NAME=myapp",
          "APP_DOMAIN=myapp.com"
        ],
        "command": "nginx -c /etc/nginx/nginx.conf",
        "ports": ["80"],
        "hosts": ["/api/v1/hosts/1/"]
}
```

Response

```
HTTP/1.1 201 CREATED
Location: http://127.0.0.1:8000/api/v1/containers/1/
```

You can pass an optional `wait` parameter to wait until the container is responding.
This is only valid for containers that expose ports.

You can also pass the same key/value names as the Docker arguments and the API
will pass those through.

Response will contain newly created container object (same as for `GET /containers/<id>/`). 

**NOTE** : You can *not* use container for creating the application until `"synced": true`. 

### GET /containers/\<id\>/
Get container details

Request

`GET /containers/1/ HTTP/1.1`

Response

```
{
    "container_id": "b1862885ea3041c0a5e372d61191acdb0e609b3a0f056a2c1f8ec8698e1914ab",
    "description": "",
    "host": {
        "agent_key": "9f3dc3a9ca5444a89f071bb13052298f",
        "enabled": true,
        "hostname": "127.0.0.1",
        "id": 1,
        "last_updated": "2014-05-02T09:43:56.088857",
        "name": "docker-00",
        "port": 4243,
        "public_hostname": null,
        "resource_uri": "/api/v1/hosts/1/"
    },
    "id": 1,
    "is_running": true,
    "meta": {
        "Args": [],
        "Config": {
            "AttachStderr": false,
            "AttachStdin": false,
            "AttachStdout": false,
            "Cmd": [
                "/bin/bash"
            ],
            "CpuShares": 0,
            "Dns": null,
            "Domainname": "",
            "Entrypoint": null,
            "Env": [
                "APP_NAME=myapp",
                "APP_DOMAIN=myapp.com"
            ],
            "ExposedPorts": {
                "80/tcp": {
                }
            },
            "Hostname": "myapp.com",
            "Image": "base",
            "Memory": 0,
            "MemorySwap": 0,
            "Name": "myapp",
            "NetworkDisabled": false,
            "OnBuild": null,
            "OpenStdin": true,
            "PortSpecs": [],
            "StdinOnce": false,
            "Tty": true,
            "User": "",
            "Volumes": null,
            "VolumesFrom": "",
            "WorkingDir": ""
        },
        "Created": "2013-10-10T04:49:46.34718954Z",
        "Driver": "aufs",
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "Links": null,
            "LxcConf": null,
            "PortBindings": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "49161"
                    }
                ]
            },
            "Privileged": false,
            "PublishAllPorts": false
        },
        "HostnamePath": "/var/lib/docker/containers/a30aa78c8e349f2d269febcab4ee621231c4b0bbdaf1bfc659565d35a7f45e25/hostname",
        "HostsPath": "/var/lib/docker/containers/a30aa78c8e349f2d269febcab4ee621231c4b0bbdaf1bfc659565d35a7f45e25/hosts",
        "Id": "a30aa78c8e349f2d269febcab4ee621231c4b0bbdaf1bfc659565d35a7f45e25",
        "Image": "b750fe79269d2ec9a3c593ef05b4332b1d1a02a62b4accb2c21d589ff2f5f2dc",
        "NetworkSettings": {
            "Bridge": "docker0",
            "Gateway": "172.17.42.1",
            "IPAddress": "172.17.0.202",
            "IPPrefixLen": 16,
            "PortMapping": {
                "Tcp": {},
                "Udp": {}
            },
            "Ports": {
                "80/tcp": [
                    {
                        "HostIp": "0.0.0.0",
                        "HostPort": "49161"
                    }
                ]
            }
        },
        "Path": "/bin/bash",
        "ResolvConfPath": "/etc/resolv.conf",
        "State": {
            "ExitCode": 0,
            "FinishedAt": "0001-01-01T00:00:00Z",
            "Ghost": false,
            "Pid": 12908,
            "Running": true,
            "StartedAt": "2013-10-10T04:49:46.384891487Z"
        },
        "Volumes": {}
    },
    "protected": false,
    "resource_uri": "/api/v1/containers/1/",
    "synced": true
}
```

### DELETE /containers/\<id\>/
Delete a container

Request

`DELETE /containers/1/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

### GET /containers/\<id\>/stop/
Stop a container

Request

`GET /containers/1/stop/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

### GET /containers/\<id\>/restart/
Restart a container

Request

`GET /containers/1/restart/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

### GET /containers/\<id\>/destroy/
Destroy a container

Request

`GET /containers/1/destroy/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

## Applications

### GET /applications/
Get a list of applications

Request

`GET /applications/ HTTP/1.1`

Response

```
{
    "meta": {
        "limit": 20,
        "next": null,
        "offset": 0,
        "previous": null,
        "total_count": 1
    },
    "objects": [
        {
            "backend_port": "80",
            "containers": [
                "/api/v1/containers/1/"
            ],
            "description": "This is a test application",
            "domain_name": "api-test.example.com",
            "id": 1,
            "name": "api-test",
            "protocol": "http",
            "resource_uri": "/api/v1/applications/1/",
            "uuid": "9c1aa51e6ede40218ae42b30c7ce41ae"
        }
    ]
}
```

### POST /applications/
Create an application

Request

```
POST /applications/ HTTP/1.1
Content-Type: application/json

{
        "name": "api-test",
        "description": "This is a test application",
        "domain_name": "api-test.example.com",
        "backend_port": 80,
        "containers": [
            "/api/v1/containers/1/"
        ],
        "protocol": "http"
}
```

Response

```
HTTP/1.1 201 CREATED
Location: http://127.0.0.1:8000/api/v1/applications/1/
```

Response will contain newly created application object (same as for `GET /applications/<id>/`). 

### GET /applications/\<id\>/
Get application details

Request

`GET /applications/1/ HTTP/1.1`

Response

```
{
    "backend_port": "80",
    "containers": [
        {
            // same as for GET /containers/1/
        }
    ],
    "description": "This is a test application",
    "domain_name": "api-test.example.com",
    "host_interface": null,
    "id": 1,
    "name": "api-test",
    "protocol": "http",
    "resource_uri": "/api/v1/applications/1/",
    "uuid": "685360f1eff94360932ab02319f068a8"
}
```

### PUT /applications/\<id\>/
Update an application

Request

```
PUT /applications/1/ HTTP/1.1
Content-Type: application/json

{
        "name": "api-test",
        "description": "This is a test application",
        "domain_name": "api-test.example.com"
}
```

Response

```
HTTP/1.1 204 OK
```

### DELETE /applications/\<id\>/
Delete a application

Request

`DELETE /applications/1/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

## Hosts

### GET /hosts/
Get a list of hosts

Request

`GET /hosts/ HTTP/1.1`

Response

```
{
    "meta": {
        "limit": 20,
        "next": null,
        "offset": 0,
        "previous": null,
        "total_count": 1
    },
    "objects": [
        {
            "enabled": true,
            "hostname": "127.0.0.1",
            "id": 1,
            "name": "docker-00",
            "port": 4243,
            "resource_uri": "/api/v1/hosts/1/"
        }
    ]
}
```

### POST /hosts/
Create an host

Request

```
POST /hosts/ HTTP/1.1
Content-Type: application/json

{
        "name": "docker-01",
        "hostname": "docker-01.example.com",
        "port": 4243,
        "enabled": true
}
```

Response

```
HTTP/1.1 201 OK
```

### PUT /hosts/\<id\>/
Update an host

Request

```
PUT /hosts/1/ HTTP/1.1
Content-Type: application/json

{
        "name": "docker-02",
        "hostname": docker-02.example.com"
}
```

Response

```
HTTP/1.1 204 OK
```

### DELETE /hosts/\<id\>/
Delete a host

Request

`DELETE /hosts/1/ HTTP/1.1`

Response

`HTTP/1.1 204 OK`

