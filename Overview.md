# Overview

The libvrsdk is a go-lang package that lets a user program the Nuage VRS (Virtual Routing and Switching). Specifically the SDK enables a user to activate/deactivate a vport (virtual port) for a VM or a container connected to the Nuage virtual switch. 

# Architecture
<p align=center>
[[Images/overview.png]]
</p>

The above diagram illustrates how a VM/container port is connected to a Nuage VRS on the hypervisor. The Nuage VRS is connected to VSC which in turn communicates with VSD as shown above. 

When the VRS is initialized on a the hypervisor it creates a software bridge alubr0. It is to this software bridge that the VM/containers are hooked up via a veth pair. 