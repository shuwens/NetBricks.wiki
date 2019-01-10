## Performance tuning

1. scripts/tuning
2. RH tuned?
[link 1](https://www.linuxsecrets.com/2892-tuned-for-linux-performance)
[link 2](https://serverfault.com/questions/518629/understanding-redhats-recommended-tuned-profiles/518709#518709)
[link 3](https://www.tecmint.com/redhat-vs-debian-administrative-point-of-view/)

## NetBricks evaluation

* disable hyperthreading
* all cores are running at constant 2.6 GHz
* enable hardware virtualization like Intel VT

Used two vswitch in the eval:
* OVS DPDK
* BESS/SoftNIC

For VMs:
* KVM

Packet gen? 
- [DPDK based packed generator](https://github.com/melvinw/pktgen)

Cores:
- depend on how many cores are assigned for the container