
## DPDK in general
[doc](https://doc.dpdk.org/guides/linux_gsg/index.html)   
[DPDK 17.08](https://doc.dpdk.org/guides-17.08/linux_gsg/index.html)

### Linux drivers/kernel modules
[DPDK doc-linux driver](https://doc.dpdk.org/guides/linux_gsg/linux_drivers.html) 

* uio_pci_generic
* **igb_uio** (I believe in NetBricks they use this kernel module)
```sh
$ apt install dpdk-igb-uio-dkms
```
* vfio-pci

### huge page size?
default_hugepagesz=1G hugepagesz=1G hugepages=4?

### NUMA
setup with 1 numa node?

## vimdiff common_linuxapp-17.08 common_linuxapp-17.08.container
```sh
CONFIG_RTE_EAL_IGB_UIO=y
CONFIG_RTE_KNI_KMOD=y
```

## DPDK 2.2.x
[doc]()

## DPDK 17.08
[doc](https://doc.dpdk.org/guides/linux_gsg/index.html)
