# DPDK related

### Hardware check cheatsheet
+ To see a list of devices:   
`lspci –nn`

+ You can check the memory configuration using dmidecode as follows:   
`dmidecode -t memory | grep Locator`

+  to check the speed of a PCI slot   
`sudo lspci -s 01:00.1 -vv | grep LnkSta`


## Reference

[10. How to get best performance with NICs on Intel platforms](https://doc.dpdk.org/guides/linux_gsg/nic_perf_intel_platform.html)