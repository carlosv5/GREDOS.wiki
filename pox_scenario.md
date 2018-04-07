# Pox scenario

***
This scenario deploy clients and cloud side except from the Banana Pi (physical). Uses Pox as SDN controllers. Beware of interfaces connections.

The purpose of this scenario is understands the concept of the Project with a simple SDN controller as Pox.

It is necessary to download the filesystem and place it in filesystems/rootfs_lxc64_sdn. [Add instrucctions to download filesystem]

In order to start this scenario, follow these commands:
* Create the scenario: `sudo vnx -f pox_scenario.xml -v -t`
* Configurate scenario: `sudo vnx -f pox_scenario.xml -x start-all`
* Connect clients:
     1. `sudo vnx -f pox_scenario.xml -x connect-c1`
     1. `sudo vnx -f pox_scenario.xml -x connect-c2`
     1. `sudo vnx -f pox_scenario.xml -x connect-c3`

When you create the scenario, vnx deploys the following architecture:
[Insert VNX show-map]

The VMs of the scenario are LXC and are:
* Cloud: has routing function in order to connect residential network with Internet.
* dhcp: has DHCP function in order to give IP to clients in residential network.
* clients: residential network clients.

Configuration create VLANs (10 for user traffic and 200 for OpenFlow), configures and starts dnsmasq server and starts pox controller in cloud.

Connection commands puts up eth1 interface in each client and requests an IP to dhcp server.

The following diagram explains better the scenario:
![Pox_nofiber](https://github.com/carlosv5/GREDOS/blob/master/img/pox_scenario_nofiber.png)

In the research Project, we develop this scenario using optical techonologies, it can be added as transport:
![Pox_nofiber](https://github.com/carlosv5/GREDOS/blob/master/img/pox_scenario_fiber.png)