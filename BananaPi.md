# Banana Pi configuration

***
It is really important to configure correctly the Banana Pi residential gateway. 

You have to download the ISO image and install it on the Banana Pi or download the Bananian OS and install the required things. [TODO-Upload image and configuration file]

Once installed, there is a script in [/root/config_bananapi.py](https://github.com/carlosv5/GREDOS/blob/master/openstack_scenario/scripts/bananapi/config_bananapi.py) to configure the system with a traffic VLAN ID and OpenFlow VLAN ID. When you have them, you only have to connect two adapters to the Banana Pi, eth1 must be the connection with WAN network, and eth2 the connection with clients. So, you must be careful to connect correctly the scenario.

When Pox controller is used, the network configuration of Banana Pi is the following:
<p align="center">
<img src="https://github.com/carlosv5/GREDOS/blob/master/img/pox_bananapi.png" width="50%">
</p>

When floodlight controller is used, the network configuration of Banana Pi is the following:
<p align="center">
<img src="https://github.com/carlosv5/GREDOS/blob/master/img/fl_bananapi.png" width="50%">
</p>

The main difference between them is that with Pox controller SDN, you have to manage the Traffic VLAN ID in Banana Pi OVS. With Floodlight, the controller teaches the OVS how to do it by itself.

In both of them, there is a backup pox controller running in Banana Pi to avoid the possiliby of losing connection between client's systems if the connection with controller is down.
  
