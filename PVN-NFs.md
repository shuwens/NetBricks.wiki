# Transcoder
## rust crate

https://github.com/bjornua/transcode

https://github.com/search?q=video+transcoder+language%3Arust&type=Code


## videos

http://bbb3d.renderfarming.net/download.html

https://download.blender.org/peach/bigbuckbunny_movies/

http://bbb3d.renderfarming.net/download.html

https://test-videos.co.uk/bigbuckbunny/mp4-h264

https://video.stackexchange.com/questions/25661/video-assets-to-test-transcode-quality

https://www.its.bldrdoc.gov/vqeg/downloads.aspx

https://media.xiph.org/video/derf/y4m/

https://media.xiph.org/

## rust crates

https://github.com/pcwalton/rust-media

https://lib.rs/multimedia/encoding

https://github.com/garkimasera/vlc-rs

https://github.com/twistedfall/opencv-rust

https://github.com/soptikha2/video-summarizer

https://github.com/martindisch/shepherd


## working crate

https://github.com/image-rs/y4m


# P2P downloader

## Enable random write instead of sequencial

https://stackoverflow.com/questions/33192166/write-system-call-c-hdd-sequential-or-random-access

turn off disk write cache

https://stackoverflow.com/questions/20215516/disabling-disk-cache-in-linux

https://unix.stackexchange.com/questions/30286/can-i-configure-my-linux-system-for-more-aggressive-file-system-caching

## measurement on disk io
```ethstatus```

iostat
```sh
iostat -d -m 1 100
```

https://www.tecmint.com/add-new-disk-to-an-existing-linux/

## Use linux cgroup to limit disk io
script to setup io cgroup for dpdk
```sh
mkdir -p /sys/fs/cgroup/blkio/dpdk
echo "8:0 10485760" > /sys/fs/cgroup/blkio/dpdk/blkio.throttle.write_bps_device
```

script to add task to the cgroup
```sh
for i in $(pgrep -w pvn-p2p); do echo $i > /sys/fs/cgroup/blkio/dpdk/tasks; done
```



### SSD disk speed
The disk read speed:
```
jethros@tuco ~/dev/netbricks:dev> sudo /sbin/sysctl -w vm.drop_caches=3
vm.drop_caches = 3
jethros@tuco ~/dev/netbricks:dev> dd if=tempfile of=/dev/null bs=1M count=1024
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 3.36393 s, 319 MB/s
```
The disk write speed:
```
jethros@tuco ~/dev/netbricks:dev> sync; dd if=/dev/zero of=tempfile bs=1M count=1024; sync
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 4.55149 s, 236 MB/s
```

[total write and actual write](
https://unix.stackexchange.com/questions/248197/iotop-showing-1-5-mb-s-of-disk-write-but-all-programs-have-0-00-b-s)

https://serverfault.com/questions/61510/linux-how-can-i-see-whats-waiting-for-disk-io

https://unix.stackexchange.com/questions/22407/make-iotop-show-only-the-most-disk-intensive-item

https://unix.stackexchange.com/questions/172135/how-to-collect-disk-read-write-activity-over-a-given-period-of-time

http://www.maninmanoj.com/2015/06/how-to-set-iotop-command-as-cron.html

https://www.2daygeek.com/check-monitor-disk-io-in-linux-using-iotop-iostat-command/

https://www.linuxquestions.org/questions/linux-general-1/customizing-output-of-iotop-4175444266/

https://www.vi4io.org/tools/analysis/iotop


## rust lib
[synapse](https://github.com/Luminarys/synapse)

[rust-bittorrent-client](https://github.com/lolney/rust-bittorrent-client)

[tornado](https://gitlab.com/tornado-torrent/tornado)

[rust-bittorrent](https://github.com/brandonfujii/rust-bittorrent)

[rusty_torrent](https://github.com/kenpratt/rusty_torrent)

[bip-rs](https://github.com/GGist/bip-rs)


[torrent on crates.io](https://crates.io/keywords/torrent)

# TLS validator
## [NetBricks impl](https://github.com/jethrosun/NetBricks/tree/dev/test/tls-validator)

https://docs.rs/rustls/0.15.2/src/rustls/client/mod.rs.html#522

[TLS cert procedure](https://security.stackexchange.com/questions/81972/what-part-of-tls-specifies-how-to-verify-a-certificate-chain)


### Example 1: [ingraind TLS](https://github.com/redsift/ingraind/wiki/Grains:-TLS): w/eBPF [ingraind](https://github.com/redsift/ingraind)

* [eBPF](https://github.com/redsift/ingraind/wiki/EBPF:-Intro)
* other functionalities: [ingraind wiki](https://github.com/redsift/ingraind/wiki)

# RDR proxy

## Rust impl

[linked-tcp](https://github.com/jethrosun/linkerd-tcp)

[hyper reverse proxy](https://docs.rs/hyper-reverse-proxy/0.4.0/hyper_reverse_proxy/)



## Blog
[high perf TLS terminating proxy](https://nbsoftsolutions.com/blog/writing-a-high-performance-tls-terminating-proxy-in-rust)

## IO intensive app
### Compression proxy

https://medium.com/swlh/writing-a-proxy-in-rust-and-why-it-is-the-language-of-the-future-265d8bf7c6d2


[internet-broadcasting-service](https://github.com/unpatched/internet-broadcasting-service)

[rust-img-transcoder](https://github.com/brycefisher/rust-img-transcoder)

[tessie](https://github.com/udoprog/tessie)

[rust-ffmpeg](https://github.com/meh/rust-ffmpeg)

[gstreamer-rs](https://github.com/sdroege/gstreamer-rs)

[video_transcoding](https://github.com/donmelton/video_transcoding)
[video-transcoding-scripts](https://github.com/donmelton/video-transcoding-scripts)
