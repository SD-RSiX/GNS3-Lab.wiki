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
git clone git@github.com:SD-RSiX/GNS3-Lab.git
cd sd-rsix-lab

# Members of this project should use:
git clone git@github.com:SD-RSiX/GNS3-Lab.git
```

The links below will guide you through the next steps:

1. [Building Docker images](https://github.com/SD-RSiX/GNS3-Lab/wiki/Building-Docker-images)
2. [GNS3 configuration](https://github.com/SD-RSiX/GNS3-Lab/wiki/GNS3-configuration)
3. [Connecting to an OpenFlow controller](https://github.com/SD-RSiX/GNS3-Lab/wiki/Connecting-to-an-OpenFlow-controller)

If you jumped the last step or you don't intend to run an OpenFlow controller, you need to [configure the Open vSwitches to run on _standalone mode_](ovs-modes.md).

Press the "Run/Play" button.

__Important:__ After the Lab starts, click on any of the Cisco IOS Routers and select _Auto Idle-PC_ to reduce the burden of the Lab on your computer.


# Additional Information/Configuration

* [Open vSwitch Modes](ovs-modes.md): Running the Lab without a controller, as a regular network lab.
* [Managing Docker images (Quagga routers)](managing-docker.md): Updating the Docker-based routers / rebuilding images