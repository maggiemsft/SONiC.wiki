## SONiC Testbed overview 
We are trying to build SONiC testbed as a standard, flexible, expandable and easy to duplicate and deploy test environment, we can build and run the same tests across the community. We are using high performance server to create virtual routers and virtual machines that could compose a virtual network through tap interfaces and use fanout switches Layer2 VLAN to connect the virtual network to SONiC DUT to perform some basic system and dataplane integration and validation tests.  

### SONiC testbed basic hardware components:
* High performance servers to set up VMs and dockers to deploy virtual network topologies for test SONiC OS image
* Layer2 switches which running SONiC OS images to have a testbed connections which are dynamically configurable
* SONiC Device Under Test (DUT): hardware switches which are running SONiC OS.
* Lab supporting infrastructure for testbed, like HTTP Server, DHCP Server, Syslog Server, Docker registry server, management switches…

