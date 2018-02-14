# Docker images

We used routers and switches running on Docker in order to reduce the Lab's burden on personal computers. This section covers how to build the images we will import ahead into GNS3.

## Open vSwitch

We changed the GNS3 Open vSwitch Docker image in order to set the controller to 10.10.10.254:6633 and the [_fail mode_](ovs-modes.md) to _secure_. With this changes, the switches will not forward packets unless they connect to a controller.

Run the following command inside the project root directory to build Open vSwitch Docker image:

```
docker build -t sd-rsix/ovs:latest containers-src/open-vswitch
```

## Routers

Containers are not supposed to change: they are supposed to be replaced, so the changes you do in a container will be lost when the container is destroyed (closing GNS3, for example). We could have used volumes to persist container's configuration changes, but to make them simpler and portable, they do not store anything but the configuration they were built with.

The commands below build all the router containers with the appropriate configuration. You will build them only once unless you want to change some configuration and make it persistent.

Buiding the first container takes a little longer because it downloads the base image.

Build one by one running the following Docker commands:

```
## Run the following commands in the same directory where this file is.

## Route Server
docker build -t sd-rsix/route-server:latest containers-src/route-server
##
## AS2906-b
docker build -t sd-rsix/as2906-b:latest containers-src/as2906-b
```

------------------------------------------

__Next step:__ [GNS3 configuration](gns3.md)
