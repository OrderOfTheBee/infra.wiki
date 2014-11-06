# Intro

The OOTB team needs server resources for several tasks e.g.
* demo systems
* build systems
* test systems

To make it easy to setup the reuquired systems, to switch between different scenarios and to allow to scale with the requirements all servers and resources should be virtualized. Discussed were KVM and vmware as possible solutions. 

Arguments pro KVM are
* open source
* out of the box support from most hosters
* no limitation in use
Arguments pro VMWare are
* easy to use
* no requiremetns / limitation on the vm OS
* de facto standard on end user side
* more knowledge / experience and best practices available

VMWare ESXi limitations
* 8 vCPU per VM
* the newer version 5.5. has drops drivers for cheap commodity hardware like Realtec or Broadcom NICs
* in 5.1 physical RAM limit of 32Gb

# Architecture blueprint (to be discussed)

The following architecture is suggested to get the most from a 150 € monthly budget.
Assumption: Virtualisation server is based on VMWare ESXi to make administration as easy as possible and to make it easy to use existing VMs or to run VMs on everybodys own hardware using VMPlayer

## Hardware

To get most performance for money it is important to understand the main bottlenecs when running Alfresco (in a virtual environment):
Java and therefore Alfresco needs RAM but this is in most cases not the bottlenec. Depending on the usage szenario the priorities and requirements are:
* CPU: >= 2 Cores per VM
* IO: >= 30MB/s but with focus on minimal latency for the masses of DB and index accesses
* ~8 GB per VM

Assuming there are only 4 Core CPUs available with hyperthreading (~ 8 vCPUs) we can only run up to 4 Alfresco VMs at a time and it will not scale better if we add more memory or use faster CPU. So to get more for money it's better to have two EX4 boxes with i7 CPUs instead of one box with a slightly faster Xeon E3 CPU. Having more than 3 Alfresco Systems running will challenge the IO - so it will be better to invest on a SSD for DB and index access.

Most trouble could be avoided by not using the onboard NICs (Realtec, Broadcom) of the cheaper commodity hardware. They are not supported any more for the esxi and are very often subject of trouble in terms of stability and scalability. 

We started with a simple EX4 box with a Intel NIC and should grab for the next available box having a intel NIC + SSD as the second box.

## ESXi Hypervisor

ESXi is not open source but very easy to manage, consumes only minmal resources and allows to run any OS without change. It is based on a busybox like other embedded systems. The free esxi version doesn't have all the management features like the EE version like clustering, transparent failover, migration during runtime etc. but there are many things which can be used by running scripts using bash or perl. 
http://www.virtuallyghetto.com/ is one of the best places to find howtows for esxi and shares a lot of best practice how to configure, automate and maintain the free esxi including online snapshot backups.

### Version

esxi 5.1 is the latest version supporting the Realtec and broadcom NICs wich are present in most cheap hosted servers. Not to rely on a Intel NIC we should use 5.1 instead of 5.5 or at least keep the VMs compatible with 5.1 to be able to easily move vms between servers and to allow everybody to run the vm on its own hardware.

5.1 is limited to 32 GB or 64 GB RAM (there are different statements around)
5.5 doesn't have a RAM limit any more but has less drivers
 
### Access and Security

Under normal circumstances nobody would expose the esxi management port to the public internet. Since a server box at a hoster is always visible to the world it is best practice to close down ports which are not required and to allow access to the management IP only thur known fixed IPs and from the internal network of the VMs.
SSH should be opened to allow to make the basic management like backup, copy VMs thru ssh but authentication should be limited to public keys / password authentication should be deactivated for ssh.

### Backup & Recovery

To make Backup & Recovery as simple and robust as possible there are 2 approaches available from the esxi community:
make snapshot copies (hot backup by cloning the VM during runtime) every day from every VM
* on the local disks
* rsync to another server

So the idea is to make the snapshot copy every day on a local disk and to copy it to another box in the hoster network. The snapshot copy is a full working VM and can just be started by request. So if someone needs to restore its just the question on wich server to start the copy.

## Network and SSH access

Every box has only 2 IPv4 addresses:
* hipervisor management console
* public IP of the gateway VM which acts as a DMZ gateway

To avoid attacks on the hipervisor management console access to the public IP will be limited to known IPs and to the internal network.
The gateway IP exposes only 80/443 and is NATed to a haredend apache which acts as a reverse proxy to the VMs
SMPTP can be added by exim on the reverse proxy.

In the DNS there are only 2 A hosts: 
* esx1.orderofthebee.org 176.9.147.79
* gw1.orderofthebee.org 176.9.147.86

The virtual hosts are just CNAME entries wich are resolved by name on the reverse proxy.
e.g.
CNAME gw1.orderofthebee.org vm1
CNAME gw1.orderofthebee.org honeycomb
CNAME gw1.orderofthebee.org blog
CNAME gw1.orderofthebee.org demo
...

Update:
DNS is set up as follows
CNAMES: vm1, vm2, ..., blog, demo, showcase 
A hosts: esx1, gw1 (also PTR is setup for both IPs)

SSH to the VMs should be done by VPN or NATed ports thru the public gateway IP
e.g.
vm1: 176.9.147.86:2201
vm2: 176.9.147.86:2202
...

### Router/Gateway VM

pfsense is one of the best free and open source firewall / router software and would be the best choise for the router VM. It supports and manages everything we need for networking:
* firewall
* DNS/DNS forwarder
* multiple networks
* VPN (Client, Server, Network): ipsec, openvpn
* no need to manually config
* the whole config can be saved in a xml file and is enough to restore the whole machine

### Internal Network

It is best practice to run all VMs in an internal network which has access to the internet thru the NATed router VM (like in a company) and to configure all VM networks to use DHCP. This makes it very easy to control everything from pfsense and to move the VM to other machine without manual reconfiguration.

### Remote Access



### DNS
### Reverse Proxy
### Access to Alfresco Services
