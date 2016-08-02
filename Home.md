# Introduction Linux Container

**LXC** (Linux Containers) is an operating system–level virtualization method for running multiple isolated Linux systems (containers) on a single control host.

The LXC commonly known as “operating system-level virtualization” or “OS Virtual Environments” containers differ from **hypervisor** level virtualization. The main difference is that the container model eliminates the hypervisor layer, redundant OS kernels, binaries, and libraries needed to typically run workloads in a VM.

***

## Installing LXC in Fedora 24

* Install Required Packages:

Package Name and Usage

**LXC** : Main Linux Container

**debootstrap**: Is necessary in order to build Debian-based containers

**libvirt**: will provide basic networking management, such us bridge, NAT and DHCP.

**lxc-templates**: Template scripts to create container of ubuntu, oracle Linux etc…


List of templates:

![](https://cdn-images-1.medium.com/max/800/1*m5RwIPt9Af_Q4cmdY0o8lg.png)

## Installing:

  `dnf install lxc lxc-templates lxc-extra debootstrap libvirt`

![](https://cdn-images-1.medium.com/max/800/1*me0I9bL0YQ0rnnh6jXKibg.png)

##Start “libvirtd” service:

   `systemctl list-unit-files | grep libvirtd`

##Configure network bridge:

Edit the file /etc/lxc/default.conf and change the parameter ‘lxc.network.link’ from ‘lxcbr0’ to ‘virbr0’:

`[root@gcpadman-laptop ~]# cat /etc/lxc/default.conf`
`lxc.network.type = veth`
`lxc.network.link = virbr0 (By default it will be `
`lxc.network.flags = up`
`lxc.network.hwaddr = 00:16:3e:xx:xx:xx`

##Creating container

   `lxc-create -n container_name -t container_template <Release can be specifed>`
    `lxc-create -n guru -t ubuntu`

![](https://cdn-images-1.medium.com/max/800/1*BTEd1JEBkMH_fyE5Q9qIYQ.png)

##Container Administration

* Listing all container 

    `lxc-ls -f`

![] (https://cdn-images-1.medium.com/max/800/1*nHxNwJMtsEHc6DeI7TYnUw.png)

* Stopping Container

    `lxc-stop -n <container name>`

![] (https://cdn-images-1.medium.com/max/800/1*C3iqvlpCTsI13wqetRbKTw.png)

* Connecting to container console

    `lxc-console -n <Container Name>`

![] (https://cdn-images-1.medium.com/max/800/1*5wD8QOh5rBU6Nn8Atnqlpw.png)

_Note: Use “Ctrl + a” followed by “q” to exit console_

* Query information about a container

    `lxc-info -n <Container Name>`

![] (https://cdn-images-1.medium.com/max/800/1*roecF0hNnPUypMeU1B8boA.png)


