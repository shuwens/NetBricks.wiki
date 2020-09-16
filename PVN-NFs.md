
<!-- vim-markdown-toc GitLab -->

* [Transcoder](#transcoder)
	* [rust crate](#rust-crate)
	* [videos](#videos)
	* [rust crates](#rust-crates)
	* [working crate](#working-crate)
* [P2P downloader](#p2p-downloader)
	* [Enable random write instead of sequencial](#enable-random-write-instead-of-sequencial)
	* [measurement on disk io](#measurement-on-disk-io)
		* [iostat](#iostat)
	* [Use linux cgroup to limit disk io](#use-linux-cgroup-to-limit-disk-io)
		* [SSD disk speed](#ssd-disk-speed)
	* [rust lib](#rust-lib)
* [TLS validator](#tls-validator)
	* [NetBricks impl](#netbricks-impl)
		* [Example 1: ingraind TLS: w/eBPF ingraind](#example-1-ingraind-tls-webpf-ingraind)
		* [TLS certs validation](#tls-certs-validation)
		* [Rust lib](#rust-lib-1)
			* [Very simple TLS client](#very-simple-tls-client)
		* [DNS mapping validation](#dns-mapping-validation)
			* [Rust lib](#rust-lib-2)
		* [Detect malware in network and block them](#detect-malware-in-network-and-block-them)
* [RDR proxy](#rdr-proxy)
	* [Rust impl](#rust-impl)
	* [Blog](#blog)
	* [IO intensive app](#io-intensive-app)
		* [Compression proxy](#compression-proxy)
	* [the rdr browsing trace](#the-rdr-browsing-trace)

<!-- vim-markdown-toc -->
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

## use Deluge 

https://dev.deluge-torrent.org/wiki/UserGuide/ThinClient

https://whatbox.ca/wiki/Deluge_Console_Documentation


https://manpages.debian.org/unstable/deluge-console/deluge-console.1.en.html

https://www.mankier.com/1/deluge-console



## Use qBitTorrent

https://github.com/fedarovich/qbittorrent-cli/wiki/Getting-Started


### invoke shell cmd

https://github.com/google/rust-shell

https://docs.rs/shellfn/0.1.1/shellfn/

https://crates.io/crates/shell-words

https://crates.io/crates/shellexpand

https://crates.io/crates/run_script




## Enable random write instead of sequencial

https://stackoverflow.com/questions/33192166/write-system-call-c-hdd-sequential-or-random-access

turn off disk write cache

https://stackoverflow.com/questions/20215516/disabling-disk-cache-in-linux

https://unix.stackexchange.com/questions/30286/can-i-configure-my-linux-system-for-more-aggressive-file-system-caching

## measurement on disk io
```bash
ethstatus
```

### iostat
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
```bash
jethros@tuco ~/dev/netbricks:dev> sudo /sbin/sysctl -w vm.drop_caches=3
vm.drop_caches = 3
jethros@tuco ~/dev/netbricks:dev> dd if=tempfile of=/dev/null bs=1M count=1024
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 3.36393 s, 319 MB/s
```
The disk write speed:
```bash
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

### TLS certs validation
[How Does SSL/TLS Chain Certificates and Its Validation work?](https://www.slashroot.in/how-does-ssltls-chain-certificates-and-its-validation-work)

### Rust lib

* [rustls](https://github.com/ctz/rustls) ([rustls doc](https://docs.rs/rustls/0.15.0/rustls))
* [webpki](https://github.com/briansmith/webpki)
* [CT-logs](https://github.com/ctz/ct-logs) ([CT-logs doc](https://docs.rs/ct-logs/0.5.1/ct_logs/))
* [SCT.rs](https://github.com/ctz/sct.rs) ([SCT.rs doc](https://docs.rs/sct/0.5.0/sct/))
* [native-tls](https://github.com/sfackler/rust-native-tls) ([native-tls doc](https://docs.rs/native-tls/0.2.2/native_tls/)): more depend on the platform?

#### Very simple TLS client
```bash
[15:20] jethros@jethros.dev ~/tmp/rustls (master *%) $ ./target/debug/examples/tlsclient --verbose  google.com
Makeing config
Enabling Certificate Transparency!
[2019-01-27T20:20:52Z DEBUG rustls::client::hs] No cached session for DNSNameRef("google.com")
[2019-01-27T20:20:52Z DEBUG rustls::client::hs] Not resuming any session
[2019-01-27T20:20:52Z TRACE rustls::client::hs] Sending ClientHello Message {
    typ: Handshake,
    version: TLSv1_0,
    payload: Handshake(
        HandshakeMessagePayload {
            typ: ClientHello,
            payload: ClientHello(
                ClientHelloPayload {
                    client_version: TLSv1_2,
                    random: Random(
                        [
                            255,
                            25,
                            189,
                            98,
                            10,
                            32,
                            205,
                            182,
                            13,
                            67,
                            145,
                            227,
                            213,
                            46,
                            40,
                            26,
                            2,
                            116,
                            92,
                            244,
                            171,
                            246,
                            110,
                            119,
                            145,
                            227,
                            204,
                            125,
                            2,
                            127,
                            14,
                            58
                        ]
                    ),
                    session_id: SessionID,
                    cipher_suites: [
                        TLS13_CHACHA20_POLY1305_SHA256,
                        TLS13_AES_256_GCM_SHA384,
                        TLS13_AES_128_GCM_SHA256,
                        TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256,
                        TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256,
                        TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
                        TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,
                        TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
                        TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
                        TLS_EMPTY_RENEGOTIATION_INFO_SCSV
                    ],
                    compression_methods: [
                        Null
                    ],
                    extensions: [
                        SupportedVersions(
                            [
                                TLSv1_3,
                                TLSv1_2
                            ]
                        ),
                        ServerName(
                            [
                                ServerName {
                                    typ: HostName,
                                    payload: HostName(
                                        DNSName(
                                            "google.com"
                                        )
                                    )
                                }
                            ]
                        ),
                        ECPointFormats(
                            [
                                Uncompressed
                            ]
                        ),
                        NamedGroups(
                            [
                                X25519,
                                secp384r1,
                                secp256r1
                            ]
                        ),
                        SignatureAlgorithms(
                            [
                                ECDSA_NISTP384_SHA384,
                                ECDSA_NISTP256_SHA256,
                                RSA_PSS_SHA512,
                                RSA_PSS_SHA384,
                                RSA_PSS_SHA256,
                                RSA_PKCS1_SHA512,
                                RSA_PKCS1_SHA384,
                                RSA_PKCS1_SHA256,
                                RSA_PKCS1_SHA1
                            ]
                        ),
                        ExtendedMasterSecretRequest,
                        CertificateStatusRequest(
                            OCSP(
                                OCSPCertificateStatusRequest {
                                    responder_ids: [],
                                    extensions: PayloadU16(
                                        []
                                    )
                                }
                            )
                        ),
                        **SignedCertificateTimestampRequest,**
                        KeyShare(
                            [
                                KeyShareEntry {
                                    group: X25519,
                                    payload: PayloadU16(
                                        [
                                            41,
                                            190,
                                            187,
                                            65,
                                            36,
                                            231,
                                            99,
                                            80,
                                            7,
                                            50,
                                            250,
                                            96,
                                            218,
                                            211,
                                            12,
                                            83,
                                            196,
                                            85,
                                            3,
                                            26,
                                            22,
                                            210,
                                            124,
                                            255,
                                            237,
                                            34,
                                            221,
                                            116,
                                            87,
                                            69,
                                            156,
                                            42
                                        ]
                                    )
                                }
                            ]
                        ),
                        PresharedKeyModes(
                            [
                                PSK_DHE_KE
                            ]
                        ),
                        SessionTicketRequest
                    ]
                }
            )
        }
    )
}
```

### DNS mapping validation

#### Rust lib

* [trust-dns](https://github.com/bluejekyll/trust-dns) ([trust-dns doc]())
### Detect malware in network and block them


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


## the rdr browsing trace

```bash
jethros@saul ~/traces>  tshark -r rdr-browsing-re.pcap  -qz "io,stat,0,COUNT(tcp.flags)tcp.flags==0x12" -z "io,stat,0,COUNT(http.request.method)http.request.method=="GET""

=============================================================
| IO Statistics                                             |
|                                                           |
| Duration: 243.1 secs                                      |
| Interval: 243.1 secs                                      |
|                                                           |
| Col 1: COUNT(http.request.method)http.request.method==GET |
|-----------------------------------------------------------|
|                |1      |                                  |
| Interval       | COUNT |                                  |
|------------------------|                                  |
|   0.0 <> 243.1 |    57 |                                  |
=============================================================

==========================================
| IO Statistics                          |
|                                        |
| Duration: 243.1 secs                   |
| Interval: 243.1 secs                   |
|                                        |
| Col 1: COUNT(tcp.flags)tcp.flags==0x12 |
|----------------------------------------|
|                |1      |               |
| Interval       | COUNT |               |
|------------------------|               |
|   0.0 <> 243.1 |  2122 |               |
==========================================
```
