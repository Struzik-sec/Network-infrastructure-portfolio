# Access Layer

## Overview
- Each switch represents an access point for different VLANs. Switches connect end nodes to the Core/Distribution Layer, which handles Layer 3 traffic. The role of switches is to logically separate the Layer 2 network using VLANs, manage Layer 2 traffic, and provide security.
## Technologies Used

- **VLAN**
- **RSTP**

## Technology Use Cases

- **VLAN** - Provides logical segmentation of the network at Layer 2 and reduces broadcast domains, which is an effective way to reduce traffic within a VLAN.
- **RSTP** - Paired with its technology, it makes it impossible to create Layer 2 loops.

## Security Features

- Moving native VLAN to a different VLAN other than native 1.
- Creating a separate VLAN for unused switch ports for protection.
- Disabling DTP auto-negotiation.

# Show commands for ASW1:

VLAN:

![VLAN](../../Diagrams/VLAN_ASW1.png)

Interfaces:

![INT](../../Diagrams/VLAN_INT_ASW1.png)

Trunk:

![Trunk](../../Diagrams/VLAN_Trunk_ASW1.png)


## [Back to main project folder](https://github.com/Struzik-sec/Network-infrastructure-portfolio/tree/507830350f5e776dd5f75dad425f437a1252715f/Project/Configs) <--
