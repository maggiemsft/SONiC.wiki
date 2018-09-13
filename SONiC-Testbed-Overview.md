We are trying to build SONiC testbed as a standard, flexible, expandable and easy to duplicate and deploy test environment, we can build and run the same tests across the community. We are using high performance server to create virtual routers and virtual machines that could compose a virtual network through tap interfaces and use fanout switches Layer2 VLAN to connect the virtual network to SONiC DUT to perform some basic system and dataplane integration and validation tests.  

## SONiC testbed required hardware components:
* High performance servers to set up VMs and dockers to deploy virtual network topologies for test SONiC OS image
* Layer2 switches which running SONiC OS images to have a testbed connections which are dynamically configurable
  * root fanout
  * leaf fanout
* SONiC Device Under Test (DUT): hardware switches which are running SONiC OS.
* Lab supporting infrastructure for testbed, like HTTP Server, DHCP Server, Syslog Server, Docker registry server, management switches…




![](https://github.com/maggiemsft/SONiC/blob/gh-pages/images/sonic-tb.jpg)



## Understand SONiC testbed basic principles

Above figure is an illustration of SONiC testbed for ONE SONiC DUT.
 
- Each testbed has one fanout switch for distribution of server virtual network topologies. Root fanout switch connects leaf fanout switches and testbed servers. Each root fanout ports is a 802.1Q trunk port.

- Every leaf fanout switch has one uplink port connects to root fanout switch. Each leaf fanout switch DUT facing port has a unique vlan tag as access mode for every connected DUT port.
 
- Every SONiC DUT port is connected to leaf fanout switches, every DUT’s front panel ports are expected to  connect to fanout switches. You may have as many fanout switches to connect multi SONiC DUTs as you want,  as long as you have enough uplink ports on root fanout switch. If one fanout leaf switch does not have enough ports for one SONiC DUT, more than one fanout switches can be used to connect to one DUT.
 
- Any testbed server can access any DUT port by sending a packet with the port vlan tag (root fanout switch should have this vlan number enabled on the server trunk)

- Test Server is a high performance server with large disk space and lots of memory. With the testbed topology scripts/playbook, it can create lots of VMs and ptf dockers to form multiple virtual networks to run SONiC test cases.

- Lab management network: You could have one flat lab management network or you may have different network subnets in your lab SONiC testbed, the principle is you have to have a every components (VMs, ptf dockers, SONiC DUTs, Test servers, supporting servers) reachable in whole testbed environment.

-  SONiC testbed and test cases are built based on Ansible playbook and some scripts.  To run testbed deployment and test cases, you will need a SONiC management docker ```sonic-mgmt``` as a prebuilt integrated execution environment to avoid utility and library versions incompatibility. 

- There are some supporting servers need to be in the lab testing infrastructure for the whole testbed function and running test cases properly. These servers can be served from one server or from different servers depend on your  lab management.

  - DHCP Server: at boot time, SONiC switch is using ONIE for the image installation from the bare metal switch. If you don’t have DHCP server to serve the IP address assignment, then SONiC management interface won’t be reachable from network and cannot install images through Network boot.
Some of the SONiC installer test also depends on this feature to have ONIE reachable for image installation. 
 
  - HTTP Server: SONiC ONIE image install only support image link from HTTP protocol. This HTTP server is served as image repository for ONIE install. 
Without HTPP Server, you cannot successfully install some image through Network. 

  - Docker Registry server: All our virtual network topology are build based on containerized docker image. You may consider to have a local docker registry  server to serve all your docker image requirement. We also hosted a docker registry server in Azure for just download our built docker image from repo github.com/azure/sonic-buildimage. 

  - Syslog server: This is not required, but better have a syslog server in lab could have a history of all SONiC DUT’s syslog to track back later. 	

