If I am correct, then the current pktgen only works with dpdk-2.2.0, which then means the test server needs to be like ubuntu-16 or something

## [NetBricks pktgen](https://github.com/jethrosun/pktgen)
[Aurojit's NetBricks packet generator](https://github.com/apanda/pktgen/tree/zcsi)


## [DPDK pktgen](https://pktgen-dpdk.readthedocs.io/en/latest/getting_started.html)
[guide](http://www.sdx4u.net/2018/07/07/install-and-run-pktgen-dpdk/)

```sh

- Ports 0-1 of 2   <Main Page>  Copyright (c) <2010-2019>, Intel Corporation
  Flags:Port        :   P--------------:0   P--------------:1
Link State          :       <UP-40000-FD>       <UP-40000-FD>     ----TotalRate----
Pkts/s Max/Rx       :          14701288/0          14743456/0            29424890/0
       Max/Tx       :   21294537/20923172   21294533/20923150     42589070/41846322
MBits/s Rx/Tx       :             0/14060             0/14060               0/28120
Broadcast           :                   0                   0
Multicast           :                   0                   0
Sizes 64            :           920259358           922119831
      65-127        :                   0                   0
      128-255       :                   0                   0
      256-511       :                   0                   0
      512-1023      :                   0                   0
      1024-1518     :                   0                   0
Runts/Jumbos        :                 0/0                 0/0
ARP/ICMP Pkts       :                 0/0                 0/0
Errors Rx/Tx        :                 0/0                 0/0
Total Rx Pkts       :           920259358           922119831
      Tx Pkts       :          1624671780          1624719882
      Rx MBs        :              618414              619665
      Tx MBs        :             1091779             1091811
                    :
Pattern Type        :             abcd...             abcd...
Tx Count/% Rate     :       Forever /100%       Forever /100%
Pkt Size/Tx Burst   :           64 /   64           64 /   64
Port Src/Dest       :         1234 / 5678         1234 / 5678
Pkt Type:VLAN ID    :     IPv4 / TCP:0001     IPv4 / TCP:0001
802.1p CoS/DSCP/IPP :           0/  0/  0           0/  0/  0
VxLAN Flg/Grp/vid   :    0000/    0/    0    0000/    0/    0
IP  Destination     :         192.168.1.1         192.168.0.1
    Source          :      192.168.0.1/24      192.168.1.1/24
MAC Destination     :   f8:f2:1e:2e:a1:21   f8:f2:1e:2e:a1:20
    Source          :   f8:f2:1e:2e:a1:20   f8:f2:1e:2e:a1:21
PCI Vendor/Addr     :   8086:1583/01:00.0   8086:1583/01:00.1

-- Pktgen Ver: 3.6.5 (DPDK 18.11.0)  Powered by DPDK  (pid:18977) -------------
```


http://ftp.sunet.se/mirror/archive/ftp.sunet.se/pub/Linux/distributions/bifrost/seminars/workshop-2014-11-26/daniel-pktgen.pdf