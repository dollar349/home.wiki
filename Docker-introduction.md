# Docker Engine
Docker Engine is a client-server application with these major components:
* A server which is a type of long-running program called a daemon process (the dockerd command).

* A REST API which specifies interfaces that programs can use to talk to the daemon and instruct it what to do.

* A command line interface (CLI) client (the docker command).
[[pic/docker_engine.png]]  
The CLI uses the Docker REST API to control or interact with the Docker daemon through scripting or direct CLI commands. Many other Docker applications use the underlying API and CLI.

Ref: [[Ubuntu16-install-docker]]

# Container VS VirtualMachine
#### Containers  
Containers are an abstraction at the app layer that packages code and dependencies together. Multiple containers can run on the same machine and **share the OS kernel** with other containers, each running as isolated processes in user space. Containers take up less space than VMs (**container images are typically tens of MBs in size**), can handle more applications and require fewer VMs and Operating systems.

#### VIRTUAL MACHINES
Virtual machines (VMs) are an abstraction of physical hardware turning one server into many servers. The hypervisor allows multiple VMs to run on a single machine. Each VM includes a **full copy of an operating system**, the application, necessary binaries and libraries - **taking up tens of GBs**. VMs can also be **slow to boot**.

[[pic/CoVsVm.png]]
# Docker Components
* **IMAGES**  
  Docker images are **read-only templates** with instructions to create a docker **container**. Docker image can be pulled from a Docker hub and used as it is, or you can add additional instructions to the base image and create a new and modified docker image. You can create your own docker images also using a dockerfile. Create a `dockerfile` with all the instructions to create a container and run it; it will create your custom docker image.

* **Docker registries**  
  A Docker registry stores Docker images. Docker Hub is a public registry that anyone can use, and Docker is configured to look for images on [Docker Hub](https://hub.docker.com/) by default. 

* **CONTAINERS**  
  After you run a docker image, it creates a docker container. All the applications and their environment run inside this container. You can use Docker API or CLI to start, stop, delete a docker container.

[[pic/docker_components.png]]

# Docker command
### Pull / Push image from Registry(default is [Docker Hub](https://hub.docker.com/) )
* `docker pull`  
  Pull an image or a repository from a registry
  ```
  $ docker pull [OPTIONS] NAME[:TAG|@DIGEST]
  ```
* `docker push`  
  Push an image or a repository to a registry
  ```
  $ docker push [OPTIONS] NAME[:TAG]
  ```  
### Create container command  
* `docker run`  
The docker run command first creates a **writeable container** layer over the specified image, and then starts it using the specified command.

  ```
  $ docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
  ```  

  **frequently used options**  
  * `--name` 
    give this container a name, this name is unique.
  * `-i`
    Keep STDIN open even if not attached
  * `-t`
    Allocate a pseudo-TTY
  * `-d`
    Run container in background
  * `-p`
    Published ports  
    for example  `-p 8080:80`   
    map TCP port 80 in the container to port 8080 on the Docker host.  
  * `-v` VOLUME (shared filesystems)  
    `-v  ${host directory}:${container directory}`
  * `--dns` The IP address of a DNS server
  * `--privileged=true` Full container capabilities 

ref : [docekr run](https://docs.docker.com/engine/reference/run/)  


### **docker exec**  
   send the command to docker  
   CMD: `docker exec <container> <command>`   
   **_container_** is your `container id` or `name`

### List commnad
* show running containers
  * `docker ps`  
  * `docker container ls`
* show all containers
  * `docker ps -a`
  * `docker container ls -a`
* show local images
  * `docker images`


### Manager command
* stop container  
  `docker stop ${CONTAINER_NAME}`    
  `docker container stop ${CONTAINER_NAME}`   
* start container   
  `docker start ${CONTAINER_NAME}`  
  `docker container start ${CONTAINER_NAME}`  
* delete container (container must be stop)    
  `docker rm ${CONTAINER_NAME}`  
  `docker container rm ${CONTAINER_NAME}` 
* delete local image  
  `docker image rm ${REPOSITORY}:${TAG}`

### Package command
* Docker commit (container to image)
  ```
    docker commit \
       -a "user name" \
       -m "message" \
       <container id or name> \
       <repository name>:<tag>
  ```
* Save an image to a tar-ball
  ```
  docker save myjenkins > myjenkins.tar
  ```
* Load an image from a tar-ball
  ```
  docker load < myjenkins.tar
  ```

#### Docker Container Auto Start
* When call docker run add **--restart=always**
  ```
  docker run -i -t -d -p 8443:443 --restart=always turnkeylinux/phplist-13.0
  ```
* If alredy running 
  ```
  docker container update --restart=always <container id or name>
  ```

# Create a container
Create container names `myUbuntu18` from the image **ubuntu:18.04** and mount my home to container
```
docker run --name myUbuntu18 -ti \
           --net=host \
           --privileged=true \
           -v /home/${USER}:/home/${USER}_ub18 \
           ubuntu:18.04 \
           /bin/bash
```
* detach this container
  ```
  ^p^q
  ```
* execute command from container
  ```
  docker exec myUbuntu18 [COMMAND]
  ```
* attach container
  ```
  docker attach myUbuntu18
  ```
* stop/start the container
  ```
  docker container stop/start myUbuntu18
  ```
* delete the container
  ```
  docker container rm myUbuntu18
  ```

# Run docker application 
* [Install Jenkins by docker image](https://ghe.int.vertivco.com/dowang/home/wiki/Jenkins-Install#install-jenkins-by-docker-image)  
* [Setup ubuntu 18 into docker](https://ghe.int.vertivco.com/dowang/home/wiki/Setup-ubuntu-18-into-docker)  
* [[Gitlab CI build]]

# Dockerfile (Build an image) 
ubuntu18 dockerfile example: 
```dockerfile
# This dockerfile uses the ubuntu18 image

FROM ubuntu:18.04
MAINTAINER Dollar,Wang , dollar.wang@vertivco.com

# Update package infos first
RUN apt-get update

RUN apt-get install -y tzdata
RUN apt-get install -y ssh python python3 python3-pip python3-pexpect python3-git python3-jinja2 net-tools iputils-ping
RUN apt-get install -y build-essential libsdl1.2-dev texinfo gawk chrpath diffstat git 
RUN apt-get install -y locales lsb-core wget bash curl autoconf automake sed tftpd sudo vim nfs-kernel-server nfs-common dos2unix tree apt-file
RUN apt-get install -y git-core unzip gcc-multilib socat cpio xz-utils debianutils libegl1-mesa pylint3 xterm

RUN apt-get upgrade

# Set the locale, else yocto will complain
RUN locale-gen en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US:en
ENV LC_ALL en_US.UTF-8

# Force update /etc/default/locale
RUN echo 'LANG="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_NUMERIC="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_TIME="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_MONETARY="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_PAPER="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_NAME="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_ADDRESS="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_TELEPHONE="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_MEASUREMENT="en_US.UTF-8"' >> /etc/default/locale
RUN echo 'LC_IDENTIFICATION="en_US.UTF-8"' >> /etc/default/locale

# make /bin/sh symlink to bash instead of dash
RUN echo "dash dash/sh boolean false" | debconf-set-selections
RUN DEBIAN_FRONTEND=noninteractive dpkg-reconfigure dash

RUN echo 'ALL ALL = (ALL) NOPASSWD: ALL' >> /etc/sudoers
RUN useradd -ms /bin/bash runner
RUN adduser runner sudo
USER runner
WORKDIR /home/runner
CMD ["/bin/bash"]
```
* FROM: Specifc image
* WORKDIR: default work directory
* CMD: execute command when start this container (overwrite)
* ENTRYPOINT: set the image’s main command  
     

Build cmd:  
```
docker build -t "your-name/image-name" .
```
* [使用Dockerfile建置](https://peihsinsu.gitbooks.io/docker-note-book/content/docker-build.html)  
* [Dockerfile command](https://www.jinnsblog.com/2018/12/docker-dockerfile-guide.html)
* [CMD vs ENTRYPOINT](https://aws.amazon.com/cn/blogs/china/demystifying-entrypoint-cmd-docker/)

# Linux Namespaces
Docker uses a technology called namespaces to provide the isolated workspace called the container. When you run a container, Docker creates a set of namespaces for that container.

These namespaces provide a layer of isolation. Each aspect of a container runs in a separate namespace and its access is limited to that namespace.

Docker Engine uses namespaces such as the following on Linux:

* The **pid** namespace: Process isolation (PID: Process ID).
* The **net** namespace: Managing network interfaces (NET: Networking).
* The **ipc** namespace: Managing access to IPC resources (IPC: InterProcess Communication).
* The **mnt** namespace: Managing filesystem mount points (MNT: Mount).
* The **uts** namespace: Isolating kernel and version identifiers. (UTS: Unix Timesharing System).

| name        | macro   |  isolated part  |
| --------   | -----  | :----  |
| PID    | CLONE_NEWPID  | Process IDs (since Linux 2.6.24) |
| Network | CLONE_NEWNET  | network device interfaces, IPv4 and IPv6 protocol stacks, IP routing tables, firewall rules, the /proc/net and /sys/class/net directory trees, sockets, etc (since Linux 2.6.24) |
| IPC     | CLONE_NEWIPC  | System V IPC, POSIX message queues (since Linux 2.6.19) |
| Mount   | CLONE_NEWNS | Mount points (since Linux 2.4.19) |
| UTS     | CLONE_NEWUTS  | Hostname and NIS domain name (since Linux 2.6.19) |
| User    | CLONE_NEWUSER  | User and group IDs (started in Linux 2.6.23 and completed in Linux 3.8) |
| Cgroup   | CLONE_NEWCGROUP  | Cgroup root directory (since Linux 4.6) |

### Namespace command
* **lsns**   
  List system namespaces.

* **nsenter**  
  Run a program with namespaces of other processes.

* Get docker container's PID
  ```
  docker inspect -f {{.State.Pid}} ${Container NAME}
  ```

# Reference 
* [[Porting container in Cobra]]  
* [Run container in cobra zynqmp QEMU](https://ghe.int.vertivco.com/ETA/Cobra/wiki/Run-container-in-cobra-zynqmp-QEMU)