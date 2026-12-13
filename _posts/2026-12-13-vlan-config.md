---
title: HowTo | Configure a Cisco Switch with VLANs
date: 2026-12-07 21:31:00 -0400
categories: [Networking, Notes]
tags: [notes, vlans, networking]  # TAG names should always be lowercase   
image: 
  path: /assets/img/networking/vlans_config.png
---
## VLAN Creation Commands

> The maximum VLANs that can be accomodated are 4096 because the VLAN tag is a 12bit value. <br>

> Another note: VLAN info is saved in Flash memory which is being saved all the time. We do not need to run `copy run start` to save the VLAN information. 

|Use| Command|
|---| ----|
|Enter Global config mode | `Switch# config terminal` |
|Create a VLAN with a valid ID number|`Switch(config)# vlan` ***vlan-id***|
|Add a name to the VLAN| `Switch(config-vlan)# name` ***vlan-name***|
|Return to the privilged EXEC mode|`Switch(config-vlan)# end` |

Example:
```
S1# configure terminal
S1(config)# vlan 20
S1(config-vlan)# name student
S1(config-vlan)# end
```

> You can bulk create vlans by the following comman `vlan 100,102,105`. This would create all these VLANS by one line.

## Assigning the ports to the VLANS

|Use| Command |
|--- | --- |
|Enter Global config mode | `Switch# config terminal` |
|Enter interface config mode | `Switch(config)# interface` ***interface-id*** |
|Set the port to access mode | `Switch(config-if)# interface` ***interface-id*** |
|Set the port to access mode | `Switch(config-if)# switchport mode access ` |
|Set the port to access mode | `Switch(config-if)# switchport access vlan ` ***vlan-id*** |
|Return to the privilged EXEC mode|`Switch(config-vlan)# end` |


<u>VLAN Port Assignment Example:</u>

```
S1# configure terminal
S1(config)# interface fa0/6
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 20
S1(config-if)# end
```

> Packet Tracer to practice is 3.3.12

## VLAN Trunks
Configuration Commands

| Use | Command |
| ---- | ----- |
|Enter global config mode | `Switch# config terminal ` |
|Enter interface config mode | `Switch# interface fa0/1 ` |
| Set the port to permanent trunking mode | `Switch(config-if)# switchport mode trunk` |
|Set the native VLAN to something other than VLAN 1(best practice)| `Switch(config-if)# switchport trunk native vlan 88 ` |
|Specify the list of VLANs allowed over that Trunk | `Switch(config-if)# switchport trunk allowed vlan 10,20,30 ` |
|Return to the privilged EXEC mode|`Switch(config-if)# end` |

<u>Example config:</u>
```
S1(config)# interface fastEthernet 0/1
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 99
S1(config-if)# switchport trunk allowed vlan 10,20,30,99
S1(config-if)# end
```

> Packet tracer to practice 3.4.5

## Dynamic Trunking Protocol

A propreitary cisco protocol that lets them negotiate trunking with a neighboring device. 

Turn off DTP if cisco switch is connected to a device from another vendor that does not support DTP.

In order to support trunk link to a device that is not a cisco network device and does not support DTP framem. Configure the switch as:

```
S1(config-if)# switchport mode trunk
S1(config-if)# switchport nonegotiate
```

To enable DTP again use the following command:

```
S1(config-if)# switchport mode dynamic auto
```

## Inter-VLAN Routing

First you segregated the networking by putting the devices in separata `VLANS`. <br>
But they also need to communicate with each other.
This is where `inter-VLAN` routing steps in.

> A layer 2 can only segment the network. <br>
You need to have a `Layer 3` device such as a router or a Layer 3 switch to provide the routing services.

**<u>There are 3 inter-VLAN routing options:</u>** <br>
- **Legacy inter-VLAN routing**: A legacy solution. Does not scale well.
- **Router-on-a-stick**:This is an acceptable solution for a small to medium-sized network
- **Layer 3 switching using SVIs(switched virtual interfaces)**: Most scalable solution for medium to large organizations.
<br>

### Legacy Inter-VLAN routing

This basically meant that your router needed to have physical interfaces for each VLAN you created on your switch. <br>
The more the VLANS the more the physical interfaces needed.

### Router-on-a-Stick Inter-VLAN Routing

A Cisco IOS router Ethernet interface is configured as an `802.1Q` trunk and connected to a trunk port on a Layer 2 switch. <br>Specifically, the router interface is configured using subinterfaces to identify routable VLANs.

You take 1 physical interface on a cisco router. <br>
Divide using software.
- Subinterfaces are configured in software on a router. 
- Each subinterface is independently configured with an IP address and VLAN assignment. 
- Subinterfaces are configured for different subnets that correspond to their VLAN assignment. This facilitates logical routing.

#### Configuration
**Configure the Switch first:**
- Step 1. Create and name the VLANs.

```
S1(config)# vlan 10
S1(config-vlan)# name LAN10
S1(config-vlan)# exit
S1(config)# vlan 20
S1(config-vlan)# name LAN20
S1(config-vlan)# exit
S1(config)# vlan 99
S1(config-vlan)# name Management
S1(config-vlan)# exit
S1(config)#
```

- Step 2. Create the management interface.

```
S1(config)# interface vlan 99
S1(config-if)# ip add 192.168.99.2 255.255.255.0
S1(config-if)# no shut
S1(config-if)# exit
S1(config)# ip default-gateway 192.168.99.1
S1(config)#
```

- Step 3. Configure access ports.

```
S1(config)# interface fa0/6
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 10
S1(config-if)# no shut
S1(config-if)# exit
S1(config)#
```

- Step 4. Configure trunking ports.

```
S1(config)# interface fa0/1
S1(config-if)# switchport mode trunk
S1(config-if)# no shut
S1(config-if)# exit
S1(config)# interface fa0/5
S1(config-if)# switchport mode trunk
S1(config-if)# no shut
S1(config-if)# end
```

#### Subinterface Configuration

This implementation requires us to setup a subinterface for each VLAN created.

Each subinterface is configured with the following 2 commands:
- **<u>encapsulation dot1q vlan_id [native]</u>** - This command configures the subinterface to respond to 802.1Q encapsulated traffic from the specified vlan-id. The native keyword option is only appended to set the native VLAN to something other than VLAN 1.
- ip address ***ip-address subnet-mask*** - This command configures the IPv4 address of the subinterface. This address typically **serves** as the **default gateway** for the identified VLAN.

After you configure the subinterface, use the `no shutdown` command to enable the physical interface. 

```
R1(config)# interface G0/0/1.10
R1(config-subif)# description Default Gateway for VLAN 10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip add 192.168.10.1 255.255.255.0
R1(config-subif)# exit
R1(config)#
R1(config)# interface G0/0/1.20
R1(config-subif)# description Default Gateway for VLAN 20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip add 192.168.20.1 255.255.255.0
R1(config-subif)# exit
R1(config)#
R1(config)# interface G0/0/1.99
R1(config-subif)# description Default Gateway for VLAN 99
R1(config-subif)# encapsulation dot1Q 99
R1(config-subif)# ip add 192.168.99.1 255.255.255.0
R1(config-subif)# exit
R1(config)#
R1(config)# interface G0/0/1
R1(config-if)# description Trunk link to S1
R1(config-if)# no shut
R1(config-if)# end
```

**Packet Tracer File**





### Inter-VLAN Routing on a Layer 3 Switch

SVI(Switched Virutal Interfaces) perform the rounting here, the SVI performs the same functions for the VLAN as a router interface would.

**<u>Advantages of this implementation:</u>**

|Benefit| Reason |
| :----- | :----- |
|Much Faster | because everything is hardware switched and routed |
|Less Cables | no need for external links from the switch to the router for routing. |
| No bandwidth limitation | Layer 2 EtherChannels can be used as trunk links between the switches to increase bandwidth |
| Lower Latency | data does not need to leave the switch in order to be routed to a different network |

> Only disadvantage is that Layer 3 switches are more expensive. 💰

#### Configuration

- Step 1. Create the VLANs.

```
D1(config)# vlan 10
D1(config-vlan)# name LAN10
D1(config-vlan)# vlan 20
D1(config-vlan)# name LAN20
D1(config-vlan)# exit
D1(config)#
```

- Step 2. Create the SVI VLAN interfaces. The IP addresses that are configured will serve as the default gateways to the hosts in the respective VLANs

```
D1(config)# interface vlan 10
D1(config-if)# description Default Gateway SVI for 192.168.10.0/24
D1(config-if)# ip add 192.168.10.1 255.255.255.0
D1(config-if)# no shut
D1(config-if)# exit
D1(config)#
D1(config)# int vlan 20
D1(config-if)# description Default Gateway SVI for 192.168.20.0/24
D1(config-if)# ip add 192.168.20.1 255.255.255.0
D1(config-if)# no shut
D1(config-if)# exit
```

- Step 3. Configure access ports.

```
D1(config)# interface GigabitEthernet1/0/6
D1(config-if)# description Access port to PC1
D1(config-if)# switchport mode access
D1(config-if)# switchport access vlan 10
D1(config-if)# exit
D1(config)#
D1(config)# interface GigabitEthernet1/0/18
D1(config-if)# description Access port to PC2
D1(config-if)# switchport mode access
D1(config-if)# switchport access vlan 20
D1(config-if)# exit
```

- Step 4. Enable IP routing.

Finally, enable IPv4 routing with the ip routing global configuration command to allow traffic to be exchanged between VLANs 10 and 20. This command must be configured to enable inter-VAN routing on a Layer 3 switch for IPv4.

```
D1(config)# ip routing
D1(config)#
```
