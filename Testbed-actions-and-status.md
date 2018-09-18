```can query what's current deployed topology
can query if vms of specific topology are connected
can add or remove topology
can connect or disconnect vm
can destroy individual vm and recreate it( if there is topology being deployed and vm is connected status, reconnect vm)


Server need to save table:

vlan usage:
  200: used|free
  232: used|free

vm usage:
  VM0100: used|free
  VM0104: used|free

testbed status:
  testbedname1: connected|notconnect
  testbedname2: connected|notconnect

testbed assignment file:

topology_1:
  name: meaningful_name_for_user
  internal_name: tp_1 (unique name used in create backplane bridge name, <= 8 character)
  dut: sonic_dut_1
  topo: t0
  starting_vlan: 2000
  starting_vm: VM0100
  server: server_1
  
```

