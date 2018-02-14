Here you find all the information you need to build/configure and run the Lab. Don't forget to check the section "Additional Information/Configuration".


# Requirements

* [GNS3 1.5+](https://www.gns3.com)
* [Docker](https://www.docker.com/)
* [Docker Compose](https://docs.docker.com/compose/)
* Cisco IOS 3725 version 12.4(15)T7 image

The Lab is based on GNS3, Docker, [Quagga](http://www.nongnu.org/quagga/), and [Open vSwitch](http://openvswitch.org/). Quagga and Open vSwitch run on Docker containers, so there is no need to install them on your machine. You do need a Cisco IOS 3725 version 12.4(15)T7 image (c3725-adventerprisek9-mz124-15) - it requires a license, and we can not provide it; you need to get it on your own.


# Building the Lab

Firstly, clone the repository to your machine running:

```
# Project members/developers:
git clone git@github.com:SD-RSiX/GNS3-Lab.git
cd GNS3-Lab/

# Users
git clone git@github.com:SD-RSiX/GNS3-Lab.git
cd GNS3-Lab/
```

The links below will guide you through the next steps:

1. [Building Docker images](https://github.com/SD-RSiX/GNS3-Lab/wiki/Building-Docker-images)
2. [GNS3 configuration](https://github.com/SD-RSiX/GNS3-Lab/wiki/GNS3-configuration)

If you intend to run this lab with an OpenFlow controller, follow to [Connecting to an OpenFlow controller](https://github.com/SD-RSiX/GNS3-Lab/wiki/Connecting-to-an-OpenFlow-controller) page. Otherwise you may [configure the OVS switches to run as a normal L2 switches](https://github.com/SD-RSiX/GNS3-Lab/wiki/Open-vSwitch-Modes). The [SD]RSiX Controller also provides an app to [configure the switches to run as normal L2 switches](https://github.com/SD-RSiX/Controller#running).

# Running

Press the "Run/Play" button in GNS3.

__Important:__ After the Lab starts, click on any of the Cisco IOS Routers and select _Auto Idle-PC_ to reduce the burden of the Lab on your computer.


# Additional Information/Configuration

* [Open vSwitch Modes](https://github.com/SD-RSiX/GNS3-Lab/wiki/Open-vSwitch-Modes): Running the Lab without a controller, as a regular network lab.
* [Managing Docker images (Quagga routers)](https://github.com/SD-RSiX/GNS3-Lab/wiki/Managing-Docker-images): Updating the Docker-based routers / rebuilding images
