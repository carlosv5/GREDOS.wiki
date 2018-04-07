# Floodlight scenario

***
this scenario deploy clients and cloud side except from the Banana Pi (physical). Uses Floodlight as SDN controllers. Beware of interfaces connections.

The purpose of this scenario is understands the concept of the Project using a complex SDN controller application developped in Java for Floodlight and the connections with Banana Pi Residential Gateway. It also addes the ManagementLayer code.

It is necessary to download the filesystem and place it in filesystems/rootfs_lxc64_sdn. [Add instrucctions to download filesystem]

In order to start this scenario, follow these commands:
* Create the scenario: `sudo vnx -f floodlight_scenario.xml -v -t`
* Configurate scenario: `sudo vnx -f floodlight_scenario.xml -x start-all`
* Up interfaces in clients:
     1. `sudo vnx -f floodlight_scenario.xml -x up-c1`
     1. `sudo vnx -f floodlight_scenario.xml -x up-c2`
     1. `sudo vnx -f floodlight_scenario.xml -x up-c3`
<<<<<<<<<<<<<<<TODO: HAY QUE AÑADIR ESTOS COMANDOS AL XML>>>>>>>>>>>>>>

When you create the scenario, vnx deploys the following architecture:
[Insert VNX show-map]

The VMs of the scenario are LXC and are:
* Cloud: has routing function in order to connect residential network with Internet and relays dhcp requests.
* dhcp: has DHCP function in order to give IP to clients in residential network.
* clients: residential network clients.

Configuration create VLANs (10 for user traffic and 200 for OpenFlow), configures and starts relay and dhcp servers, and starts floodlight controller and ManagementLayer application code.

Connection commands puts up eth1 interface in each client. This is an important step in order to application server code recognises the MAC of new clients. Then, you can give them permissions to communicate with AndroidClient.py application.

The following diagram explains better the scenario:
[Diagrama]

In the research Project, we develop this scenario using optical techonologies, it can be added as transport:
![Pox_nofiber](https://github.com/carlosv5/GREDOS/blob/master/img/fl_scenario_fiber.png )
