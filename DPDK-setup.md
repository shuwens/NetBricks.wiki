
# DPDK setup status: Pass

```bash
[23:29] jethros@marshall ~/dev/netbricks/test/macswap (dev *%) $ ./check.sh
[sudo] password for jethros:
Going to start with configuration Configuration: name: recv mempool size: 2047 core cache: 32 primary core: 0
 Ports:
        Port dpdk:eth_pcap0,rx_pcap=data/http_lemmy.pcap,tx_pcap=/tmp/out.pcap RXQ_Count: 1 RX_Queues: [ 1 ] TXQ_Count: 1 TX_Queues: 1 RXD: 128 TXD: 128 Loopback false
Cores:
        1

Failed to detect # of NUMA nodes from: /sys/devices/system/node/possible. Assuming a single-node system...
EAL: Detected 12 lcore(s)
EAL: Probing VFIO support...
Running on node 0
Devname: "eth_pcap0,rx_pcap=data/http_lemmy.pcap,tx_pcap=/tmp/out.pcap"
PMD: Initializing pmd_pcap for eth_pcap0
PMD: Creating pcap-backed ethdev on numa socket 4294967295
Going to try and use port 0
Running on node 0
Receiving port port: 00:00:00:01:02:03 (0) rxq: 0 txq: 0
Running 1 pipelines
Starting scheduler on 1
reading from file /tmp/out.pcap, link-type EN10MB (Ethernet)
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 74: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [S], seq 2542439059, win 29200, options [mss 1460,sackOK,TS val 36323029 ecr 0,nop,wscale 7], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 74: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [S.], seq 634151470, ack 2542439060, win 4380, options [mss 1460,nop,nop,TS val 2377788335 ecr 36323029,sackOK,eol], length 0
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [.], ack 1, win 29200, options [nop,nop,TS val 36323047 ecr 2377788335], length 0
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 144: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [P.], seq 1:79, ack 1, win 29200, options [nop,nop,TS val 36323047 ecr 2377788335], length 78: HTTP: GET / HTTP/1.1
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 66: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [.], ack 79, win 4458, options [nop,nop,TS val 2377788409 ecr 36323047], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 1514: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [P.], seq 1:1449, ack 79, win 4458, options [nop,nop,TS val 2377788410 ecr 36323047], length 1448: HTTP: HTTP/1.1 200 OK
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [.], ack 1449, win 31856, options [nop,nop,TS val 36323066 ecr 2377788410], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 1514: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [P.], seq 1449:2897, ack 79, win 4458, options [nop,nop,TS val 2377788410 ecr 36323047], length 1448: HTTP
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [.], ack 2897, win 34752, options [nop,nop,TS val 36323066 ecr 2377788410], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 231: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [P.], seq 2897:3062, ack 79, win 4458, options [nop,nop,TS val 2377788410 ecr 36323047], length 165: HTTP
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [.], ack 3062, win 37648, options [nop,nop,TS val 36323066 ecr 2377788410], length 0
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [F.], seq 79, ack 3062, win 37648, options [nop,nop,TS val 36323066 ecr 2377788410], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 66: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [.], ack 80, win 4458, options [nop,nop,TS val 2377788484 ecr 36323066], length 0
0c:c4:7a:a9:28:1e (oui Unknown) > 00:1c:73:3c:e4:d0 (oui Unknown), ethertype IPv4 (0x0800), length 66: 131.160.96.66.static.eigbox.net.http > simba.ist.berkeley.edu.43748: Flags [F.], seq 3062, ack 80, win 4458, options [nop,nop,TS val 2377788484 ecr 36323066], length 0
00:1c:73:00:00:99 (oui Unknown) > 0c:c4:7a:a9:28:1e (oui Unknown), ethertype IPv4 (0x0800), length 66: simba.ist.berkeley.edu.43748 > 131.160.96.66.static.eigbox.net.http: Flags [.], ack 3063, win 37648, options [nop,nop,TS val 36323085 ecr 2377788484], length 0
----
PASS
```

# DPDK in general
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

