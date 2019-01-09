# DPDK build status

* Ubuntu 18.04 -- working
* Ubuntu 16.04 -- breaking
* Ubuntu 14.04 -- breaking

**DPDK 17.08 vswitch is copied from 16,11**

## error msg in 16.04 and 14.04

```== Build lib/librte_eal/linuxapp/igb_uio
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.module.mk:78: recipe for target 'igb_uio.ko' failed
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.subdir.mk:63: recipe for target 'igb_uio' failed
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.subdir.mk:63: recipe for target 'linuxapp' failed
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.subdir.mk:63: recipe for target 'librte_eal' failed
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.sdkbuild.mk:76: recipe for target 'lib' failed
/home/vagrant/netbricks/3rdparty/dpdk/mk/rte.sdkroot.mk:128: recipe for target 'all' failed
make: Leaving directory '/home/vagrant/netbricks/3rdparty/dpdk'
```

## flow 

`vagrant@vagrant:~/netbricks/3rdparty/dpdk$ `

run `GNUmake`

```
ROOTDIRS-y := buildtools lib drivers app
ROOTDIRS-  := test
```

