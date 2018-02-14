# Changing Open vSwitches operating mode

Open vSwitch has two different _fail mode_ configuration:

 * __standalone__: in this mode, the switch forwards packets normally regardless it connects or not to a controller. If connected to a controller, the switch processes the packets against flow entries before the normal switching.
 * __secure__: in secure mode, the switch only forwards packets based on flow entries. It does not connect to a controller or if a controller connection goes down the packets will be forwarded based on the existing flow entries until they expire; if the switch can not get any flow entry packets will not be forwarded.

The images built for the Lab operate in _secure mode_ by default, but it can be changed running the commands below. Remember that changing the container does not change the image, so if you close GNS3 it removes containers and it will restore them to the original state when it opens the Lab again.

```
## change fail mode to 'standalone'
ovs-vsctl set-fail-mode br0 standalone

## change fail mode to 'secure'
ovs-vsctl set-fail-mode br0 secure
```
