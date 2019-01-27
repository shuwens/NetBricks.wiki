### TLS certs validation
[How Does SSL/TLS Chain Certificates and Its Validation work?](https://www.slashroot.in/how-does-ssltls-chain-certificates-and-its-validation-work)

### Rust lib

* [rustls](https://github.com/ctz/rustls) ([rustls doc](https://docs.rs/rustls/0.15.0/rustls))
* [webpki](https://github.com/briansmith/webpki)
* [CT-logs](https://github.com/ctz/ct-logs) ([CT-logs doc](https://docs.rs/ct-logs/0.5.1/ct_logs/))
* [SCT.rs](https://github.com/ctz/sct.rs) ([SCT.rs doc](https://docs.rs/sct/0.5.0/sct/))
* [native-tls](https://github.com/sfackler/rust-native-tls) ([native-tls doc](https://docs.rs/native-tls/0.2.2/native_tls/)): feels like this one is obsolete

#### Very simple TLS client
```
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
