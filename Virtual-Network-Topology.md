As we mentioned earlier, we are using high performance servers to create virtual network routers and virtual Linux machines, then use virtual vSwitch to establish a virtual network through tap interfaces, then use fanout switches layer2 VLAN to connect the virtual network to SONiC DUT.


Before we start to go deep in virtual topology, here are some terminologies we are going to use when we talk about how to set up virtual topology:


- PTF: PTF is the abbreviation of open source project “Packet Test Framework”, PTF is a Python based dataplane test framework. It is based on unittest, which is included in the standard Python distribution. PTF docker is a docker built for running ptf which is focus on dataplane testing. SONiC testbed virtual network is using ptf as a packer generator and capture tool in test cases. Detailed please see [PTF](https://github.com/p4lang/ptf)


- VM: Here VM in sonic testbed is refer to virtual machines in testing servers running vEOS operating system from Arista Networks. It’s a virtual EOS switch/router that is part of the virtual test network.

## Test Server

Test server is place where virtual network topology created and connected to SONiC DUT. The testbed server has 2 network ports:
  - Trunk port (Mellanox MT27700 Family CX4) to root fanout switch
  - Server management port connecting to management network to manage the server, VMs and PTF containers on the server

Following figure is what's inside a test server that we use to setup virtual network and virtual topology.  

***

![](https://github.com/maggiemsft/SONiC/blob/gh-pages/images/sonic-server.jpg)


***

- The VMs we use Arista vEOS for now and later will migrate to container based cEOS. They are using to setup protocol test such as BGP, LACP, LLDP.  Each EOS VM uses about 2G of RAM and has 6 network interfaces.
  - 4 front panel ports. These ports are connected to openvswitch bridges, which are connected to vlan interfaces. The vlan interfaces are connected to the fanout switch (through physical port).
  - 1 back panel port. All VMs in one topology have their 5th port connected to this backplane network.
  - 1 management port. This port is used to connect to the VMs for management

- PTF container is used to send and receive data packets to validate the DUT data plane.
  For any testing topology, PTF container interface number is exactly the same as SONiC DUT front panel ports, so each DUT front panel port connects to one of the PTF interface in port index order from both side. 



