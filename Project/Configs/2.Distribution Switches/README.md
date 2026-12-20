# Distribution Layer

## Overview
## Technologies Used

- **Layer 3 Switching** – Provides routing and switching functionality.
- **Inter-VLAN Routing** – Connectivity between VLANs within a LAN.
- **HSRP (Hot Standby Router Protocol)** – Provides gateway redundancy.
- **EtherChannel** – Combines multiple physical links into a logical connection.
- **DHCP relay** – Provides automatic IP address assignment, along with DNS and the default gateway. DHCP relay helps with forwarding DORA messages to a DHCP server in a different subnet.


## Technology Use Cases

- **Layer 3 Switching** – Used to route traffic between different network segments efficiently without requiring an external router for every VLAN. In the topology, a multilayer switch is used for greater flexibility and future network scalability.

- **HSRP** – Provides gateway redundancy using a Virtual IP and Virtual MAC address. In case the active router goes down, the standby router takes over routing operations and becomes the active gateway.

- **OSPF** – Provides better scalability within the network and simplifies the process of adding routes to the enterprise network.

- **DHCP relay** – Automates the process of assigning network information, e.g., IP addresses, DNS servers, and the default gateway (in this case, for each separate VLAN in the topology). DHCP relay helps with forwarding DORA messages to a DHCP server in a different subnet.

- **EtherChannel** – Provides load balancing between DSWs and redundant physical connections.

## Show commands for **DSW1**

**Routing:**


![Routing Table](../../Diagrams/DSW1_RoutingTable.png)


**HSRP:**


![HSRP](../../Diagrams/DSW1_HSRP.png)

**Etherchannel:**


![Etherchannel](../../Diagrams/DSW1_Etherchannel.png)


## Show commands for **DSW2**

**Routing:**


![Routing Table](../../Diagrams/DSW2_RoutingTable.png)


**HSRP:**


![HSRP](../../Diagrams/DSW2_HSRP.png)

**Etherchannel:**


![Etherchannel](../../Diagrams/DSW2_Etherchannel.png)


## [Back to main project folder](https://github.com/Struzik-sec/Network-infrastructure-portfolio/tree/507830350f5e776dd5f75dad425f437a1252715f/Project/Configs) <--
