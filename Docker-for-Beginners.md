## Docker explained in 1 line

A Docker image is like a virtual machine image.

A running instance of a Docker image is known as a Docker container. 

You could think of a Docker container as a virtual machine instance with almost no performance overhead. 

## Quick Concepts
### Image
Think of it as a Virtual Machine Image, but has no operating system shipped with it.
### Container
A runtime instance of an image.

## Install Docker runtime
### Installers
1. for Mac: https://download.docker.com/mac/stable/Docker.dmg
1. for Windows: https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe
1. for Linux, please refer to this [link](https://docs.docker.com/engine/installation/)

### Test if it's properly installed
Open 'Terminal'(Mac) or 'Commandline'(Windows), type the command `docker` to see if it pops help message like

``` text
$ docker

Usage:	docker COMMAND

A self-sufficient runtime for containers

Options:
...
```
if you see the message like this, you are good to go.

## Usage
### To deploy and run an image
`docker run paddlepaddle/paddle:0.10.0rc2`

where `paddlepaddle/paddle` is the image id in dockerhub, `0.10.0rc2` is the tag name of the image

### To deploy, run an image and interact with it via command line
`docker run -t paddlepaddle/paddle:0.10.0rc2`

where `-t` means keeping the instance in the foreground and interact with it like you logged in a remote machine.

### To deploy, run, interact and also mount a local folder into it
`docker run -t -v /foo:/bar paddlepaddle/paddle:0.10.0rc2`

where `-v /foo:/bar` means mounting your local machine's folder '/foo' to container's '/bar' path

### To deploy, run, interact, mount, and forward a host port to container's
`docker run -t -v /foo:/bar -p 80:8080  paddlepaddle/paddle:0.10.0rc2`

where `-p 80:8080` means any request to host's 80 port will be forwarded to container's 8080 port.

### To list all containers running
`docker ps`. if you need to list containers in 'stopped' state, use `docker ps -a`.

### To stop a container
`docker stop 591a09a8a5be`

where `591a09a8a5be` is the container id which you can find from `docker ps`.

if `docker stop` is not powerful enough, try `docker kill`

### To restart a container
`docker restart 591a09a8a5be`

where `591a09a8a5be` is the container id.

# Other documentation
https://docs.docker.com/ .