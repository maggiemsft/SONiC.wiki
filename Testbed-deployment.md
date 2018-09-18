## Testbed server

Previous step, you already have Ubuntu server and network configured correctly.

Now: 

#### Add Docker's official GPG key
```
   $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

#### Setup docker registry for *PTF* docker

PTF docker is used to send and receive packets to test data plane. 

#### Build PTF docker
```
git clone --recursive https://github.com/Azure/sonic-buildimage.git
make configure PLATFORM=generic
make target/docker-ptf.gz
```

#### Setup [docker registry](https://docs.docker.com/registry/) and upload *docker-ptf* to the docker registry.

#### Build and run *sonic-mgmt* docker

ansible playbook in *sonic-mgmt* repo requires to setup ansible and various dependencies.
We have built a *sonic-mgmt* docker that installs all dependencies, and you can build 
the docker and run ansible playbook inside the docker.

#### Build *sonic-mgmt* docker
```
git clone --recursive https://github.com/Azure/sonic-buildimage.git
make configure PLATFORM=generic
make target/docker-sonic-mgmt.gz
```

Pre-built *sonic-mgmt* can also be downloaded from [here](https://sonic-jenkins.westus2.cloudapp.azure.com/job/bldenv/job/docker-sonic-mgmt/lastSuccessfulBuild/artifact/target/docker-sonic-mgmt.gz).

#### Run *sonic-mgmt* docker
```
docker load -i target/docker-sonic-mgmt.gz
docker run -it docker-sonic-mgmt bash
cd ~/sonic-mgmt
```

**From now on, all steps are running inside the *sonic-mgmt* docker.**

Latest *sonic-mgmt* repo is cloned into *sonic-mgmt* docker under '/var/[your-login-username]/sonic-mgmt`. 
Once you are in the docker, you need to modify the testbed configuration files to reflect your lab setup.

- Update all inventory files for VMs, SONiC DUTs, fanout switches in ansible inventory folder per your lab setup
   - servers
   - VMs
   - fanout switches
   - SONiC DUTs

- Update Secret file secrets.yml[```ansible/group_vars/all/secrets.yml```] to have all your testbed related credentials.

- Server
  - Update server inventory file in [```ansible/tetbed_inv/```](../testbed_inv/servers).
  - Check that ansible could reach this device by command ```ansible -m ping -i veos vm_host_1```.

- VM
  - Download vEOS image from [arista](https://www.arista.com/en/support/software-download).
  - Copy below image files to ```~/veos-vm/images``` on your testbed server.
     - ```Aboot-veos-serial-8.0.0.iso```
     - ```vEOS-lab-4.15.9M.vmdk```
  - Update VM IP addresses [```ansible/tetbed_inv/```](../vms) inventory file. These IP addresses should be in the management subnet defined above.
 
- ```PTF``` docker
  <s>- Update docker registry information in [```vars/docker_registry.yml```](../vars/docker_registry.yml).</s>
  - Update docker registry information in [```asible/testbed_inv/docker_registry.yml```](../vars/docker_registry.yml)(../vars/docker_registry.yml)
 
## Setup VMs in the server

```
./testbed-cli.sh start-vms server_1 password.txt
```
  - please note: Here "password.txt" is the ansible vault password file name/path. Ansible allows user use ansible vault to encrypt password files. By default, this shell script require a password file. If you are not using ansible vault, just create an empty file and pass the filename to the command line. The file name and location is created and maintained by user. 

Check that all VMs are up and running: ```ansible -m ping -i veos server_1```

## Define how Virtual topology connects to DUT 

## Deploy fanout switch Vlan
  - based on how you want your topology connects to DUT, deploy fanout switches
  - if no topology is defined for a DUT and Virtual topology, then we use default vlan17 to shift from vlan1
  >> My question: how to apply vlan-id and vlan member change on different port? config load? will it interrupt other testbed on the same switch?
  >> Like root fanout, anytime you try to connect a topology, you need to remove all vlans and re-add vlan ranges to new port. 

## Deploy topology


