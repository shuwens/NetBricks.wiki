# NetBricks env setup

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