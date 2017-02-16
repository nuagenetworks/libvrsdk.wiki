# Overview

The libvrsdk is a go-lang package that lets a user program the Nuage VRS (Virtual Routing and Switching). Specifically the SDK enables a user to activate/deactivate a vport (virtual port) for a VM or a container connected to the Nuage virtual switch. 

# Architecture
<p align=center>
[[Images/overview.png]]
</p>

The above diagram illustrates how a VM/container port is connected to a Nuage VRS on the hypervisor. The Nuage VRS is connected to VSC which in turn communicates with VSD as shown above. When the VRS is initialized on a the hypervisor it creates a software bridge '''alubr0'''. It is to this software bridge that the VM/container is hooked up via a veth pair. The end of the veth pair connected to the software bridge is commonly referred to a vport. 

Now in order for the vport to be functional it needs to be activated and this is where the SDK comes into play. Once veth pair is insert into the vport, the vport can be activated by sending events to the VRS using the SDK. These events are then relayed by the Nuage VRS to the VSC and VSD which then determines the appropriate actions and then pushes the config information (ip, gateway etc) and the policies (in terms of openflow rules) to the Nuage VRS.