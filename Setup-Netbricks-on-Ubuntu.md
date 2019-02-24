## Note: 

Before all this, you need to be root user and install `gcc`.

1. setup Rust nightly as mentioned in README
2. install debian system dependencies:
```
apt-get install libgnutls30 libgnutls-openssl-dev libcurl4-gnutls-dev libnuma-dev libpcap-dev libclang-dev libsctp-dev
```
3. run the tuning script `msr-tools`
4. run `build.sh`