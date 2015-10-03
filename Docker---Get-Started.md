
This week I've started exploring _Docker_. I've collected this notes from _Docker site_.


### Introduction

- Unlike hypervisor virtualization, where one or more independent machines run virtually on physical hardware via an intermediation layer
- containers instead run in user space on top of an operating system’s kernel.
- container virtualization is often called operating system-level vertualization.
- Docker is open-source engine that automates the deployment of applications into containers.
- It is designed to provide a lightweightand fast environment in which to run your code as well as an efficient workflow to get that code from your laptop to your test environment and then into production.


### Docker Components

- The docker client-server
- _Docker container_ - is a striped-to-basics version of linux operating system. Container is running & execution aspect of Docker.
- _Docker Image_ - Images are building block of Docker world. You launch container from image. Images are building or packing aspect of Docker.

### Why should we care about Docker?
- Local developers can build, run, and share Docker containers.
- Running stand-alone services and applications consistently across multiple environments.
- Building a multi-user Platform-as-a-Service (PAAS) infrastructure.
- Providing lightweight stand-alone sandbox environments for developing, testing, and teaching technologies

### Technical Component
- Linux kernel namespaces, which provide isolation for filesystems, processes,and networks.
- Filesystem isolation: each container is its own root filesystem.
- Process isolation: each container runs in its own process environment.
- Network isolation: separate virtual interfaces and IP addressing between containers.
- Resource isolation and grouping: resources like CPU and memory are allocated individually to each Docker container using the cgroups, or control groups, kernel feature.

### Installation
We can see the docker installation process at [Docker site](http://docs.docker.com/linux/started/).

We can confirm that docker is installed and runnning with following command

```bash
$ sudo docker info
```

### Docker User Interface Application
- Shipyard
- DockerUI
- Kitematic

### Getting Started

#### Running First Container

The `docker run` command is used for launch any container in Docker.

_**Syntax**_
> `docker run <image_name> [<command>]`

_NOTE -_ if image isn't there, then docker pull it from hub.

```bash
# Example
$ docker run -i -t ubuntu /bin/bash
```

_WHERE_,
	-i flag interactive container
 	-t  flag creates a pseudo-TTY that attach stdin & stdout To detach the tty without existing the shell, use sequence Ctrl-p + Ctrl-q

We can find full list of the available docker run flag with command `docker help run`.

If everything went well, we can see below shell terminal.
```bash
root@@57496d97bc0e:/# 
```

Docker has added a host entry for our container with ip address. We can verify it with following command.

```bash
root@@57496d97bc0e:/# cat /etc/hosts
```

###### Container Naming
Docker will generate a random name for each container we create. If we want to specify the name, then we can use `--name` flag in `docker run` command.
```bash
$ docker run --name "my_container" -i -t ubuntu /bin/bash
```
##### Container Start/Attach/STOP

```bash
# start previously created container my_container
$ docker start my_container

# stop the container
$ docker stop my_container

# attaching to existing container
$ docker attach my_container

```

##### Damonized Container
We can also creaet longer-running containers. Damonized container don't have interactive session and are ideal for running applications & services.




#### Docker Cli - Command

```bash

# Will display running container
$ docker ps

# will display running & stopped container
$ docker ps -a

# Fetches the logs of a container
$ docker logs my_container

# Delete the container
$ docker rm container-name  --- or container-id

```


