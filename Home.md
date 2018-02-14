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
git clone https://arbiza@bitbucket.org/sd-rsix/sd-rsix-lab.git
cd sd-rsix-lab

# People in developers team should use:
git clone git@bitbucket.org/sd-rsix/sd-rsix-lab.git
```

The links below will guide you through the next steps:

1. [Building Docker images](docker-images.md)
2. [GNS3 configuration](gns3.md)
3. Optional: [Connecting an OpenFlow controller](controller.md)

If you jumped the last step or you don't intend to run an OpenFlow controller, you need to [configure the Open vSwitches to run on _standalone mode_](ovs-modes.md).

Press the "Run/Play" button.

__Important:__ After the Lab starts, click on any of the Cisco IOS Routers and select _Auto Idle-PC_ to reduce the burden of the Lab on your computer.


# Additional Information/Configuration

* [Open vSwitch Modes](ovs-modes.md): Running the Lab without a controller, as a regular network lab.
* [Managing Docker images (Quagga routers)](managing-docker.md): Updating the Docker-based routers / rebuilding images