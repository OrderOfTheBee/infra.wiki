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

## ESXi Hypervisor

### Version
### Access and Security
### Backup & Recovery

## Network and SSH access
### Router/Gateway VM
### Internal Network
### Remote Access
### DNS
### Reverse Proxy
### Access to Alfresco Services
