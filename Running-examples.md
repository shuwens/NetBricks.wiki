## pktgen-dpdk + netbricks/lpm

### pktgen-dpdk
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
### NetBricks--LPM
```sh
[21:14] jethros@tuco ~/dev/netbricks/test/lpm (dev *) $ ./run.sh
Going to start with configuration Configuration: name: LPM testing mempool size: 2047 core cache: 32 primary core: 0
 Ports:
        Port 0000:01:00.0 RXQ_Count: 1 RX_Queues: [ 2 ] TXQ_Count: 1 TX_Queues: 2 RXD: 128 TXD: 128 Loopback false
        Port 0000:01:00.1 RXQ_Count: 1 RX_Queues: [ 3 ] TXQ_Count: 1 TX_Queues: 3 RXD: 128 TXD: 128 Loopback false
Cores:
        2
        3
        4
        5

Failed to detect # of NUMA nodes from: /sys/devices/system/node/possible. Assuming a single-node system...
EAL: Detected 6 lcore(s)
EAL: Probing VFIO support...
Running on node 0
Devname: "0000:01:00.0"
EAL: PCI device 0000:01:00.0 on NUMA socket -1
EAL:   Invalid NUMA socket, default to 0
EAL:   probe driver: 8086:1583 net_i40e
Going to try and use port 0
Devname: "0000:01:00.1"
EAL: PCI device 0000:01:00.1 on NUMA socket -1
EAL:   Invalid NUMA socket, default to 0
EAL:   probe driver: 8086:1583 net_i40e
Going to try and use port 1
Running on node 0
Adding the pipeline b/c we just add that pipeline..
Test: Receiving started
Receiving port port: f8:f2:1e:2e:9c:50 (0) rxq: 0 txq: 0
Running on node 0
Running on node 0
Running on node 0
Test: Receiving started
Receiving port port: f8:f2:1e:2e:9c:51 (1) rxq: 0 txq: 0
Test: Receiving started
Running 0 pipelines
Test: Receiving started
Running 0 pipelines
Running 1 pipelines
Starting scheduler on 2
Running 1 pipelines
Starting scheduler on 3
Starting scheduler on 5
Starting scheduler on 4
Init: 0 OVERALL RX 0.00 TX 0.00 CYCLE_PER_DELAY 0 0 0
15.01 OVERALL RX 30681982.45 TX 29384522.15
15.01 OVERALL RX 30678999.76 TX 29382584.29
15.01 OVERALL RX 30657316.97 TX 29358290.40
15.01 OVERALL RX 30633725.74 TX 29338656.81
^C
```