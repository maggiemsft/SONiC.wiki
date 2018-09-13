As we mentioned earlier, we are using high performance servers to create virtual network routers and virtual Linux machines, then use virtual vSwitch to establish a virtual network through tap interfaces, then use fanout switches layer2 VLAN to connect the virtual network to SONiC DUT.


Before we start to go deep in virtual topology, here are some terminologies we are going to use when we talk about how to set up virtual topology:


- PTF: PTF is the abbreviation of open source project “Packet Test Framework”, PTF is a Python based dataplane test framework. It is based on unittest, which is included in the standard Python distribution. PTF docker is a docker built for running ptf which is focus on dataplane testing. SONiC testbed virtual network is using ptf as a packer generator and capture tool in test cases. Detailed please see [PTF](https://github.com/p4lang/ptf)


- VM: Here VM in sonic testbed is refer to virtual machines in testing servers running vEOS operating system from Arista Networks. It’s a virtual EOS switch/router that is part of the virtual test network.