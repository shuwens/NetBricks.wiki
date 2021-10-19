
<!-- vim-markdown-toc GitLab -->

* [DPDK setup](#dpdk-setup)
* [Ubuntu setup](#ubuntu-setup)
	* [BIOS](#bios)
	* [PVN setup](#pvn-setup)
		* [Experiments](#experiments)
			* [tuco](#tuco)
			* [saul](#saul)
	* [Example 0: working config from Nefeli](#example-0-working-config-from-nefeli)
		* [acpi=off is the one to blame so let's get rid of it](#acpioff-is-the-one-to-blame-so-lets-get-rid-of-it)
	* [Example 1: conservative config from Nefeli](#example-1-conservative-config-from-nefeli)
	* [Example 2: GENI](#example-2-geni)
	* [Example 3: GENI 2](#example-3-geni-2)
	* [Example 4: aggressive config](#example-4-aggressive-config)
* [DPDK in general](#dpdk-in-general)
	* [NIC](#nic)
		* [OVS DPDK](#ovs-dpdk)
		* [Linux drivers/kernel modules](#linux-driverskernel-modules)
	* [huge page size](#huge-page-size)
		* [other hugepage example setup](#other-hugepage-example-setup)
	* [DPDK performance tuning and Tuned](#dpdk-performance-tuning-and-tuned)
		* [NUMA](#numa)
		* [vimdiff common_linuxapp-17.08 common_linuxapp-17.08.container](#vimdiff-common_linuxapp-1708-common_linuxapp-1708container)
		* [DPDK 2.2.x](#dpdk-22x)
		* [DPDK 17.08](#dpdk-1708)
		* [HT](#ht)
	* [1. Build NetBricks](#1-build-netbricks)
	* [2. DPDK setup](#2-dpdk-setup)
		* [WIP--Node 1 (marshall):](#wip-node-1-marshall)
		* [WIP--Node 2 (mathers):](#wip-node-2-mathers)
	* [Performance tuning](#performance-tuning)
	* [NetBricks server hardware setup](#netbricks-server-hardware-setup)
* [Disk IO](#disk-io)
	* [Disable disk/page cache so that it will do a disk write directly](#disable-diskpage-cache-so-that-it-will-do-a-disk-write-directly)
		* [cmd](#cmd)
		* [links](#links)

<!-- vim-markdown-toc -->

https://stackoverflow.com/questions/13583146/whole-one-core-dedicated-to-single-process

# DPDK setup

http://core.dpdk.org/download/

http://git.dpdk.org/dpdk/refs/tags

http://static.dpdk.org/rel/

https://git.dpdk.org/dpdk-stable/refs


# Ubuntu setup
## BIOS
[ovs dpdk recommend](http://docs.openvswitch.org/en/latest/intro/install/dpdk/)

## PVN setup
/etc/default/grub

### Experiments

#### tuco

/etc/default/grub

```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=10 nosoftlockup processor.max_cstate=0 intel_idle.max_cstate=0 intel_pstate=disable pcie_aspm.policy=performance noht transparent_hugepages=never isolcpus=2-6 irqaffinity=1 nohz_full=2-6 rcu_nocbs=2-6 apm=off"
```

#### saul

/etc/default/grub

```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=40 nosoftlockup processor.max_cstate=0 intel_idle.max_cstate=0 intel_pstate=disable pcie_aspm.policy=performance noht transparent_hugepages=never isolcpus=2-6 irqaffinity=1 nohz_full=2-6 rcu_nocbs=2-6 apm=off"
```

NOTE(jethrosun):
Allocating hugepage size 20 on a 64G mem machine might cause extra problem.

## Example 0: working config from Nefeli
###  acpi=off is the one to blame so let's get rid of it
irqaffinity: 0-3   
isolated cpu: 4-11
```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=10 nosoftlockup processor.max_cstate=0 intel_idle.max_cstate=0 intel_pstate=disable pcie_aspm.policy=performance noht transparent_hugepages=never isolcpus=4-11 irqaffinity=0-3 nohz_full=4-11 rcu_nocbs=4-11 apm=off"
```

## Example 1: conservative config from Nefeli
irqaffinity: 0-3   
isolated cpu: 4-11
```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=10 nosoftlockup processor.max_cstate=0 intel_idle.max_cstate=0 intel_pstate=disable pcie_aspm.policy=performance noht transparent_hugepages=never isolcpus=4-11 irqaffinity=0-3 nohz_full=4-11 rcu_nocbs=4-11 acpi=off apm=off"
```

## Example 2: GENI 
```sh
GRUB_CMDLINE_LINUX_DEFAULT="rcu_nocbs=1-4 rcu_nocb_poll=1 isolcpus=1-4 irqaffinity=0,5-11 nohz_full=1-4 highres=off tsc=perfect intel_iommu=on iommu=pt default_hugepagesz=2M hugepagesz=2M hugepages=4096 nmi_watchdog=0"
```
## Example 3: GENI 2
```sh
GRUB_CMDLINE_LINUX_DEFAULT="acpi=off console=ttyS0 console=tty0 isolcpus=1-3 irqaffinity=0 rcu_nocbs=1-4 rcu_nocb_poll=1 clocksource=tsc tsc=reliable nohz_full=1-3 $HUGE selinux=0 enforcing=0 $DEBUG raid=noautodetect"
```
## Example 4: aggressive config
isolated cpu: 2~10
```sh
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=10 nosoftlockup processor.max_cstate=0 intel_idle.max_cstate=0 intel_pstate=disable pcie_aspm.policy=performance noht transparent_hugepages=never isolcpus=2-10 irqaffinity=0-2 nohz_full=3-10 rcu_nocbs=3-10 acpi=off apm=off"
```


# DPDK in general
[doc](https://doc.dpdk.org/guides/linux_gsg/index.html)   
[DPDK 17.08](https://doc.dpdk.org/guides-17.08/linux_gsg/index.html)
## NIC
[I40E Poll Mode Driver](http://doc.dpdk.org/guides/nics/i40e.html)
[Compiling and testing a PMD for a NIC](http://doc.dpdk.org/guides/nics/build_and_test.html#pmd-build-and-test)
### OVS DPDK
[doc](https://github.com/openvswitch/ovs/blob/master/Documentation/intro/install/dpdk.rst)


### Linux drivers/kernel modules
[DPDK doc-linux driver](https://doc.dpdk.org/guides/linux_gsg/linux_drivers.html) 

* uio_pci_generic
* **igb_uio** (I believe in NetBricks they use this kernel module)
```sh
$ apt install dpdk-igb-uio-dkms
```
* vfio-pci

## huge page size
[ubuntu setup guide](http://www.sdx4u.net/2018/07/02/install-dpdk-ubuntu-16-04/)

`GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=1G hugepagesz=1G hugepages=16 hugepagesz=2M hugepages=2048 iommu=pt intel_iommu=on isolcpus=1-27,29-55"`
[reference](https://software.intel.com/en-us/articles/using-open-vswitch-with-dpdk-for-inter-vm-nfv-applications)

### other hugepage example setup
[Install DPDK (Ubuntu 16.04 and CentOS 7)](http://www.sdx4u.net/2018/07/02/install-dpdk-ubuntu-16-04/)

[ClickController/prepare_host.sh](https://github.com/ronssemaxim/ClickController/blob/e2c39ed0c4c518e717dccb5daa38630d26146d9f/prepare_host.sh)

[iCan-sharp-tools-docs/ovs_dpdk_install_steps](https://github.com/jkong85/iCan-sharp-tools-docs/blob/9cd160c88ed267c23112f083327be06d2c0c9aeb/ovs_dpdk_install_steps)

[2017-05-22-nfv os config.md](https://github.com/byHAN/byhan.github.io/blob/64533b0bcd017c1baf20ab3bd0f5445b3b495d52/_posts/%E6%8A%80%E6%9C%AF/2017-05-22-nfv%20os%20config.md)

[org/network/ovs-install.org](https://github.com/sunhualing/org/blob/56d0194455ef3213342028de6b02b6d31a6fa552/network/ovs-install.org)

[lagopus/docs/how-to-allocate-1gb-hugepages.md](https://github.com/lagopus/lagopus/blob/master/docs/how-to-allocate-1gb-hugepages.md)

[SO: Hugepagesize is not increasing to 1G in VM](https://stackoverflow.com/questions/44379170/hugepagesize-is-not-increasing-to-1g-in-vm)

[Thread: Has anyone gotten 1G hugepages working in 18.04?](https://ubuntuforums.org/showthread.php?t=2409166)

[How to enable and config hugepage and transparent hugepages on RHEL,CentOS](http://fibrevillage.com/sysadmin/536-how-to-enable-and-config-hugepage-and-transparent-hugepages-on-rhel-centos)

## DPDK performance tuning and Tuned

[Chapter 8. NFV performance tuning with OVS-DPDK](https://access.redhat.com/documentation/en-us/reference_architectures/2017/html/deploying_mobile_networks_using_red_hat_openstack_platform_10/nfv_performance_tuning_with_ovs_dpdk)

[Chapter 4. Configure DPDK Accelerated Open vSwitch (OVS) for Networking](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html/network_functions_virtualization_configuration_guide/part-dpdk-configure)

[Network Functions Virtualization Planning and Configuration Guide](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/12/html-single/network_functions_virtualization_planning_and_configuration_guide/index/)

[Troubleshooting packet drop with NFV DPDK ](https://www.redhat.com/en/blog/troubleshooting-packet-drop-nfv-dpdk) 

[Network Functions Virtualization Planning and Configuration Guide](https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/13/html-single/network_functions_virtualization_planning_and_configuration_guide/index)

### NUMA
setup with 1 numa node?

### vimdiff common_linuxapp-17.08 common_linuxapp-17.08.container
```sh
CONFIG_RTE_EAL_IGB_UIO=y
CONFIG_RTE_KNI_KMOD=y
```

### DPDK 2.2.x
[doc]()

### DPDK 17.08
[doc](https://doc.dpdk.org/guides/linux_gsg/index.html)

### HT

https://unix.stackexchange.com/questions/33450/checking-if-hyperthreading-is-enabled-or-not/33509#33509


## 1. Build NetBricks
This should be trivial since we can use our script and then is just building the crate.

## 2. DPDK setup

### WIP--Node 1 (marshall): 



### WIP--Node 2 (mathers):

## Performance tuning
 
**not currently tested**

1. scripts/tuning
2. RH tuned?
[link 1](https://www.linuxsecrets.com/2892-tuned-for-linux-performance)
[link 2](https://serverfault.com/questions/518629/understanding-redhats-recommended-tuned-profiles/518709#518709)
[link 3](https://www.tecmint.com/redhat-vs-debian-administrative-point-of-view/)

## NetBricks server hardware setup

* disable hyperthreading
* all cores are running at constant 2.6 GHz
* enable hardware virtualization like Intel VT

Cores:
- depend on how many cores are assigned for the container

# Disk IO

## Disable disk/page cache so that it will do a disk write directly

### cmd

```bash
hdparm -W 0 /dev/sda
```

https://unix.stackexchange.com/questions/34449/how-to-deliberately-fragment-a-file


### links

[SO1](https://stackoverflow.com/questions/20215516/disabling-disk-cache-in-linux) 
[SO2](https://stackoverflow.com/questions/33192166/write-system-call-c-hdd-sequential-or-random-access)
[SO3](https://unix.stackexchange.com/questions/30286/can-i-configure-my-linux-system-for-more-aggressive-file-system-caching)
