# Overview

The libvrsdk is a go-lang package that lets a user program the Nuage VRS (Virtual Routing and Switching). Specifically the SDK enables a user to activate/deactivate a vport (virtual port) for a VM or a container connected to the Nuage virtual switch. 

# Architecture
<p align=center>
[[Images/overview.png]]
</p>

The above diagram illustrates how a VM/container port is connected to a Nuage VRS on the hypervisor. The Nuage VRS is connected to VSC which in turn communicates with VSD as shown above. When the VRS is initialized on a the hypervisor it creates a software bridge '''alubr0'''. It is to this software bridge that the VM/container is hooked up via a veth pair. The end of the veth pair connected to the software bridge is commonly referred to a vport. 

Now in order for the vport to be functional it needs to be activated and this is where the SDK comes into play. Once veth pair is insert into the vport, the vport can be activated by sending events to the VRS using the SDK. These events are then relayed by the Nuage VRS to the VSC and VSD which then determines the appropriate actions and then pushes the config information (ip, gateway etc) and the policies (in terms of openflow rules) to the Nuage VRS. The [documentation](https://godoc.org/github.com/nuagenetworks/libvrsdk) for the SDK explains these various events, while the [unit tests](https://github.com/nuagenetworks/libvrsdk/blob/master/api/NuageAPI_test.go) for the SDK provide examples on how to use the events to manage the lifecycle of a vport.

# Inner workings

All the config information regarding vport is stored in the VRS using [OVSDB](https://tools.ietf.org/html/rfc7047). The goal of the SDK is to completely abstract the user from all the OVSDB interactions. When a user programs the Nuage VRS using the SDK, internally the SDK interacts with different OVSDB tables in the Nuage VRS. The updates to the table are then relayed by the VRS to the VSC and finally to VSD to take appropriate actions for the network.