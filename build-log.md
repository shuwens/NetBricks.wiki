vagrant@ubuntu-bionic ~/dev/netbricks:expr> cd; rm -rf ~/dev/netbricks; git clone https://github.com/jethrosun/NetBricks.git -b expr ~/dev/netbricks; and cd ~/dev/netbricks; and ./build.sh
Cloning into '/home/vagrant/dev/netbricks'...
remote: Enumerating objects: 41269, done.
remote: Counting objects: 100% (854/854), done.
remote: Compressing objects: 100% (386/386), done.
remote: Total 41269 (delta 491), reused 804 (delta 459), pack-reused 40415
Receiving objects: 100% (41269/41269), 96.77 MiB | 31.66 MiB/s, done.
Resolving deltas: 100% (31712/31712), done.
Using Cargo from /home/vagrant/.cargo/bin/cargo
Using /home/vagrant/dev/netbricks/3rdparty/downloads for downloads
Using configuration /home/vagrant/dev/netbricks/3rdparty/dpdk-confs/common_linuxapp-17.08
Fetching http://dpdk.org/browse/dpdk/snapshot/dpdk-17.08.tar.gz
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 11.9M    0 11.9M    0     0  5724k      0 --:--:--  0:00:02 --:--:-- 5721k
dpdk-17.08/.gitattributes
dpdk-17.08/.gitignore
dpdk-17.08/GNUmakefile
dpdk-17.08/LICENSE.GPL
dpdk-17.08/LICENSE.LGPL
dpdk-17.08/MAINTAINERS
dpdk-17.08/Makefile
dpdk-17.08/README
dpdk-17.08/app/
dpdk-17.08/app/Makefile
dpdk-17.08/app/pdump/
dpdk-17.08/app/pdump/Makefile
dpdk-17.08/app/pdump/main.c
dpdk-17.08/app/proc_info/
dpdk-17.08/app/proc_info/Makefile
dpdk-17.08/app/proc_info/main.c
dpdk-17.08/app/test-crypto-perf/
dpdk-17.08/app/test-crypto-perf/Makefile
dpdk-17.08/app/test-crypto-perf/cperf.h
dpdk-17.08/app/test-crypto-perf/cperf_ops.c
dpdk-17.08/app/test-crypto-perf/cperf_ops.h
dpdk-17.08/app/test-crypto-perf/cperf_options.h
dpdk-17.08/app/test-crypto-perf/cperf_options_parsing.c
dpdk-17.08/app/test-crypto-perf/cperf_test_latency.c
dpdk-17.08/app/test-crypto-perf/cperf_test_latency.h
dpdk-17.08/app/test-crypto-perf/cperf_test_throughput.c
dpdk-17.08/app/test-crypto-perf/cperf_test_throughput.h
dpdk-17.08/app/test-crypto-perf/cperf_test_vector_parsing.c
dpdk-17.08/app/test-crypto-perf/cperf_test_vector_parsing.h
dpdk-17.08/app/test-crypto-perf/cperf_test_vectors.c
dpdk-17.08/app/test-crypto-perf/cperf_test_vectors.h
dpdk-17.08/app/test-crypto-perf/cperf_test_verify.c
dpdk-17.08/app/test-crypto-perf/cperf_test_verify.h
dpdk-17.08/app/test-crypto-perf/data/
dpdk-17.08/app/test-crypto-perf/data/aes_cbc_128_sha.data
dpdk-17.08/app/test-crypto-perf/data/aes_cbc_192_sha.data
dpdk-17.08/app/test-crypto-perf/data/aes_cbc_256_sha.data
dpdk-17.08/app/test-crypto-perf/main.c
dpdk-17.08/app/test-eventdev/
dpdk-17.08/app/test-eventdev/Makefile
dpdk-17.08/app/test-eventdev/evt_common.h
dpdk-17.08/app/test-eventdev/evt_main.c
dpdk-17.08/app/test-eventdev/evt_options.c
dpdk-17.08/app/test-eventdev/evt_options.h
dpdk-17.08/app/test-eventdev/evt_test.c
dpdk-17.08/app/test-eventdev/evt_test.h
dpdk-17.08/app/test-eventdev/parser.c
dpdk-17.08/app/test-eventdev/parser.h
dpdk-17.08/app/test-eventdev/test_order_atq.c
dpdk-17.08/app/test-eventdev/test_order_common.c
dpdk-17.08/app/test-eventdev/test_order_common.h
dpdk-17.08/app/test-eventdev/test_order_queue.c
dpdk-17.08/app/test-eventdev/test_perf_atq.c
dpdk-17.08/app/test-eventdev/test_perf_common.c
dpdk-17.08/app/test-eventdev/test_perf_common.h
dpdk-17.08/app/test-eventdev/test_perf_queue.c
dpdk-17.08/app/test-pmd/
dpdk-17.08/app/test-pmd/Makefile
dpdk-17.08/app/test-pmd/cmdline.c
dpdk-17.08/app/test-pmd/cmdline_flow.c
dpdk-17.08/app/test-pmd/config.c
dpdk-17.08/app/test-pmd/csumonly.c
dpdk-17.08/app/test-pmd/flowgen.c
dpdk-17.08/app/test-pmd/icmpecho.c
dpdk-17.08/app/test-pmd/ieee1588fwd.c
dpdk-17.08/app/test-pmd/iofwd.c
dpdk-17.08/app/test-pmd/macfwd.c
dpdk-17.08/app/test-pmd/macswap.c
dpdk-17.08/app/test-pmd/parameters.c
dpdk-17.08/app/test-pmd/rxonly.c
dpdk-17.08/app/test-pmd/testpmd.c
dpdk-17.08/app/test-pmd/testpmd.h
dpdk-17.08/app/test-pmd/txonly.c
dpdk-17.08/buildtools/
dpdk-17.08/buildtools/Makefile
dpdk-17.08/buildtools/auto-config-h.sh
dpdk-17.08/buildtools/gen-build-mk.sh
dpdk-17.08/buildtools/gen-config-h.sh
dpdk-17.08/buildtools/pmdinfogen/
dpdk-17.08/buildtools/pmdinfogen/Makefile
dpdk-17.08/buildtools/pmdinfogen/pmdinfogen.c
dpdk-17.08/buildtools/pmdinfogen/pmdinfogen.h
dpdk-17.08/buildtools/relpath.sh
dpdk-17.08/config/
dpdk-17.08/config/common_armv8a_linuxapp
dpdk-17.08/config/common_base
dpdk-17.08/config/common_bsdapp
dpdk-17.08/config/common_linuxapp
dpdk-17.08/config/defconfig_arm-armv7a-linuxapp-gcc
dpdk-17.08/config/defconfig_arm64-armv8a-linuxapp-clang
dpdk-17.08/config/defconfig_arm64-armv8a-linuxapp-gcc
dpdk-17.08/config/defconfig_arm64-dpaa2-linuxapp-gcc
dpdk-17.08/config/defconfig_arm64-thunderx-linuxapp-gcc
dpdk-17.08/config/defconfig_arm64-xgene1-linuxapp-gcc
dpdk-17.08/config/defconfig_i686-native-linuxapp-gcc
dpdk-17.08/config/defconfig_i686-native-linuxapp-icc
dpdk-17.08/config/defconfig_ppc_64-power8-linuxapp-gcc
dpdk-17.08/config/defconfig_x86_64-native-bsdapp-clang
dpdk-17.08/config/defconfig_x86_64-native-bsdapp-gcc
dpdk-17.08/config/defconfig_x86_64-native-linuxapp-clang
dpdk-17.08/config/defconfig_x86_64-native-linuxapp-gcc
dpdk-17.08/config/defconfig_x86_64-native-linuxapp-icc
dpdk-17.08/config/defconfig_x86_x32-native-linuxapp-gcc
dpdk-17.08/devtools/
dpdk-17.08/devtools/build-tags.sh
dpdk-17.08/devtools/check-dup-includes.sh
dpdk-17.08/devtools/check-git-log.sh
dpdk-17.08/devtools/check-includes.sh
dpdk-17.08/devtools/check-maintainers.sh
dpdk-17.08/devtools/checkpatches.sh
dpdk-17.08/devtools/cocci.sh
dpdk-17.08/devtools/cocci/
dpdk-17.08/devtools/cocci/mtod-offset.cocci
dpdk-17.08/devtools/git-log-fixes.sh
dpdk-17.08/devtools/load-devel-config
dpdk-17.08/devtools/test-build.sh
dpdk-17.08/devtools/test-null.sh
dpdk-17.08/devtools/validate-abi.sh
dpdk-17.08/doc/
dpdk-17.08/doc/api/
dpdk-17.08/doc/api/doxy-api-index.md
dpdk-17.08/doc/api/doxy-api.conf
dpdk-17.08/doc/api/doxy-html-custom.sh
dpdk-17.08/doc/build-sdk-quick.txt
dpdk-17.08/doc/guides/
dpdk-17.08/doc/guides/conf.py
dpdk-17.08/doc/guides/contributing/
dpdk-17.08/doc/guides/contributing/cheatsheet.rst
dpdk-17.08/doc/guides/contributing/coding_style.rst
dpdk-17.08/doc/guides/contributing/design.rst
dpdk-17.08/doc/guides/contributing/documentation.rst
dpdk-17.08/doc/guides/contributing/img/
dpdk-17.08/doc/guides/contributing/img/patch_cheatsheet.svg
dpdk-17.08/doc/guides/contributing/index.rst
dpdk-17.08/doc/guides/contributing/patches.rst
dpdk-17.08/doc/guides/contributing/stable.rst
dpdk-17.08/doc/guides/contributing/versioning.rst
dpdk-17.08/doc/guides/cryptodevs/
dpdk-17.08/doc/guides/cryptodevs/aesni_gcm.rst
dpdk-17.08/doc/guides/cryptodevs/aesni_mb.rst
dpdk-17.08/doc/guides/cryptodevs/armv8.rst
dpdk-17.08/doc/guides/cryptodevs/dpaa2_sec.rst
dpdk-17.08/doc/guides/cryptodevs/features/
dpdk-17.08/doc/guides/cryptodevs/features/aesni_gcm.ini
dpdk-17.08/doc/guides/cryptodevs/features/aesni_mb.ini
dpdk-17.08/doc/guides/cryptodevs/features/armv8.ini
dpdk-17.08/doc/guides/cryptodevs/features/default.ini
dpdk-17.08/doc/guides/cryptodevs/features/dpaa2_sec.ini
dpdk-17.08/doc/guides/cryptodevs/features/kasumi.ini
dpdk-17.08/doc/guides/cryptodevs/features/null.ini
dpdk-17.08/doc/guides/cryptodevs/features/openssl.ini
dpdk-17.08/doc/guides/cryptodevs/features/qat.ini
dpdk-17.08/doc/guides/cryptodevs/features/snow3g.ini
dpdk-17.08/doc/guides/cryptodevs/features/zuc.ini
dpdk-17.08/doc/guides/cryptodevs/img/
dpdk-17.08/doc/guides/cryptodevs/img/scheduler-overview.svg
dpdk-17.08/doc/guides/cryptodevs/index.rst
dpdk-17.08/doc/guides/cryptodevs/kasumi.rst
dpdk-17.08/doc/guides/cryptodevs/null.rst
dpdk-17.08/doc/guides/cryptodevs/openssl.rst
dpdk-17.08/doc/guides/cryptodevs/overview.rst
dpdk-17.08/doc/guides/cryptodevs/qat.rst
dpdk-17.08/doc/guides/cryptodevs/scheduler.rst
dpdk-17.08/doc/guides/cryptodevs/snow3g.rst
dpdk-17.08/doc/guides/cryptodevs/zuc.rst
dpdk-17.08/doc/guides/eventdevs/
dpdk-17.08/doc/guides/eventdevs/dpaa2.rst
dpdk-17.08/doc/guides/eventdevs/index.rst
dpdk-17.08/doc/guides/eventdevs/octeontx.rst
dpdk-17.08/doc/guides/eventdevs/sw.rst
dpdk-17.08/doc/guides/faq/
dpdk-17.08/doc/guides/faq/faq.rst
dpdk-17.08/doc/guides/faq/index.rst
dpdk-17.08/doc/guides/freebsd_gsg/
dpdk-17.08/doc/guides/freebsd_gsg/build_dpdk.rst
dpdk-17.08/doc/guides/freebsd_gsg/build_sample_apps.rst
dpdk-17.08/doc/guides/freebsd_gsg/index.rst
dpdk-17.08/doc/guides/freebsd_gsg/install_from_ports.rst
dpdk-17.08/doc/guides/freebsd_gsg/intro.rst
dpdk-17.08/doc/guides/howto/
dpdk-17.08/doc/guides/howto/flow_bifurcation.rst
dpdk-17.08/doc/guides/howto/img/
dpdk-17.08/doc/guides/howto/img/flow_bifurcation_overview.svg
dpdk-17.08/doc/guides/howto/img/ixgbe_bifu_queue_idx.svg
dpdk-17.08/doc/guides/howto/img/lm_bond_virtio_sriov.svg
dpdk-17.08/doc/guides/howto/img/lm_vhost_user.svg
dpdk-17.08/doc/guides/howto/img/packet_capture_framework.svg
dpdk-17.08/doc/guides/howto/img/pvp_2nics.svg
dpdk-17.08/doc/guides/howto/img/use_models_for_running_dpdk_in_containers.svg
dpdk-17.08/doc/guides/howto/img/vf_daemon_overview.svg
dpdk-17.08/doc/guides/howto/img/virtio_user_as_exceptional_path.svg
dpdk-17.08/doc/guides/howto/img/virtio_user_for_container_networking.svg
dpdk-17.08/doc/guides/howto/index.rst
dpdk-17.08/doc/guides/howto/lm_bond_virtio_sriov.rst
dpdk-17.08/doc/guides/howto/lm_virtio_vhost_user.rst
dpdk-17.08/doc/guides/howto/packet_capture_framework.rst
dpdk-17.08/doc/guides/howto/pvp_reference_benchmark.rst
dpdk-17.08/doc/guides/howto/vfd.rst
dpdk-17.08/doc/guides/howto/virtio_user_as_exceptional_path.rst
dpdk-17.08/doc/guides/howto/virtio_user_for_container_networking.rst
dpdk-17.08/doc/guides/index.rst
dpdk-17.08/doc/guides/linux_gsg/
dpdk-17.08/doc/guides/linux_gsg/build_dpdk.rst
dpdk-17.08/doc/guides/linux_gsg/build_sample_apps.rst
dpdk-17.08/doc/guides/linux_gsg/enable_func.rst
dpdk-17.08/doc/guides/linux_gsg/index.rst
dpdk-17.08/doc/guides/linux_gsg/intro.rst
dpdk-17.08/doc/guides/linux_gsg/linux_drivers.rst
dpdk-17.08/doc/guides/linux_gsg/nic_perf_intel_platform.rst
dpdk-17.08/doc/guides/linux_gsg/quick_start.rst
dpdk-17.08/doc/guides/linux_gsg/sys_reqs.rst
dpdk-17.08/doc/guides/nics/
dpdk-17.08/doc/guides/nics/ark.rst
dpdk-17.08/doc/guides/nics/avp.rst
dpdk-17.08/doc/guides/nics/bnx2x.rst
dpdk-17.08/doc/guides/nics/bnxt.rst
dpdk-17.08/doc/guides/nics/build_and_test.rst
dpdk-17.08/doc/guides/nics/cxgbe.rst
dpdk-17.08/doc/guides/nics/dpaa2.rst
dpdk-17.08/doc/guides/nics/e1000em.rst
dpdk-17.08/doc/guides/nics/ena.rst
dpdk-17.08/doc/guides/nics/enic.rst
dpdk-17.08/doc/guides/nics/fail_safe.rst
dpdk-17.08/doc/guides/nics/features.rst
dpdk-17.08/doc/guides/nics/features/
dpdk-17.08/doc/guides/nics/features/afpacket.ini
dpdk-17.08/doc/guides/nics/features/ark.ini
dpdk-17.08/doc/guides/nics/features/avp.ini
dpdk-17.08/doc/guides/nics/features/bnx2x.ini
dpdk-17.08/doc/guides/nics/features/bnx2x_vf.ini
dpdk-17.08/doc/guides/nics/features/bnxt.ini
dpdk-17.08/doc/guides/nics/features/bonding.ini
dpdk-17.08/doc/guides/nics/features/cxgbe.ini
dpdk-17.08/doc/guides/nics/features/default.ini
dpdk-17.08/doc/guides/nics/features/dpaa2.ini
dpdk-17.08/doc/guides/nics/features/e1000.ini
dpdk-17.08/doc/guides/nics/features/ena.ini
dpdk-17.08/doc/guides/nics/features/enic.ini
dpdk-17.08/doc/guides/nics/features/failsafe.ini
dpdk-17.08/doc/guides/nics/features/fm10k.ini
dpdk-17.08/doc/guides/nics/features/fm10k_vec.ini
dpdk-17.08/doc/guides/nics/features/fm10k_vf.ini
dpdk-17.08/doc/guides/nics/features/fm10k_vf_vec.ini
dpdk-17.08/doc/guides/nics/features/i40e.ini
dpdk-17.08/doc/guides/nics/features/i40e_vec.ini
dpdk-17.08/doc/guides/nics/features/i40e_vf.ini
dpdk-17.08/doc/guides/nics/features/i40e_vf_vec.ini
dpdk-17.08/doc/guides/nics/features/igb.ini
dpdk-17.08/doc/guides/nics/features/igb_vf.ini
dpdk-17.08/doc/guides/nics/features/ixgbe.ini
dpdk-17.08/doc/guides/nics/features/ixgbe_vec.ini
dpdk-17.08/doc/guides/nics/features/ixgbe_vf.ini
dpdk-17.08/doc/guides/nics/features/ixgbe_vf_vec.ini
dpdk-17.08/doc/guides/nics/features/kni.ini
dpdk-17.08/doc/guides/nics/features/liquidio.ini
dpdk-17.08/doc/guides/nics/features/mlx4.ini
dpdk-17.08/doc/guides/nics/features/mlx5.ini
dpdk-17.08/doc/guides/nics/features/nfp.ini
dpdk-17.08/doc/guides/nics/features/null.ini
dpdk-17.08/doc/guides/nics/features/pcap.ini
dpdk-17.08/doc/guides/nics/features/qede.ini
dpdk-17.08/doc/guides/nics/features/qede_vf.ini
dpdk-17.08/doc/guides/nics/features/ring.ini
dpdk-17.08/doc/guides/nics/features/sfc_efx.ini
dpdk-17.08/doc/guides/nics/features/szedata2.ini
dpdk-17.08/doc/guides/nics/features/tap.ini
dpdk-17.08/doc/guides/nics/features/thunderx.ini
dpdk-17.08/doc/guides/nics/features/vhost.ini
dpdk-17.08/doc/guides/nics/features/virtio.ini
dpdk-17.08/doc/guides/nics/features/virtio_vec.ini
dpdk-17.08/doc/guides/nics/features/vmxnet3.ini
dpdk-17.08/doc/guides/nics/features/xenvirt.ini
dpdk-17.08/doc/guides/nics/fm10k.rst
dpdk-17.08/doc/guides/nics/i40e.rst
dpdk-17.08/doc/guides/nics/img/
dpdk-17.08/doc/guides/nics/img/console.png
dpdk-17.08/doc/guides/nics/img/fast_pkt_proc.png
dpdk-17.08/doc/guides/nics/img/forward_stats.png
dpdk-17.08/doc/guides/nics/img/host_vm_comms.png
dpdk-17.08/doc/guides/nics/img/host_vm_comms_qemu.png
dpdk-17.08/doc/guides/nics/img/intel_perf_test_setup.svg
dpdk-17.08/doc/guides/nics/img/inter_vm_comms.png
dpdk-17.08/doc/guides/nics/img/perf_benchmark.png
dpdk-17.08/doc/guides/nics/img/single_port_nic.png
dpdk-17.08/doc/guides/nics/img/vm_vm_comms.png
dpdk-17.08/doc/guides/nics/img/vmxnet3_int.png
dpdk-17.08/doc/guides/nics/img/vswitch_vm.png
dpdk-17.08/doc/guides/nics/index.rst
dpdk-17.08/doc/guides/nics/intel_vf.rst
dpdk-17.08/doc/guides/nics/ixgbe.rst
dpdk-17.08/doc/guides/nics/kni.rst
dpdk-17.08/doc/guides/nics/liquidio.rst
dpdk-17.08/doc/guides/nics/mlx4.rst
dpdk-17.08/doc/guides/nics/mlx5.rst
dpdk-17.08/doc/guides/nics/nfp.rst
dpdk-17.08/doc/guides/nics/overview.rst
dpdk-17.08/doc/guides/nics/pcap_ring.rst
dpdk-17.08/doc/guides/nics/qede.rst
dpdk-17.08/doc/guides/nics/sfc_efx.rst
dpdk-17.08/doc/guides/nics/szedata2.rst
dpdk-17.08/doc/guides/nics/tap.rst
dpdk-17.08/doc/guides/nics/thunderx.rst
dpdk-17.08/doc/guides/nics/vhost.rst
dpdk-17.08/doc/guides/nics/virtio.rst
dpdk-17.08/doc/guides/nics/vmxnet3.rst
dpdk-17.08/doc/guides/prog_guide/
dpdk-17.08/doc/guides/prog_guide/build_app.rst
dpdk-17.08/doc/guides/prog_guide/cryptodev_lib.rst
dpdk-17.08/doc/guides/prog_guide/dev_kit_build_system.rst
dpdk-17.08/doc/guides/prog_guide/dev_kit_root_make_help.rst
dpdk-17.08/doc/guides/prog_guide/efd_lib.rst
dpdk-17.08/doc/guides/prog_guide/env_abstraction_layer.rst
dpdk-17.08/doc/guides/prog_guide/eventdev.rst
dpdk-17.08/doc/guides/prog_guide/ext_app_lib_make_help.rst
dpdk-17.08/doc/guides/prog_guide/extend_dpdk.rst
dpdk-17.08/doc/guides/prog_guide/generic_receive_offload_lib.rst
dpdk-17.08/doc/guides/prog_guide/glossary.rst
dpdk-17.08/doc/guides/prog_guide/hash_lib.rst
dpdk-17.08/doc/guides/prog_guide/img/
dpdk-17.08/doc/guides/prog_guide/img/architecture-overview.svg
dpdk-17.08/doc/guides/prog_guide/img/blk_diag_dropper.png
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-0.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-1.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-2.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-3.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-4.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-mode-5.svg
dpdk-17.08/doc/guides/prog_guide/img/bond-overview.svg
dpdk-17.08/doc/guides/prog_guide/img/crypto_op.svg
dpdk-17.08/doc/guides/prog_guide/img/crypto_xform_chain.svg
dpdk-17.08/doc/guides/prog_guide/img/cryptodev_sym_sess.svg
dpdk-17.08/doc/guides/prog_guide/img/data_struct_per_port.png
dpdk-17.08/doc/guides/prog_guide/img/drop_probability_eq3.png
dpdk-17.08/doc/guides/prog_guide/img/drop_probability_eq4.png
dpdk-17.08/doc/guides/prog_guide/img/drop_probability_graph.png
dpdk-17.08/doc/guides/prog_guide/img/efd_i1.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i10.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i11.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i12.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i2.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i3.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i4.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i5.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i6.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i7.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i8.svg
dpdk-17.08/doc/guides/prog_guide/img/efd_i9.svg
dpdk-17.08/doc/guides/prog_guide/img/eq2_expression.png
dpdk-17.08/doc/guides/prog_guide/img/eq2_factor.png
dpdk-17.08/doc/guides/prog_guide/img/eventdev_usage.svg
dpdk-17.08/doc/guides/prog_guide/img/ewma_filter_eq_1.png
dpdk-17.08/doc/guides/prog_guide/img/ewma_filter_eq_2.png
dpdk-17.08/doc/guides/prog_guide/img/ex_data_flow_tru_dropper.png
dpdk-17.08/doc/guides/prog_guide/img/figure32.png
dpdk-17.08/doc/guides/prog_guide/img/figure33.png
dpdk-17.08/doc/guides/prog_guide/img/figure34.png
dpdk-17.08/doc/guides/prog_guide/img/figure35.png
dpdk-17.08/doc/guides/prog_guide/img/figure37.png
dpdk-17.08/doc/guides/prog_guide/img/figure38.png
dpdk-17.08/doc/guides/prog_guide/img/figure39.png
dpdk-17.08/doc/guides/prog_guide/img/flow_tru_droppper.png
dpdk-17.08/doc/guides/prog_guide/img/hier_sched_blk.png
dpdk-17.08/doc/guides/prog_guide/img/kernel_nic_intf.png
dpdk-17.08/doc/guides/prog_guide/img/kni_traffic_flow.png
dpdk-17.08/doc/guides/prog_guide/img/linuxapp_launch.svg
dpdk-17.08/doc/guides/prog_guide/img/m_definition.png
dpdk-17.08/doc/guides/prog_guide/img/malloc_heap.svg
dpdk-17.08/doc/guides/prog_guide/img/mbuf1.svg
dpdk-17.08/doc/guides/prog_guide/img/mbuf2.svg
dpdk-17.08/doc/guides/prog_guide/img/memory-management.svg
dpdk-17.08/doc/guides/prog_guide/img/memory-management2.svg
dpdk-17.08/doc/guides/prog_guide/img/mempool.svg
dpdk-17.08/doc/guides/prog_guide/img/multi_process_memory.svg
dpdk-17.08/doc/guides/prog_guide/img/packet_distributor1.png
dpdk-17.08/doc/guides/prog_guide/img/packet_distributor2.png
dpdk-17.08/doc/guides/prog_guide/img/pipe_prefetch_sm.png
dpdk-17.08/doc/guides/prog_guide/img/pkt_drop_probability.png
dpdk-17.08/doc/guides/prog_guide/img/pkt_flow_kni.png
dpdk-17.08/doc/guides/prog_guide/img/pkt_proc_pipeline_qos.png
dpdk-17.08/doc/guides/prog_guide/img/prefetch_pipeline.png
dpdk-17.08/doc/guides/prog_guide/img/ring-dequeue1.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-dequeue2.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-dequeue3.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-enqueue1.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-enqueue2.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-enqueue3.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-modulo1.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-modulo2.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-mp-enqueue1.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-mp-enqueue2.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-mp-enqueue3.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-mp-enqueue4.svg
dpdk-17.08/doc/guides/prog_guide/img/ring-mp-enqueue5.svg
dpdk-17.08/doc/guides/prog_guide/img/ring1.svg
dpdk-17.08/doc/guides/prog_guide/img/sched_hier_per_port.png
dpdk-17.08/doc/guides/prog_guide/img/tbl24_tbl8.png
dpdk-17.08/doc/guides/prog_guide/img/tbl24_tbl8_tbl8.png
dpdk-17.08/doc/guides/prog_guide/img/vhost_net_arch.png
dpdk-17.08/doc/guides/prog_guide/index.rst
dpdk-17.08/doc/guides/prog_guide/intro.rst
dpdk-17.08/doc/guides/prog_guide/ip_fragment_reassembly_lib.rst
dpdk-17.08/doc/guides/prog_guide/kernel_nic_interface.rst
dpdk-17.08/doc/guides/prog_guide/link_bonding_poll_mode_drv_lib.rst
dpdk-17.08/doc/guides/prog_guide/lpm6_lib.rst
dpdk-17.08/doc/guides/prog_guide/lpm_lib.rst
dpdk-17.08/doc/guides/prog_guide/mbuf_lib.rst
dpdk-17.08/doc/guides/prog_guide/mempool_lib.rst
dpdk-17.08/doc/guides/prog_guide/metrics_lib.rst
dpdk-17.08/doc/guides/prog_guide/multi_proc_support.rst
dpdk-17.08/doc/guides/prog_guide/overview.rst
dpdk-17.08/doc/guides/prog_guide/packet_classif_access_ctrl.rst
dpdk-17.08/doc/guides/prog_guide/packet_distrib_lib.rst
dpdk-17.08/doc/guides/prog_guide/packet_framework.rst
dpdk-17.08/doc/guides/prog_guide/pdump_lib.rst
dpdk-17.08/doc/guides/prog_guide/perf_opt_guidelines.rst
dpdk-17.08/doc/guides/prog_guide/poll_mode_drv.rst
dpdk-17.08/doc/guides/prog_guide/port_hotplug_framework.rst
dpdk-17.08/doc/guides/prog_guide/power_man.rst
dpdk-17.08/doc/guides/prog_guide/profile_app.rst
dpdk-17.08/doc/guides/prog_guide/qos_framework.rst
dpdk-17.08/doc/guides/prog_guide/reorder_lib.rst
dpdk-17.08/doc/guides/prog_guide/ring_lib.rst
dpdk-17.08/doc/guides/prog_guide/rte_flow.rst
dpdk-17.08/doc/guides/prog_guide/service_cores.rst
dpdk-17.08/doc/guides/prog_guide/source_org.rst
dpdk-17.08/doc/guides/prog_guide/thread_safety_dpdk_functions.rst
dpdk-17.08/doc/guides/prog_guide/timer_lib.rst
dpdk-17.08/doc/guides/prog_guide/traffic_management.rst
dpdk-17.08/doc/guides/prog_guide/vhost_lib.rst
dpdk-17.08/doc/guides/prog_guide/writing_efficient_code.rst
dpdk-17.08/doc/guides/rel_notes/
dpdk-17.08/doc/guides/rel_notes/deprecation.rst
dpdk-17.08/doc/guides/rel_notes/index.rst
dpdk-17.08/doc/guides/rel_notes/known_issues.rst
dpdk-17.08/doc/guides/rel_notes/rel_description.rst
dpdk-17.08/doc/guides/rel_notes/release_16_04.rst
dpdk-17.08/doc/guides/rel_notes/release_16_07.rst
dpdk-17.08/doc/guides/rel_notes/release_16_11.rst
dpdk-17.08/doc/guides/rel_notes/release_17_02.rst
dpdk-17.08/doc/guides/rel_notes/release_17_05.rst
dpdk-17.08/doc/guides/rel_notes/release_17_08.rst
dpdk-17.08/doc/guides/rel_notes/release_1_8.rst
dpdk-17.08/doc/guides/rel_notes/release_2_0.rst
dpdk-17.08/doc/guides/rel_notes/release_2_1.rst
dpdk-17.08/doc/guides/rel_notes/release_2_2.rst
dpdk-17.08/doc/guides/sample_app_ug/
dpdk-17.08/doc/guides/sample_app_ug/cmd_line.rst
dpdk-17.08/doc/guides/sample_app_ug/dist_app.rst
dpdk-17.08/doc/guides/sample_app_ug/ethtool.rst
dpdk-17.08/doc/guides/sample_app_ug/eventdev_pipeline_sw_pmd.rst
dpdk-17.08/doc/guides/sample_app_ug/exception_path.rst
dpdk-17.08/doc/guides/sample_app_ug/hello_world.rst
dpdk-17.08/doc/guides/sample_app_ug/img/
dpdk-17.08/doc/guides/sample_app_ug/img/client_svr_sym_multi_proc_app.png
dpdk-17.08/doc/guides/sample_app_ug/img/dist_app.svg
dpdk-17.08/doc/guides/sample_app_ug/img/dist_perf.svg
dpdk-17.08/doc/guides/sample_app_ug/img/example_rules.png
dpdk-17.08/doc/guides/sample_app_ug/img/exception_path_example.svg
dpdk-17.08/doc/guides/sample_app_ug/img/ip_pipelines_1.svg
dpdk-17.08/doc/guides/sample_app_ug/img/ip_pipelines_2.svg
dpdk-17.08/doc/guides/sample_app_ug/img/ip_pipelines_3.svg
dpdk-17.08/doc/guides/sample_app_ug/img/ipsec_endpoints.svg
dpdk-17.08/doc/guides/sample_app_ug/img/ipv4_acl_rule.png
dpdk-17.08/doc/guides/sample_app_ug/img/kernel_nic.png
dpdk-17.08/doc/guides/sample_app_ug/img/l2_fwd_benchmark_setup.svg
dpdk-17.08/doc/guides/sample_app_ug/img/l2_fwd_encrypt_flow.svg
dpdk-17.08/doc/guides/sample_app_ug/img/l2_fwd_virtenv_benchmark_setup.png
dpdk-17.08/doc/guides/sample_app_ug/img/l2_fwd_vm2vm.svg
dpdk-17.08/doc/guides/sample_app_ug/img/load_bal_app_arch.png
dpdk-17.08/doc/guides/sample_app_ug/img/master_slave_proc.png
dpdk-17.08/doc/guides/sample_app_ug/img/overlay_networking.svg
dpdk-17.08/doc/guides/sample_app_ug/img/performance_thread_1.svg
dpdk-17.08/doc/guides/sample_app_ug/img/performance_thread_2.svg
dpdk-17.08/doc/guides/sample_app_ug/img/pipeline_overview.png
dpdk-17.08/doc/guides/sample_app_ug/img/ptpclient.svg
dpdk-17.08/doc/guides/sample_app_ug/img/qos_sched_app_arch.png
dpdk-17.08/doc/guides/sample_app_ug/img/quickassist_block_diagram.png
dpdk-17.08/doc/guides/sample_app_ug/img/ring_pipeline_perf_setup.png
dpdk-17.08/doc/guides/sample_app_ug/img/server_node_efd.svg
dpdk-17.08/doc/guides/sample_app_ug/img/slave_proc_recov.png
dpdk-17.08/doc/guides/sample_app_ug/img/sym_multi_proc_app.png
dpdk-17.08/doc/guides/sample_app_ug/img/tep_termination_arch.svg
dpdk-17.08/doc/guides/sample_app_ug/img/test_pipeline_app.png
dpdk-17.08/doc/guides/sample_app_ug/img/threads_pipelines.png
dpdk-17.08/doc/guides/sample_app_ug/img/vm_power_mgr_highlevel.svg
dpdk-17.08/doc/guides/sample_app_ug/img/vm_power_mgr_vm_request_seq.svg
dpdk-17.08/doc/guides/sample_app_ug/img/vmdq_dcb_example.svg
dpdk-17.08/doc/guides/sample_app_ug/index.rst
dpdk-17.08/doc/guides/sample_app_ug/intro.rst
dpdk-17.08/doc/guides/sample_app_ug/ip_frag.rst
dpdk-17.08/doc/guides/sample_app_ug/ip_pipeline.rst
dpdk-17.08/doc/guides/sample_app_ug/ip_reassembly.rst
dpdk-17.08/doc/guides/sample_app_ug/ipsec_secgw.rst
dpdk-17.08/doc/guides/sample_app_ug/ipv4_multicast.rst
dpdk-17.08/doc/guides/sample_app_ug/keep_alive.rst
dpdk-17.08/doc/guides/sample_app_ug/kernel_nic_interface.rst
dpdk-17.08/doc/guides/sample_app_ug/l2_forward_cat.rst
dpdk-17.08/doc/guides/sample_app_ug/l2_forward_crypto.rst
dpdk-17.08/doc/guides/sample_app_ug/l2_forward_job_stats.rst
dpdk-17.08/doc/guides/sample_app_ug/l2_forward_real_virtual.rst
dpdk-17.08/doc/guides/sample_app_ug/l3_forward.rst
dpdk-17.08/doc/guides/sample_app_ug/l3_forward_access_ctrl.rst
dpdk-17.08/doc/guides/sample_app_ug/l3_forward_power_man.rst
dpdk-17.08/doc/guides/sample_app_ug/l3_forward_virtual.rst
dpdk-17.08/doc/guides/sample_app_ug/link_status_intr.rst
dpdk-17.08/doc/guides/sample_app_ug/load_balancer.rst
dpdk-17.08/doc/guides/sample_app_ug/multi_process.rst
dpdk-17.08/doc/guides/sample_app_ug/netmap_compatibility.rst
dpdk-17.08/doc/guides/sample_app_ug/packet_ordering.rst
dpdk-17.08/doc/guides/sample_app_ug/performance_thread.rst
dpdk-17.08/doc/guides/sample_app_ug/ptpclient.rst
dpdk-17.08/doc/guides/sample_app_ug/qos_metering.rst
dpdk-17.08/doc/guides/sample_app_ug/qos_scheduler.rst
dpdk-17.08/doc/guides/sample_app_ug/quota_watermark.rst
dpdk-17.08/doc/guides/sample_app_ug/rxtx_callbacks.rst
dpdk-17.08/doc/guides/sample_app_ug/server_node_efd.rst
dpdk-17.08/doc/guides/sample_app_ug/skeleton.rst
dpdk-17.08/doc/guides/sample_app_ug/tep_termination.rst
dpdk-17.08/doc/guides/sample_app_ug/test_pipeline.rst
dpdk-17.08/doc/guides/sample_app_ug/timer.rst
dpdk-17.08/doc/guides/sample_app_ug/vhost.rst
dpdk-17.08/doc/guides/sample_app_ug/vhost_scsi.rst
dpdk-17.08/doc/guides/sample_app_ug/vm_power_management.rst
dpdk-17.08/doc/guides/sample_app_ug/vmdq_dcb_forwarding.rst
dpdk-17.08/doc/guides/testpmd_app_ug/
dpdk-17.08/doc/guides/testpmd_app_ug/build_app.rst
dpdk-17.08/doc/guides/testpmd_app_ug/index.rst
dpdk-17.08/doc/guides/testpmd_app_ug/intro.rst
dpdk-17.08/doc/guides/testpmd_app_ug/run_app.rst
dpdk-17.08/doc/guides/testpmd_app_ug/testpmd_funcs.rst
dpdk-17.08/doc/guides/tools/
dpdk-17.08/doc/guides/tools/cryptoperf.rst
dpdk-17.08/doc/guides/tools/devbind.rst
dpdk-17.08/doc/guides/tools/img/
dpdk-17.08/doc/guides/tools/img/eventdev_order_atq_test.svg
dpdk-17.08/doc/guides/tools/img/eventdev_order_queue_test.svg
dpdk-17.08/doc/guides/tools/img/eventdev_perf_atq_test.svg
dpdk-17.08/doc/guides/tools/img/eventdev_perf_queue_test.svg
dpdk-17.08/doc/guides/tools/index.rst
dpdk-17.08/doc/guides/tools/pdump.rst
dpdk-17.08/doc/guides/tools/pmdinfo.rst
dpdk-17.08/doc/guides/tools/proc_info.rst
dpdk-17.08/doc/guides/tools/testeventdev.rst
dpdk-17.08/doc/guides/xen/
dpdk-17.08/doc/guides/xen/img/
dpdk-17.08/doc/guides/xen/img/dpdk_xen_pkt_switch.png
dpdk-17.08/doc/guides/xen/img/grant_refs.png
dpdk-17.08/doc/guides/xen/img/grant_table.png
dpdk-17.08/doc/guides/xen/index.rst
dpdk-17.08/doc/guides/xen/pkt_switch.rst
dpdk-17.08/doc/logo/
dpdk-17.08/doc/logo/DPDK_logo_horizontal_tag.png
dpdk-17.08/doc/logo/DPDK_logo_vertical_rev_small.png
dpdk-17.08/drivers/
dpdk-17.08/drivers/Makefile
dpdk-17.08/drivers/bus/
dpdk-17.08/drivers/bus/Makefile
dpdk-17.08/drivers/bus/fslmc/
dpdk-17.08/drivers/bus/fslmc/Makefile
dpdk-17.08/drivers/bus/fslmc/fslmc_bus.c
dpdk-17.08/drivers/bus/fslmc/fslmc_logs.h
dpdk-17.08/drivers/bus/fslmc/fslmc_vfio.c
dpdk-17.08/drivers/bus/fslmc/fslmc_vfio.h
dpdk-17.08/drivers/bus/fslmc/mc/
dpdk-17.08/drivers/bus/fslmc/mc/dpbp.c
dpdk-17.08/drivers/bus/fslmc/mc/dpci.c
dpdk-17.08/drivers/bus/fslmc/mc/dpcon.c
dpdk-17.08/drivers/bus/fslmc/mc/dpio.c
dpdk-17.08/drivers/bus/fslmc/mc/dpmng.c
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpbp.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpbp_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpci.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpci_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpcon.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpcon_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpio.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpio_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpmng.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_dpmng_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_mc_cmd.h
dpdk-17.08/drivers/bus/fslmc/mc/fsl_mc_sys.h
dpdk-17.08/drivers/bus/fslmc/mc/mc_sys.c
dpdk-17.08/drivers/bus/fslmc/portal/
dpdk-17.08/drivers/bus/fslmc/portal/dpaa2_hw_dpbp.c
dpdk-17.08/drivers/bus/fslmc/portal/dpaa2_hw_dpci.c
dpdk-17.08/drivers/bus/fslmc/portal/dpaa2_hw_dpio.c
dpdk-17.08/drivers/bus/fslmc/portal/dpaa2_hw_dpio.h
dpdk-17.08/drivers/bus/fslmc/portal/dpaa2_hw_pvt.h
dpdk-17.08/drivers/bus/fslmc/qbman/
dpdk-17.08/drivers/bus/fslmc/qbman/include/
dpdk-17.08/drivers/bus/fslmc/qbman/include/compat.h
dpdk-17.08/drivers/bus/fslmc/qbman/include/fsl_qbman_base.h
dpdk-17.08/drivers/bus/fslmc/qbman/include/fsl_qbman_portal.h
dpdk-17.08/drivers/bus/fslmc/qbman/qbman_portal.c
dpdk-17.08/drivers/bus/fslmc/qbman/qbman_portal.h
dpdk-17.08/drivers/bus/fslmc/qbman/qbman_private.h
dpdk-17.08/drivers/bus/fslmc/qbman/qbman_sys.h
dpdk-17.08/drivers/bus/fslmc/qbman/qbman_sys_decl.h
dpdk-17.08/drivers/bus/fslmc/rte_bus_fslmc_version.map
dpdk-17.08/drivers/bus/fslmc/rte_fslmc.h
dpdk-17.08/drivers/crypto/
dpdk-17.08/drivers/crypto/Makefile
dpdk-17.08/drivers/crypto/aesni_gcm/
dpdk-17.08/drivers/crypto/aesni_gcm/Makefile
dpdk-17.08/drivers/crypto/aesni_gcm/aesni_gcm_ops.h
dpdk-17.08/drivers/crypto/aesni_gcm/aesni_gcm_pmd.c
dpdk-17.08/drivers/crypto/aesni_gcm/aesni_gcm_pmd_ops.c
dpdk-17.08/drivers/crypto/aesni_gcm/aesni_gcm_pmd_private.h
dpdk-17.08/drivers/crypto/aesni_gcm/rte_pmd_aesni_gcm_version.map
dpdk-17.08/drivers/crypto/aesni_mb/
dpdk-17.08/drivers/crypto/aesni_mb/Makefile
dpdk-17.08/drivers/crypto/aesni_mb/aesni_mb_ops.h
dpdk-17.08/drivers/crypto/aesni_mb/rte_aesni_mb_pmd.c
dpdk-17.08/drivers/crypto/aesni_mb/rte_aesni_mb_pmd_ops.c
dpdk-17.08/drivers/crypto/aesni_mb/rte_aesni_mb_pmd_private.h
dpdk-17.08/drivers/crypto/aesni_mb/rte_pmd_aesni_version.map
dpdk-17.08/drivers/crypto/armv8/
dpdk-17.08/drivers/crypto/armv8/Makefile
dpdk-17.08/drivers/crypto/armv8/rte_armv8_pmd.c
dpdk-17.08/drivers/crypto/armv8/rte_armv8_pmd_ops.c
dpdk-17.08/drivers/crypto/armv8/rte_armv8_pmd_private.h
dpdk-17.08/drivers/crypto/armv8/rte_armv8_pmd_version.map
dpdk-17.08/drivers/crypto/dpaa2_sec/
dpdk-17.08/drivers/crypto/dpaa2_sec/Makefile
dpdk-17.08/drivers/crypto/dpaa2_sec/dpaa2_sec_dpseci.c
dpdk-17.08/drivers/crypto/dpaa2_sec/dpaa2_sec_logs.h
dpdk-17.08/drivers/crypto/dpaa2_sec/dpaa2_sec_priv.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/compat.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/desc.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/desc/
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/desc/algo.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/desc/common.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/desc/ipsec.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/fifo_load_store_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/header_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/jump_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/key_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/load_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/math_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/move_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/nfifo_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/operation_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/protocol_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/sec_run_time_asm.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/seq_in_out_ptr_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/signature_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/hw/rta/store_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/mc/
dpdk-17.08/drivers/crypto/dpaa2_sec/mc/dpseci.c
dpdk-17.08/drivers/crypto/dpaa2_sec/mc/fsl_dpseci.h
dpdk-17.08/drivers/crypto/dpaa2_sec/mc/fsl_dpseci_cmd.h
dpdk-17.08/drivers/crypto/dpaa2_sec/rte_pmd_dpaa2_sec_version.map
dpdk-17.08/drivers/crypto/kasumi/
dpdk-17.08/drivers/crypto/kasumi/Makefile
dpdk-17.08/drivers/crypto/kasumi/rte_kasumi_pmd.c
dpdk-17.08/drivers/crypto/kasumi/rte_kasumi_pmd_ops.c
dpdk-17.08/drivers/crypto/kasumi/rte_kasumi_pmd_private.h
dpdk-17.08/drivers/crypto/kasumi/rte_pmd_kasumi_version.map
dpdk-17.08/drivers/crypto/null/
dpdk-17.08/drivers/crypto/null/Makefile
dpdk-17.08/drivers/crypto/null/null_crypto_pmd.c
dpdk-17.08/drivers/crypto/null/null_crypto_pmd_ops.c
dpdk-17.08/drivers/crypto/null/null_crypto_pmd_private.h
dpdk-17.08/drivers/crypto/null/rte_pmd_null_crypto_version.map
dpdk-17.08/drivers/crypto/openssl/
dpdk-17.08/drivers/crypto/openssl/Makefile
dpdk-17.08/drivers/crypto/openssl/rte_openssl_pmd.c
dpdk-17.08/drivers/crypto/openssl/rte_openssl_pmd_ops.c
dpdk-17.08/drivers/crypto/openssl/rte_openssl_pmd_private.h
dpdk-17.08/drivers/crypto/openssl/rte_pmd_openssl_version.map
dpdk-17.08/drivers/crypto/qat/
dpdk-17.08/drivers/crypto/qat/Makefile
dpdk-17.08/drivers/crypto/qat/qat_adf/
dpdk-17.08/drivers/crypto/qat/qat_adf/adf_transport_access_macros.h
dpdk-17.08/drivers/crypto/qat/qat_adf/icp_qat_fw.h
dpdk-17.08/drivers/crypto/qat/qat_adf/icp_qat_fw_la.h
dpdk-17.08/drivers/crypto/qat/qat_adf/icp_qat_hw.h
dpdk-17.08/drivers/crypto/qat/qat_adf/qat_algs.h
dpdk-17.08/drivers/crypto/qat/qat_adf/qat_algs_build_desc.c
dpdk-17.08/drivers/crypto/qat/qat_crypto.c
dpdk-17.08/drivers/crypto/qat/qat_crypto.h
dpdk-17.08/drivers/crypto/qat/qat_crypto_capabilities.h
dpdk-17.08/drivers/crypto/qat/qat_logs.h
dpdk-17.08/drivers/crypto/qat/qat_qp.c
dpdk-17.08/drivers/crypto/qat/rte_pmd_qat_version.map
dpdk-17.08/drivers/crypto/qat/rte_qat_cryptodev.c
dpdk-17.08/drivers/crypto/scheduler/
dpdk-17.08/drivers/crypto/scheduler/Makefile
dpdk-17.08/drivers/crypto/scheduler/rte_cryptodev_scheduler.c
dpdk-17.08/drivers/crypto/scheduler/rte_cryptodev_scheduler.h
dpdk-17.08/drivers/crypto/scheduler/rte_cryptodev_scheduler_operations.h
dpdk-17.08/drivers/crypto/scheduler/rte_pmd_crypto_scheduler_version.map
dpdk-17.08/drivers/crypto/scheduler/scheduler_failover.c
dpdk-17.08/drivers/crypto/scheduler/scheduler_multicore.c
dpdk-17.08/drivers/crypto/scheduler/scheduler_pkt_size_distr.c
dpdk-17.08/drivers/crypto/scheduler/scheduler_pmd.c
dpdk-17.08/drivers/crypto/scheduler/scheduler_pmd_ops.c
dpdk-17.08/drivers/crypto/scheduler/scheduler_pmd_private.h
dpdk-17.08/drivers/crypto/scheduler/scheduler_roundrobin.c
dpdk-17.08/drivers/crypto/snow3g/
dpdk-17.08/drivers/crypto/snow3g/Makefile
dpdk-17.08/drivers/crypto/snow3g/rte_pmd_snow3g_version.map
dpdk-17.08/drivers/crypto/snow3g/rte_snow3g_pmd.c
dpdk-17.08/drivers/crypto/snow3g/rte_snow3g_pmd_ops.c
dpdk-17.08/drivers/crypto/snow3g/rte_snow3g_pmd_private.h
dpdk-17.08/drivers/crypto/zuc/
dpdk-17.08/drivers/crypto/zuc/Makefile
dpdk-17.08/drivers/crypto/zuc/rte_pmd_zuc_version.map
dpdk-17.08/drivers/crypto/zuc/rte_zuc_pmd.c
dpdk-17.08/drivers/crypto/zuc/rte_zuc_pmd_ops.c
dpdk-17.08/drivers/crypto/zuc/rte_zuc_pmd_private.h
dpdk-17.08/drivers/event/
dpdk-17.08/drivers/event/Makefile
dpdk-17.08/drivers/event/dpaa2/
dpdk-17.08/drivers/event/dpaa2/Makefile
dpdk-17.08/drivers/event/dpaa2/dpaa2_eventdev.c
dpdk-17.08/drivers/event/dpaa2/dpaa2_eventdev.h
dpdk-17.08/drivers/event/dpaa2/dpaa2_hw_dpcon.c
dpdk-17.08/drivers/event/dpaa2/rte_pmd_dpaa2_event_version.map
dpdk-17.08/drivers/event/octeontx/
dpdk-17.08/drivers/event/octeontx/Makefile
dpdk-17.08/drivers/event/octeontx/rte_pmd_octeontx_ssovf.h
dpdk-17.08/drivers/event/octeontx/rte_pmd_octeontx_ssovf_version.map
dpdk-17.08/drivers/event/octeontx/ssovf_evdev.c
dpdk-17.08/drivers/event/octeontx/ssovf_evdev.h
dpdk-17.08/drivers/event/octeontx/ssovf_mbox.c
dpdk-17.08/drivers/event/octeontx/ssovf_probe.c
dpdk-17.08/drivers/event/octeontx/ssovf_worker.c
dpdk-17.08/drivers/event/octeontx/ssovf_worker.h
dpdk-17.08/drivers/event/skeleton/
dpdk-17.08/drivers/event/skeleton/Makefile
dpdk-17.08/drivers/event/skeleton/rte_pmd_skeleton_event_version.map
dpdk-17.08/drivers/event/skeleton/skeleton_eventdev.c
dpdk-17.08/drivers/event/skeleton/skeleton_eventdev.h
dpdk-17.08/drivers/event/sw/
dpdk-17.08/drivers/event/sw/Makefile
dpdk-17.08/drivers/event/sw/event_ring.h
dpdk-17.08/drivers/event/sw/iq_ring.h
dpdk-17.08/drivers/event/sw/rte_pmd_evdev_sw_version.map
dpdk-17.08/drivers/event/sw/sw_evdev.c
dpdk-17.08/drivers/event/sw/sw_evdev.h
dpdk-17.08/drivers/event/sw/sw_evdev_scheduler.c
dpdk-17.08/drivers/event/sw/sw_evdev_worker.c
dpdk-17.08/drivers/event/sw/sw_evdev_xstats.c
dpdk-17.08/drivers/mempool/
dpdk-17.08/drivers/mempool/Makefile
dpdk-17.08/drivers/mempool/dpaa2/
dpdk-17.08/drivers/mempool/dpaa2/Makefile
dpdk-17.08/drivers/mempool/dpaa2/dpaa2_hw_mempool.c
dpdk-17.08/drivers/mempool/dpaa2/dpaa2_hw_mempool.h
dpdk-17.08/drivers/mempool/dpaa2/rte_mempool_dpaa2_version.map
dpdk-17.08/drivers/mempool/ring/
dpdk-17.08/drivers/mempool/ring/Makefile
dpdk-17.08/drivers/mempool/ring/rte_mempool_ring.c
dpdk-17.08/drivers/mempool/ring/rte_mempool_ring_version.map
dpdk-17.08/drivers/mempool/stack/
dpdk-17.08/drivers/mempool/stack/Makefile
dpdk-17.08/drivers/mempool/stack/rte_mempool_stack.c
dpdk-17.08/drivers/mempool/stack/rte_mempool_stack_version.map
dpdk-17.08/drivers/net/
dpdk-17.08/drivers/net/Makefile
dpdk-17.08/drivers/net/af_packet/
dpdk-17.08/drivers/net/af_packet/Makefile
dpdk-17.08/drivers/net/af_packet/rte_eth_af_packet.c
dpdk-17.08/drivers/net/af_packet/rte_pmd_af_packet_version.map
dpdk-17.08/drivers/net/ark/
dpdk-17.08/drivers/net/ark/Makefile
dpdk-17.08/drivers/net/ark/ark_ddm.c
dpdk-17.08/drivers/net/ark/ark_ddm.h
dpdk-17.08/drivers/net/ark/ark_ethdev.c
dpdk-17.08/drivers/net/ark/ark_ethdev.h
dpdk-17.08/drivers/net/ark/ark_ethdev_rx.c
dpdk-17.08/drivers/net/ark/ark_ethdev_rx.h
dpdk-17.08/drivers/net/ark/ark_ethdev_tx.c
dpdk-17.08/drivers/net/ark/ark_ethdev_tx.h
dpdk-17.08/drivers/net/ark/ark_ext.h
dpdk-17.08/drivers/net/ark/ark_global.h
dpdk-17.08/drivers/net/ark/ark_logs.h
dpdk-17.08/drivers/net/ark/ark_mpu.c
dpdk-17.08/drivers/net/ark/ark_mpu.h
dpdk-17.08/drivers/net/ark/ark_pktchkr.c
dpdk-17.08/drivers/net/ark/ark_pktchkr.h
dpdk-17.08/drivers/net/ark/ark_pktdir.c
dpdk-17.08/drivers/net/ark/ark_pktdir.h
dpdk-17.08/drivers/net/ark/ark_pktgen.c
dpdk-17.08/drivers/net/ark/ark_pktgen.h
dpdk-17.08/drivers/net/ark/ark_rqp.c
dpdk-17.08/drivers/net/ark/ark_rqp.h
dpdk-17.08/drivers/net/ark/ark_udm.c
dpdk-17.08/drivers/net/ark/ark_udm.h
dpdk-17.08/drivers/net/ark/rte_pmd_ark_version.map
dpdk-17.08/drivers/net/avp/
dpdk-17.08/drivers/net/avp/Makefile
dpdk-17.08/drivers/net/avp/avp_ethdev.c
dpdk-17.08/drivers/net/avp/avp_logs.h
dpdk-17.08/drivers/net/avp/rte_avp_common.h
dpdk-17.08/drivers/net/avp/rte_avp_fifo.h
dpdk-17.08/drivers/net/avp/rte_pmd_avp_version.map
dpdk-17.08/drivers/net/bnx2x/
dpdk-17.08/drivers/net/bnx2x/LICENSE.bnx2x_pmd
dpdk-17.08/drivers/net/bnx2x/Makefile
dpdk-17.08/drivers/net/bnx2x/bnx2x.c
dpdk-17.08/drivers/net/bnx2x/bnx2x.h
dpdk-17.08/drivers/net/bnx2x/bnx2x_ethdev.c
dpdk-17.08/drivers/net/bnx2x/bnx2x_ethdev.h
dpdk-17.08/drivers/net/bnx2x/bnx2x_logs.h
dpdk-17.08/drivers/net/bnx2x/bnx2x_rxtx.c
dpdk-17.08/drivers/net/bnx2x/bnx2x_rxtx.h
dpdk-17.08/drivers/net/bnx2x/bnx2x_stats.c
dpdk-17.08/drivers/net/bnx2x/bnx2x_stats.h
dpdk-17.08/drivers/net/bnx2x/bnx2x_vfpf.c
dpdk-17.08/drivers/net/bnx2x/bnx2x_vfpf.h
dpdk-17.08/drivers/net/bnx2x/ecore_fw_defs.h
dpdk-17.08/drivers/net/bnx2x/ecore_hsi.h
dpdk-17.08/drivers/net/bnx2x/ecore_init.h
dpdk-17.08/drivers/net/bnx2x/ecore_init_ops.h
dpdk-17.08/drivers/net/bnx2x/ecore_mfw_req.h
dpdk-17.08/drivers/net/bnx2x/ecore_reg.h
dpdk-17.08/drivers/net/bnx2x/ecore_sp.c
dpdk-17.08/drivers/net/bnx2x/ecore_sp.h
dpdk-17.08/drivers/net/bnx2x/elink.c
dpdk-17.08/drivers/net/bnx2x/elink.h
dpdk-17.08/drivers/net/bnx2x/rte_pmd_bnx2x_version.map
dpdk-17.08/drivers/net/bnxt/
dpdk-17.08/drivers/net/bnxt/Makefile
dpdk-17.08/drivers/net/bnxt/bnxt.h
dpdk-17.08/drivers/net/bnxt/bnxt_cpr.c
dpdk-17.08/drivers/net/bnxt/bnxt_cpr.h
dpdk-17.08/drivers/net/bnxt/bnxt_ethdev.c
dpdk-17.08/drivers/net/bnxt/bnxt_filter.c
dpdk-17.08/drivers/net/bnxt/bnxt_filter.h
dpdk-17.08/drivers/net/bnxt/bnxt_hwrm.c
dpdk-17.08/drivers/net/bnxt/bnxt_hwrm.h
dpdk-17.08/drivers/net/bnxt/bnxt_irq.c
dpdk-17.08/drivers/net/bnxt/bnxt_irq.h
dpdk-17.08/drivers/net/bnxt/bnxt_ring.c
dpdk-17.08/drivers/net/bnxt/bnxt_ring.h
dpdk-17.08/drivers/net/bnxt/bnxt_rxq.c
dpdk-17.08/drivers/net/bnxt/bnxt_rxq.h
dpdk-17.08/drivers/net/bnxt/bnxt_rxr.c
dpdk-17.08/drivers/net/bnxt/bnxt_rxr.h
dpdk-17.08/drivers/net/bnxt/bnxt_stats.c
dpdk-17.08/drivers/net/bnxt/bnxt_stats.h
dpdk-17.08/drivers/net/bnxt/bnxt_txq.c
dpdk-17.08/drivers/net/bnxt/bnxt_txq.h
dpdk-17.08/drivers/net/bnxt/bnxt_txr.c
dpdk-17.08/drivers/net/bnxt/bnxt_txr.h
dpdk-17.08/drivers/net/bnxt/bnxt_vnic.c
dpdk-17.08/drivers/net/bnxt/bnxt_vnic.h
dpdk-17.08/drivers/net/bnxt/hsi_struct_def_dpdk.h
dpdk-17.08/drivers/net/bnxt/rte_pmd_bnxt.c
dpdk-17.08/drivers/net/bnxt/rte_pmd_bnxt.h
dpdk-17.08/drivers/net/bnxt/rte_pmd_bnxt_version.map
dpdk-17.08/drivers/net/bonding/
dpdk-17.08/drivers/net/bonding/Makefile
dpdk-17.08/drivers/net/bonding/rte_eth_bond.h
dpdk-17.08/drivers/net/bonding/rte_eth_bond_8023ad.c
dpdk-17.08/drivers/net/bonding/rte_eth_bond_8023ad.h
dpdk-17.08/drivers/net/bonding/rte_eth_bond_8023ad_private.h
dpdk-17.08/drivers/net/bonding/rte_eth_bond_alb.c
dpdk-17.08/drivers/net/bonding/rte_eth_bond_alb.h
dpdk-17.08/drivers/net/bonding/rte_eth_bond_api.c
dpdk-17.08/drivers/net/bonding/rte_eth_bond_args.c
dpdk-17.08/drivers/net/bonding/rte_eth_bond_pmd.c
dpdk-17.08/drivers/net/bonding/rte_eth_bond_private.h
dpdk-17.08/drivers/net/bonding/rte_eth_bond_version.map
dpdk-17.08/drivers/net/cxgbe/
dpdk-17.08/drivers/net/cxgbe/Makefile
dpdk-17.08/drivers/net/cxgbe/base/
dpdk-17.08/drivers/net/cxgbe/base/adapter.h
dpdk-17.08/drivers/net/cxgbe/base/common.h
dpdk-17.08/drivers/net/cxgbe/base/t4_chip_type.h
dpdk-17.08/drivers/net/cxgbe/base/t4_hw.c
dpdk-17.08/drivers/net/cxgbe/base/t4_hw.h
dpdk-17.08/drivers/net/cxgbe/base/t4_msg.h
dpdk-17.08/drivers/net/cxgbe/base/t4_pci_id_tbl.h
dpdk-17.08/drivers/net/cxgbe/base/t4_regs.h
dpdk-17.08/drivers/net/cxgbe/base/t4_regs_values.h
dpdk-17.08/drivers/net/cxgbe/base/t4fw_interface.h
dpdk-17.08/drivers/net/cxgbe/cxgbe.h
dpdk-17.08/drivers/net/cxgbe/cxgbe_compat.h
dpdk-17.08/drivers/net/cxgbe/cxgbe_ethdev.c
dpdk-17.08/drivers/net/cxgbe/cxgbe_main.c
dpdk-17.08/drivers/net/cxgbe/rte_pmd_cxgbe_version.map
dpdk-17.08/drivers/net/cxgbe/sge.c
dpdk-17.08/drivers/net/dpaa2/
dpdk-17.08/drivers/net/dpaa2/Makefile
dpdk-17.08/drivers/net/dpaa2/base/
dpdk-17.08/drivers/net/dpaa2/base/dpaa2_hw_dpni.c
dpdk-17.08/drivers/net/dpaa2/base/dpaa2_hw_dpni_annot.h
dpdk-17.08/drivers/net/dpaa2/dpaa2_ethdev.c
dpdk-17.08/drivers/net/dpaa2/dpaa2_ethdev.h
dpdk-17.08/drivers/net/dpaa2/dpaa2_rxtx.c
dpdk-17.08/drivers/net/dpaa2/mc/
dpdk-17.08/drivers/net/dpaa2/mc/dpni.c
dpdk-17.08/drivers/net/dpaa2/mc/fsl_dpkg.h
dpdk-17.08/drivers/net/dpaa2/mc/fsl_dpni.h
dpdk-17.08/drivers/net/dpaa2/mc/fsl_dpni_cmd.h
dpdk-17.08/drivers/net/dpaa2/mc/fsl_net.h
dpdk-17.08/drivers/net/dpaa2/rte_pmd_dpaa2_version.map
dpdk-17.08/drivers/net/e1000/
dpdk-17.08/drivers/net/e1000/Makefile
dpdk-17.08/drivers/net/e1000/base/
dpdk-17.08/drivers/net/e1000/base/README
dpdk-17.08/drivers/net/e1000/base/e1000_80003es2lan.c
dpdk-17.08/drivers/net/e1000/base/e1000_80003es2lan.h
dpdk-17.08/drivers/net/e1000/base/e1000_82540.c
dpdk-17.08/drivers/net/e1000/base/e1000_82541.c
dpdk-17.08/drivers/net/e1000/base/e1000_82541.h
dpdk-17.08/drivers/net/e1000/base/e1000_82542.c
dpdk-17.08/drivers/net/e1000/base/e1000_82543.c
dpdk-17.08/drivers/net/e1000/base/e1000_82543.h
dpdk-17.08/drivers/net/e1000/base/e1000_82571.c
dpdk-17.08/drivers/net/e1000/base/e1000_82571.h
dpdk-17.08/drivers/net/e1000/base/e1000_82575.c
dpdk-17.08/drivers/net/e1000/base/e1000_82575.h
dpdk-17.08/drivers/net/e1000/base/e1000_api.c
dpdk-17.08/drivers/net/e1000/base/e1000_api.h
dpdk-17.08/drivers/net/e1000/base/e1000_defines.h
dpdk-17.08/drivers/net/e1000/base/e1000_hw.h
dpdk-17.08/drivers/net/e1000/base/e1000_i210.c
dpdk-17.08/drivers/net/e1000/base/e1000_i210.h
dpdk-17.08/drivers/net/e1000/base/e1000_ich8lan.c
dpdk-17.08/drivers/net/e1000/base/e1000_ich8lan.h
dpdk-17.08/drivers/net/e1000/base/e1000_mac.c
dpdk-17.08/drivers/net/e1000/base/e1000_mac.h
dpdk-17.08/drivers/net/e1000/base/e1000_manage.c
dpdk-17.08/drivers/net/e1000/base/e1000_manage.h
dpdk-17.08/drivers/net/e1000/base/e1000_mbx.c
dpdk-17.08/drivers/net/e1000/base/e1000_mbx.h
dpdk-17.08/drivers/net/e1000/base/e1000_nvm.c
dpdk-17.08/drivers/net/e1000/base/e1000_nvm.h
dpdk-17.08/drivers/net/e1000/base/e1000_osdep.c
dpdk-17.08/drivers/net/e1000/base/e1000_osdep.h
dpdk-17.08/drivers/net/e1000/base/e1000_phy.c
dpdk-17.08/drivers/net/e1000/base/e1000_phy.h
dpdk-17.08/drivers/net/e1000/base/e1000_regs.h
dpdk-17.08/drivers/net/e1000/base/e1000_vf.c
dpdk-17.08/drivers/net/e1000/base/e1000_vf.h
dpdk-17.08/drivers/net/e1000/e1000_ethdev.h
dpdk-17.08/drivers/net/e1000/e1000_logs.h
dpdk-17.08/drivers/net/e1000/em_ethdev.c
dpdk-17.08/drivers/net/e1000/em_rxtx.c
dpdk-17.08/drivers/net/e1000/igb_ethdev.c
dpdk-17.08/drivers/net/e1000/igb_flow.c
dpdk-17.08/drivers/net/e1000/igb_pf.c
dpdk-17.08/drivers/net/e1000/igb_regs.h
dpdk-17.08/drivers/net/e1000/igb_rxtx.c
dpdk-17.08/drivers/net/e1000/rte_pmd_e1000_version.map
dpdk-17.08/drivers/net/ena/
dpdk-17.08/drivers/net/ena/Makefile
dpdk-17.08/drivers/net/ena/base/
dpdk-17.08/drivers/net/ena/base/ena_com.c
dpdk-17.08/drivers/net/ena/base/ena_com.h
dpdk-17.08/drivers/net/ena/base/ena_defs/
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_admin_defs.h
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_common_defs.h
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_eth_io_defs.h
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_gen_info.h
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_includes.h
dpdk-17.08/drivers/net/ena/base/ena_defs/ena_regs_defs.h
dpdk-17.08/drivers/net/ena/base/ena_eth_com.c
dpdk-17.08/drivers/net/ena/base/ena_eth_com.h
dpdk-17.08/drivers/net/ena/base/ena_plat.h
dpdk-17.08/drivers/net/ena/base/ena_plat_dpdk.h
dpdk-17.08/drivers/net/ena/ena_ethdev.c
dpdk-17.08/drivers/net/ena/ena_ethdev.h
dpdk-17.08/drivers/net/ena/ena_logs.h
dpdk-17.08/drivers/net/ena/ena_platform.h
dpdk-17.08/drivers/net/ena/rte_pmd_ena_version.map
dpdk-17.08/drivers/net/enic/
dpdk-17.08/drivers/net/enic/LICENSE
dpdk-17.08/drivers/net/enic/Makefile
dpdk-17.08/drivers/net/enic/base/
dpdk-17.08/drivers/net/enic/base/cq_desc.h
dpdk-17.08/drivers/net/enic/base/cq_enet_desc.h
dpdk-17.08/drivers/net/enic/base/rq_enet_desc.h
dpdk-17.08/drivers/net/enic/base/vnic_cq.c
dpdk-17.08/drivers/net/enic/base/vnic_cq.h
dpdk-17.08/drivers/net/enic/base/vnic_dev.c
dpdk-17.08/drivers/net/enic/base/vnic_dev.h
dpdk-17.08/drivers/net/enic/base/vnic_devcmd.h
dpdk-17.08/drivers/net/enic/base/vnic_enet.h
dpdk-17.08/drivers/net/enic/base/vnic_intr.c
dpdk-17.08/drivers/net/enic/base/vnic_intr.h
dpdk-17.08/drivers/net/enic/base/vnic_nic.h
dpdk-17.08/drivers/net/enic/base/vnic_resource.h
dpdk-17.08/drivers/net/enic/base/vnic_rq.c
dpdk-17.08/drivers/net/enic/base/vnic_rq.h
dpdk-17.08/drivers/net/enic/base/vnic_rss.c
dpdk-17.08/drivers/net/enic/base/vnic_rss.h
dpdk-17.08/drivers/net/enic/base/vnic_stats.h
dpdk-17.08/drivers/net/enic/base/vnic_wq.c
dpdk-17.08/drivers/net/enic/base/vnic_wq.h
dpdk-17.08/drivers/net/enic/base/wq_enet_desc.h
dpdk-17.08/drivers/net/enic/enic.h
dpdk-17.08/drivers/net/enic/enic_clsf.c
dpdk-17.08/drivers/net/enic/enic_compat.h
dpdk-17.08/drivers/net/enic/enic_ethdev.c
dpdk-17.08/drivers/net/enic/enic_flow.c
dpdk-17.08/drivers/net/enic/enic_main.c
dpdk-17.08/drivers/net/enic/enic_res.c
dpdk-17.08/drivers/net/enic/enic_res.h
dpdk-17.08/drivers/net/enic/enic_rxtx.c
dpdk-17.08/drivers/net/enic/rte_pmd_enic_version.map
dpdk-17.08/drivers/net/failsafe/
dpdk-17.08/drivers/net/failsafe/Makefile
dpdk-17.08/drivers/net/failsafe/failsafe.c
dpdk-17.08/drivers/net/failsafe/failsafe_args.c
dpdk-17.08/drivers/net/failsafe/failsafe_eal.c
dpdk-17.08/drivers/net/failsafe/failsafe_ether.c
dpdk-17.08/drivers/net/failsafe/failsafe_flow.c
dpdk-17.08/drivers/net/failsafe/failsafe_ops.c
dpdk-17.08/drivers/net/failsafe/failsafe_private.h
dpdk-17.08/drivers/net/failsafe/failsafe_rxtx.c
dpdk-17.08/drivers/net/failsafe/rte_pmd_failsafe_version.map
dpdk-17.08/drivers/net/fm10k/
dpdk-17.08/drivers/net/fm10k/Makefile
dpdk-17.08/drivers/net/fm10k/base/
dpdk-17.08/drivers/net/fm10k/base/fm10k_api.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_api.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_common.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_common.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_mbx.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_mbx.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_osdep.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_pf.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_pf.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_tlv.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_tlv.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_type.h
dpdk-17.08/drivers/net/fm10k/base/fm10k_vf.c
dpdk-17.08/drivers/net/fm10k/base/fm10k_vf.h
dpdk-17.08/drivers/net/fm10k/fm10k.h
dpdk-17.08/drivers/net/fm10k/fm10k_ethdev.c
dpdk-17.08/drivers/net/fm10k/fm10k_logs.h
dpdk-17.08/drivers/net/fm10k/fm10k_rxtx.c
dpdk-17.08/drivers/net/fm10k/fm10k_rxtx_vec.c
dpdk-17.08/drivers/net/fm10k/rte_pmd_fm10k_version.map
dpdk-17.08/drivers/net/i40e/
dpdk-17.08/drivers/net/i40e/Makefile
dpdk-17.08/drivers/net/i40e/base/
dpdk-17.08/drivers/net/i40e/base/README
dpdk-17.08/drivers/net/i40e/base/i40e_adminq.c
dpdk-17.08/drivers/net/i40e/base/i40e_adminq.h
dpdk-17.08/drivers/net/i40e/base/i40e_adminq_cmd.h
dpdk-17.08/drivers/net/i40e/base/i40e_alloc.h
dpdk-17.08/drivers/net/i40e/base/i40e_common.c
dpdk-17.08/drivers/net/i40e/base/i40e_dcb.c
dpdk-17.08/drivers/net/i40e/base/i40e_dcb.h
dpdk-17.08/drivers/net/i40e/base/i40e_devids.h
dpdk-17.08/drivers/net/i40e/base/i40e_diag.c
dpdk-17.08/drivers/net/i40e/base/i40e_diag.h
dpdk-17.08/drivers/net/i40e/base/i40e_hmc.c
dpdk-17.08/drivers/net/i40e/base/i40e_hmc.h
dpdk-17.08/drivers/net/i40e/base/i40e_lan_hmc.c
dpdk-17.08/drivers/net/i40e/base/i40e_lan_hmc.h
dpdk-17.08/drivers/net/i40e/base/i40e_nvm.c
dpdk-17.08/drivers/net/i40e/base/i40e_osdep.h
dpdk-17.08/drivers/net/i40e/base/i40e_prototype.h
dpdk-17.08/drivers/net/i40e/base/i40e_register.h
dpdk-17.08/drivers/net/i40e/base/i40e_status.h
dpdk-17.08/drivers/net/i40e/base/i40e_type.h
dpdk-17.08/drivers/net/i40e/base/virtchnl.h
dpdk-17.08/drivers/net/i40e/i40e_ethdev.c
dpdk-17.08/drivers/net/i40e/i40e_ethdev.h
dpdk-17.08/drivers/net/i40e/i40e_ethdev_vf.c
dpdk-17.08/drivers/net/i40e/i40e_fdir.c
dpdk-17.08/drivers/net/i40e/i40e_flow.c
dpdk-17.08/drivers/net/i40e/i40e_logs.h
dpdk-17.08/drivers/net/i40e/i40e_pf.c
dpdk-17.08/drivers/net/i40e/i40e_pf.h
dpdk-17.08/drivers/net/i40e/i40e_regs.h
dpdk-17.08/drivers/net/i40e/i40e_rxtx.c
dpdk-17.08/drivers/net/i40e/i40e_rxtx.h
dpdk-17.08/drivers/net/i40e/i40e_rxtx_vec_altivec.c
dpdk-17.08/drivers/net/i40e/i40e_rxtx_vec_common.h
dpdk-17.08/drivers/net/i40e/i40e_rxtx_vec_neon.c
dpdk-17.08/drivers/net/i40e/i40e_rxtx_vec_sse.c
dpdk-17.08/drivers/net/i40e/i40e_tm.c
dpdk-17.08/drivers/net/i40e/rte_pmd_i40e.c
dpdk-17.08/drivers/net/i40e/rte_pmd_i40e.h
dpdk-17.08/drivers/net/i40e/rte_pmd_i40e_version.map
dpdk-17.08/drivers/net/ixgbe/
dpdk-17.08/drivers/net/ixgbe/Makefile
dpdk-17.08/drivers/net/ixgbe/base/
dpdk-17.08/drivers/net/ixgbe/base/README
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_82598.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_82598.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_82599.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_82599.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_api.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_api.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_common.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_common.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb_82598.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb_82598.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb_82599.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_dcb_82599.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_hv_vf.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_hv_vf.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_mbx.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_mbx.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_osdep.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_phy.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_phy.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_type.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_vf.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_vf.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_x540.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_x540.h
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_x550.c
dpdk-17.08/drivers/net/ixgbe/base/ixgbe_x550.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_82599_bypass.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_bypass.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_bypass.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_bypass_api.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_bypass_defines.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_ethdev.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_ethdev.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_fdir.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_flow.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_logs.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_pf.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_regs.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_rxtx.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_rxtx.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_rxtx_vec_common.h
dpdk-17.08/drivers/net/ixgbe/ixgbe_rxtx_vec_neon.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_rxtx_vec_sse.c
dpdk-17.08/drivers/net/ixgbe/ixgbe_tm.c
dpdk-17.08/drivers/net/ixgbe/rte_pmd_ixgbe.c
dpdk-17.08/drivers/net/ixgbe/rte_pmd_ixgbe.h
dpdk-17.08/drivers/net/ixgbe/rte_pmd_ixgbe_version.map
dpdk-17.08/drivers/net/kni/
dpdk-17.08/drivers/net/kni/Makefile
dpdk-17.08/drivers/net/kni/rte_eth_kni.c
dpdk-17.08/drivers/net/kni/rte_pmd_kni_version.map
dpdk-17.08/drivers/net/liquidio/
dpdk-17.08/drivers/net/liquidio/Makefile
dpdk-17.08/drivers/net/liquidio/base/
dpdk-17.08/drivers/net/liquidio/base/lio_23xx_reg.h
dpdk-17.08/drivers/net/liquidio/base/lio_23xx_vf.c
dpdk-17.08/drivers/net/liquidio/base/lio_23xx_vf.h
dpdk-17.08/drivers/net/liquidio/base/lio_hw_defs.h
dpdk-17.08/drivers/net/liquidio/base/lio_mbox.c
dpdk-17.08/drivers/net/liquidio/base/lio_mbox.h
dpdk-17.08/drivers/net/liquidio/lio_ethdev.c
dpdk-17.08/drivers/net/liquidio/lio_ethdev.h
dpdk-17.08/drivers/net/liquidio/lio_logs.h
dpdk-17.08/drivers/net/liquidio/lio_rxtx.c
dpdk-17.08/drivers/net/liquidio/lio_rxtx.h
dpdk-17.08/drivers/net/liquidio/lio_struct.h
dpdk-17.08/drivers/net/liquidio/rte_pmd_lio_version.map
dpdk-17.08/drivers/net/mlx4/
dpdk-17.08/drivers/net/mlx4/Makefile
dpdk-17.08/drivers/net/mlx4/mlx4.c
dpdk-17.08/drivers/net/mlx4/mlx4.h
dpdk-17.08/drivers/net/mlx4/mlx4_flow.c
dpdk-17.08/drivers/net/mlx4/mlx4_flow.h
dpdk-17.08/drivers/net/mlx4/rte_pmd_mlx4_version.map
dpdk-17.08/drivers/net/mlx5/
dpdk-17.08/drivers/net/mlx5/Makefile
dpdk-17.08/drivers/net/mlx5/mlx5.c
dpdk-17.08/drivers/net/mlx5/mlx5.h
dpdk-17.08/drivers/net/mlx5/mlx5_defs.h
dpdk-17.08/drivers/net/mlx5/mlx5_ethdev.c
dpdk-17.08/drivers/net/mlx5/mlx5_fdir.c
dpdk-17.08/drivers/net/mlx5/mlx5_flow.c
dpdk-17.08/drivers/net/mlx5/mlx5_mac.c
dpdk-17.08/drivers/net/mlx5/mlx5_mr.c
dpdk-17.08/drivers/net/mlx5/mlx5_prm.h
dpdk-17.08/drivers/net/mlx5/mlx5_rss.c
dpdk-17.08/drivers/net/mlx5/mlx5_rxmode.c
dpdk-17.08/drivers/net/mlx5/mlx5_rxq.c
dpdk-17.08/drivers/net/mlx5/mlx5_rxtx.c
dpdk-17.08/drivers/net/mlx5/mlx5_rxtx.h
dpdk-17.08/drivers/net/mlx5/mlx5_rxtx_vec_sse.c
dpdk-17.08/drivers/net/mlx5/mlx5_stats.c
dpdk-17.08/drivers/net/mlx5/mlx5_trigger.c
dpdk-17.08/drivers/net/mlx5/mlx5_txq.c
dpdk-17.08/drivers/net/mlx5/mlx5_utils.h
dpdk-17.08/drivers/net/mlx5/mlx5_vlan.c
dpdk-17.08/drivers/net/mlx5/rte_pmd_mlx5_version.map
dpdk-17.08/drivers/net/nfp/
dpdk-17.08/drivers/net/nfp/Makefile
dpdk-17.08/drivers/net/nfp/nfp_net.c
dpdk-17.08/drivers/net/nfp/nfp_net_ctrl.h
dpdk-17.08/drivers/net/nfp/nfp_net_logs.h
dpdk-17.08/drivers/net/nfp/nfp_net_pmd.h
dpdk-17.08/drivers/net/nfp/rte_pmd_nfp_version.map
dpdk-17.08/drivers/net/null/
dpdk-17.08/drivers/net/null/Makefile
dpdk-17.08/drivers/net/null/rte_eth_null.c
dpdk-17.08/drivers/net/null/rte_pmd_null_version.map
dpdk-17.08/drivers/net/pcap/
dpdk-17.08/drivers/net/pcap/Makefile
dpdk-17.08/drivers/net/pcap/rte_eth_pcap.c
dpdk-17.08/drivers/net/pcap/rte_pmd_pcap_version.map
dpdk-17.08/drivers/net/qede/
dpdk-17.08/drivers/net/qede/LICENSE.qede_pmd
dpdk-17.08/drivers/net/qede/Makefile
dpdk-17.08/drivers/net/qede/base/
dpdk-17.08/drivers/net/qede/base/bcm_osal.c
dpdk-17.08/drivers/net/qede/base/bcm_osal.h
dpdk-17.08/drivers/net/qede/base/common_hsi.h
dpdk-17.08/drivers/net/qede/base/ecore.h
dpdk-17.08/drivers/net/qede/base/ecore_attn_values.h
dpdk-17.08/drivers/net/qede/base/ecore_chain.h
dpdk-17.08/drivers/net/qede/base/ecore_cxt.c
dpdk-17.08/drivers/net/qede/base/ecore_cxt.h
dpdk-17.08/drivers/net/qede/base/ecore_cxt_api.h
dpdk-17.08/drivers/net/qede/base/ecore_dcbx.c
dpdk-17.08/drivers/net/qede/base/ecore_dcbx.h
dpdk-17.08/drivers/net/qede/base/ecore_dcbx_api.h
dpdk-17.08/drivers/net/qede/base/ecore_dev.c
dpdk-17.08/drivers/net/qede/base/ecore_dev_api.h
dpdk-17.08/drivers/net/qede/base/ecore_gtt_reg_addr.h
dpdk-17.08/drivers/net/qede/base/ecore_gtt_values.h
dpdk-17.08/drivers/net/qede/base/ecore_hsi_common.h
dpdk-17.08/drivers/net/qede/base/ecore_hsi_debug_tools.h
dpdk-17.08/drivers/net/qede/base/ecore_hsi_eth.h
dpdk-17.08/drivers/net/qede/base/ecore_hsi_init_func.h
dpdk-17.08/drivers/net/qede/base/ecore_hsi_init_tool.h
dpdk-17.08/drivers/net/qede/base/ecore_hw.c
dpdk-17.08/drivers/net/qede/base/ecore_hw.h
dpdk-17.08/drivers/net/qede/base/ecore_hw_defs.h
dpdk-17.08/drivers/net/qede/base/ecore_init_fw_funcs.c
dpdk-17.08/drivers/net/qede/base/ecore_init_fw_funcs.h
dpdk-17.08/drivers/net/qede/base/ecore_init_ops.c
dpdk-17.08/drivers/net/qede/base/ecore_init_ops.h
dpdk-17.08/drivers/net/qede/base/ecore_int.c
dpdk-17.08/drivers/net/qede/base/ecore_int.h
dpdk-17.08/drivers/net/qede/base/ecore_int_api.h
dpdk-17.08/drivers/net/qede/base/ecore_iov_api.h
dpdk-17.08/drivers/net/qede/base/ecore_iro.h
dpdk-17.08/drivers/net/qede/base/ecore_iro_values.h
dpdk-17.08/drivers/net/qede/base/ecore_l2.c
dpdk-17.08/drivers/net/qede/base/ecore_l2.h
dpdk-17.08/drivers/net/qede/base/ecore_l2_api.h
dpdk-17.08/drivers/net/qede/base/ecore_mcp.c
dpdk-17.08/drivers/net/qede/base/ecore_mcp.h
dpdk-17.08/drivers/net/qede/base/ecore_mcp_api.h
dpdk-17.08/drivers/net/qede/base/ecore_mng_tlv.c
dpdk-17.08/drivers/net/qede/base/ecore_proto_if.h
dpdk-17.08/drivers/net/qede/base/ecore_rt_defs.h
dpdk-17.08/drivers/net/qede/base/ecore_sp_api.h
dpdk-17.08/drivers/net/qede/base/ecore_sp_commands.c
dpdk-17.08/drivers/net/qede/base/ecore_sp_commands.h
dpdk-17.08/drivers/net/qede/base/ecore_spq.c
dpdk-17.08/drivers/net/qede/base/ecore_spq.h
dpdk-17.08/drivers/net/qede/base/ecore_sriov.c
dpdk-17.08/drivers/net/qede/base/ecore_sriov.h
dpdk-17.08/drivers/net/qede/base/ecore_status.h
dpdk-17.08/drivers/net/qede/base/ecore_utils.h
dpdk-17.08/drivers/net/qede/base/ecore_vf.c
dpdk-17.08/drivers/net/qede/base/ecore_vf.h
dpdk-17.08/drivers/net/qede/base/ecore_vf_api.h
dpdk-17.08/drivers/net/qede/base/ecore_vfpf_if.h
dpdk-17.08/drivers/net/qede/base/eth_common.h
dpdk-17.08/drivers/net/qede/base/mcp_public.h
dpdk-17.08/drivers/net/qede/base/nvm_cfg.h
dpdk-17.08/drivers/net/qede/base/reg_addr.h
dpdk-17.08/drivers/net/qede/qede_ethdev.c
dpdk-17.08/drivers/net/qede/qede_ethdev.h
dpdk-17.08/drivers/net/qede/qede_fdir.c
dpdk-17.08/drivers/net/qede/qede_if.h
dpdk-17.08/drivers/net/qede/qede_logs.h
dpdk-17.08/drivers/net/qede/qede_main.c
dpdk-17.08/drivers/net/qede/qede_rxtx.c
dpdk-17.08/drivers/net/qede/qede_rxtx.h
dpdk-17.08/drivers/net/qede/rte_pmd_qede_version.map
dpdk-17.08/drivers/net/ring/
dpdk-17.08/drivers/net/ring/Makefile
dpdk-17.08/drivers/net/ring/rte_eth_ring.c
dpdk-17.08/drivers/net/ring/rte_eth_ring.h
dpdk-17.08/drivers/net/ring/rte_eth_ring_version.map
dpdk-17.08/drivers/net/sfc/
dpdk-17.08/drivers/net/sfc/Makefile
dpdk-17.08/drivers/net/sfc/base/
dpdk-17.08/drivers/net/sfc/base/README
dpdk-17.08/drivers/net/sfc/base/ef10_ev.c
dpdk-17.08/drivers/net/sfc/base/ef10_filter.c
dpdk-17.08/drivers/net/sfc/base/ef10_impl.h
dpdk-17.08/drivers/net/sfc/base/ef10_intr.c
dpdk-17.08/drivers/net/sfc/base/ef10_mac.c
dpdk-17.08/drivers/net/sfc/base/ef10_mcdi.c
dpdk-17.08/drivers/net/sfc/base/ef10_nic.c
dpdk-17.08/drivers/net/sfc/base/ef10_nvram.c
dpdk-17.08/drivers/net/sfc/base/ef10_phy.c
dpdk-17.08/drivers/net/sfc/base/ef10_rx.c
dpdk-17.08/drivers/net/sfc/base/ef10_tlv_layout.h
dpdk-17.08/drivers/net/sfc/base/ef10_tx.c
dpdk-17.08/drivers/net/sfc/base/ef10_vpd.c
dpdk-17.08/drivers/net/sfc/base/efx.h
dpdk-17.08/drivers/net/sfc/base/efx_bootcfg.c
dpdk-17.08/drivers/net/sfc/base/efx_check.h
dpdk-17.08/drivers/net/sfc/base/efx_crc32.c
dpdk-17.08/drivers/net/sfc/base/efx_ev.c
dpdk-17.08/drivers/net/sfc/base/efx_filter.c
dpdk-17.08/drivers/net/sfc/base/efx_hash.c
dpdk-17.08/drivers/net/sfc/base/efx_impl.h
dpdk-17.08/drivers/net/sfc/base/efx_intr.c
dpdk-17.08/drivers/net/sfc/base/efx_lic.c
dpdk-17.08/drivers/net/sfc/base/efx_mac.c
dpdk-17.08/drivers/net/sfc/base/efx_mcdi.c
dpdk-17.08/drivers/net/sfc/base/efx_mcdi.h
dpdk-17.08/drivers/net/sfc/base/efx_mon.c
dpdk-17.08/drivers/net/sfc/base/efx_nic.c
dpdk-17.08/drivers/net/sfc/base/efx_nvram.c
dpdk-17.08/drivers/net/sfc/base/efx_phy.c
dpdk-17.08/drivers/net/sfc/base/efx_phy_ids.h
dpdk-17.08/drivers/net/sfc/base/efx_port.c
dpdk-17.08/drivers/net/sfc/base/efx_regs.h
dpdk-17.08/drivers/net/sfc/base/efx_regs_ef10.h
dpdk-17.08/drivers/net/sfc/base/efx_regs_mcdi.h
dpdk-17.08/drivers/net/sfc/base/efx_regs_pci.h
dpdk-17.08/drivers/net/sfc/base/efx_rx.c
dpdk-17.08/drivers/net/sfc/base/efx_sram.c
dpdk-17.08/drivers/net/sfc/base/efx_tx.c
dpdk-17.08/drivers/net/sfc/base/efx_types.h
dpdk-17.08/drivers/net/sfc/base/efx_vpd.c
dpdk-17.08/drivers/net/sfc/base/hunt_impl.h
dpdk-17.08/drivers/net/sfc/base/hunt_nic.c
dpdk-17.08/drivers/net/sfc/base/mcdi_mon.c
dpdk-17.08/drivers/net/sfc/base/mcdi_mon.h
dpdk-17.08/drivers/net/sfc/base/medford_impl.h
dpdk-17.08/drivers/net/sfc/base/medford_nic.c
dpdk-17.08/drivers/net/sfc/base/siena_flash.h
dpdk-17.08/drivers/net/sfc/base/siena_impl.h
dpdk-17.08/drivers/net/sfc/base/siena_mac.c
dpdk-17.08/drivers/net/sfc/base/siena_mcdi.c
dpdk-17.08/drivers/net/sfc/base/siena_nic.c
dpdk-17.08/drivers/net/sfc/base/siena_nvram.c
dpdk-17.08/drivers/net/sfc/base/siena_phy.c
dpdk-17.08/drivers/net/sfc/base/siena_sram.c
dpdk-17.08/drivers/net/sfc/base/siena_vpd.c
dpdk-17.08/drivers/net/sfc/efsys.h
dpdk-17.08/drivers/net/sfc/rte_pmd_sfc_efx_version.map
dpdk-17.08/drivers/net/sfc/sfc.c
dpdk-17.08/drivers/net/sfc/sfc.h
dpdk-17.08/drivers/net/sfc/sfc_debug.h
dpdk-17.08/drivers/net/sfc/sfc_dp.c
dpdk-17.08/drivers/net/sfc/sfc_dp.h
dpdk-17.08/drivers/net/sfc/sfc_dp_rx.h
dpdk-17.08/drivers/net/sfc/sfc_dp_tx.h
dpdk-17.08/drivers/net/sfc/sfc_ef10.h
dpdk-17.08/drivers/net/sfc/sfc_ef10_rx.c
dpdk-17.08/drivers/net/sfc/sfc_ef10_tx.c
dpdk-17.08/drivers/net/sfc/sfc_ethdev.c
dpdk-17.08/drivers/net/sfc/sfc_ev.c
dpdk-17.08/drivers/net/sfc/sfc_ev.h
dpdk-17.08/drivers/net/sfc/sfc_filter.c
dpdk-17.08/drivers/net/sfc/sfc_filter.h
dpdk-17.08/drivers/net/sfc/sfc_flow.c
dpdk-17.08/drivers/net/sfc/sfc_flow.h
dpdk-17.08/drivers/net/sfc/sfc_intr.c
dpdk-17.08/drivers/net/sfc/sfc_kvargs.c
dpdk-17.08/drivers/net/sfc/sfc_kvargs.h
dpdk-17.08/drivers/net/sfc/sfc_log.h
dpdk-17.08/drivers/net/sfc/sfc_mcdi.c
dpdk-17.08/drivers/net/sfc/sfc_port.c
dpdk-17.08/drivers/net/sfc/sfc_rx.c
dpdk-17.08/drivers/net/sfc/sfc_rx.h
dpdk-17.08/drivers/net/sfc/sfc_tso.c
dpdk-17.08/drivers/net/sfc/sfc_tweak.h
dpdk-17.08/drivers/net/sfc/sfc_tx.c
dpdk-17.08/drivers/net/sfc/sfc_tx.h
dpdk-17.08/drivers/net/szedata2/
dpdk-17.08/drivers/net/szedata2/Makefile
dpdk-17.08/drivers/net/szedata2/rte_eth_szedata2.c
dpdk-17.08/drivers/net/szedata2/rte_eth_szedata2.h
dpdk-17.08/drivers/net/szedata2/rte_pmd_szedata2_version.map
dpdk-17.08/drivers/net/szedata2/szedata2_iobuf.c
dpdk-17.08/drivers/net/szedata2/szedata2_iobuf.h
dpdk-17.08/drivers/net/tap/
dpdk-17.08/drivers/net/tap/Makefile
dpdk-17.08/drivers/net/tap/rte_eth_tap.c
dpdk-17.08/drivers/net/tap/rte_eth_tap.h
dpdk-17.08/drivers/net/tap/rte_pmd_tap_version.map
dpdk-17.08/drivers/net/tap/tap_flow.c
dpdk-17.08/drivers/net/tap/tap_flow.h
dpdk-17.08/drivers/net/tap/tap_netlink.c
dpdk-17.08/drivers/net/tap/tap_netlink.h
dpdk-17.08/drivers/net/tap/tap_tcmsgs.c
dpdk-17.08/drivers/net/tap/tap_tcmsgs.h
dpdk-17.08/drivers/net/thunderx/
dpdk-17.08/drivers/net/thunderx/Makefile
dpdk-17.08/drivers/net/thunderx/base/
dpdk-17.08/drivers/net/thunderx/base/nicvf_bsvf.c
dpdk-17.08/drivers/net/thunderx/base/nicvf_bsvf.h
dpdk-17.08/drivers/net/thunderx/base/nicvf_hw.c
dpdk-17.08/drivers/net/thunderx/base/nicvf_hw.h
dpdk-17.08/drivers/net/thunderx/base/nicvf_hw_defs.h
dpdk-17.08/drivers/net/thunderx/base/nicvf_mbox.c
dpdk-17.08/drivers/net/thunderx/base/nicvf_mbox.h
dpdk-17.08/drivers/net/thunderx/base/nicvf_plat.h
dpdk-17.08/drivers/net/thunderx/nicvf_ethdev.c
dpdk-17.08/drivers/net/thunderx/nicvf_ethdev.h
dpdk-17.08/drivers/net/thunderx/nicvf_logs.h
dpdk-17.08/drivers/net/thunderx/nicvf_rxtx.c
dpdk-17.08/drivers/net/thunderx/nicvf_rxtx.h
dpdk-17.08/drivers/net/thunderx/nicvf_struct.h
dpdk-17.08/drivers/net/thunderx/nicvf_svf.c
dpdk-17.08/drivers/net/thunderx/nicvf_svf.h
dpdk-17.08/drivers/net/thunderx/rte_pmd_thunderx_nicvf_version.map
dpdk-17.08/drivers/net/vhost/
dpdk-17.08/drivers/net/vhost/Makefile
dpdk-17.08/drivers/net/vhost/rte_eth_vhost.c
dpdk-17.08/drivers/net/vhost/rte_eth_vhost.h
dpdk-17.08/drivers/net/vhost/rte_pmd_vhost_version.map
dpdk-17.08/drivers/net/virtio/
dpdk-17.08/drivers/net/virtio/Makefile
dpdk-17.08/drivers/net/virtio/rte_pmd_virtio_version.map
dpdk-17.08/drivers/net/virtio/virtio_ethdev.c
dpdk-17.08/drivers/net/virtio/virtio_ethdev.h
dpdk-17.08/drivers/net/virtio/virtio_logs.h
dpdk-17.08/drivers/net/virtio/virtio_pci.c
dpdk-17.08/drivers/net/virtio/virtio_pci.h
dpdk-17.08/drivers/net/virtio/virtio_ring.h
dpdk-17.08/drivers/net/virtio/virtio_rxtx.c
dpdk-17.08/drivers/net/virtio/virtio_rxtx.h
dpdk-17.08/drivers/net/virtio/virtio_rxtx_simple.c
dpdk-17.08/drivers/net/virtio/virtio_rxtx_simple.h
dpdk-17.08/drivers/net/virtio/virtio_rxtx_simple_neon.c
dpdk-17.08/drivers/net/virtio/virtio_rxtx_simple_sse.c
dpdk-17.08/drivers/net/virtio/virtio_user/
dpdk-17.08/drivers/net/virtio/virtio_user/vhost.h
dpdk-17.08/drivers/net/virtio/virtio_user/vhost_kernel.c
dpdk-17.08/drivers/net/virtio/virtio_user/vhost_kernel_tap.c
dpdk-17.08/drivers/net/virtio/virtio_user/vhost_kernel_tap.h
dpdk-17.08/drivers/net/virtio/virtio_user/vhost_user.c
dpdk-17.08/drivers/net/virtio/virtio_user/virtio_user_dev.c
dpdk-17.08/drivers/net/virtio/virtio_user/virtio_user_dev.h
dpdk-17.08/drivers/net/virtio/virtio_user_ethdev.c
dpdk-17.08/drivers/net/virtio/virtqueue.c
dpdk-17.08/drivers/net/virtio/virtqueue.h
dpdk-17.08/drivers/net/vmxnet3/
dpdk-17.08/drivers/net/vmxnet3/Makefile
dpdk-17.08/drivers/net/vmxnet3/base/
dpdk-17.08/drivers/net/vmxnet3/base/README
dpdk-17.08/drivers/net/vmxnet3/base/upt1_defs.h
dpdk-17.08/drivers/net/vmxnet3/base/vmware_pack_begin.h
dpdk-17.08/drivers/net/vmxnet3/base/vmware_pack_end.h
dpdk-17.08/drivers/net/vmxnet3/base/vmxnet3_defs.h
dpdk-17.08/drivers/net/vmxnet3/base/vmxnet3_osdep.h
dpdk-17.08/drivers/net/vmxnet3/rte_pmd_vmxnet3_version.map
dpdk-17.08/drivers/net/vmxnet3/vmxnet3_ethdev.c
dpdk-17.08/drivers/net/vmxnet3/vmxnet3_ethdev.h
dpdk-17.08/drivers/net/vmxnet3/vmxnet3_logs.h
dpdk-17.08/drivers/net/vmxnet3/vmxnet3_ring.h
dpdk-17.08/drivers/net/vmxnet3/vmxnet3_rxtx.c
dpdk-17.08/drivers/net/xenvirt/
dpdk-17.08/drivers/net/xenvirt/Makefile
dpdk-17.08/drivers/net/xenvirt/rte_eth_xenvirt.c
dpdk-17.08/drivers/net/xenvirt/rte_eth_xenvirt.h
dpdk-17.08/drivers/net/xenvirt/rte_eth_xenvirt_version.map
dpdk-17.08/drivers/net/xenvirt/rte_mempool_gntalloc.c
dpdk-17.08/drivers/net/xenvirt/rte_xen_lib.c
dpdk-17.08/drivers/net/xenvirt/rte_xen_lib.h
dpdk-17.08/drivers/net/xenvirt/virtio_logs.h
dpdk-17.08/drivers/net/xenvirt/virtqueue.h
dpdk-17.08/examples/
dpdk-17.08/examples/Makefile
dpdk-17.08/examples/bond/
dpdk-17.08/examples/bond/Makefile
dpdk-17.08/examples/bond/main.c
dpdk-17.08/examples/bond/main.h
dpdk-17.08/examples/cmdline/
dpdk-17.08/examples/cmdline/Makefile
dpdk-17.08/examples/cmdline/commands.c
dpdk-17.08/examples/cmdline/commands.h
dpdk-17.08/examples/cmdline/main.c
dpdk-17.08/examples/cmdline/parse_obj_list.c
dpdk-17.08/examples/cmdline/parse_obj_list.h
dpdk-17.08/examples/distributor/
dpdk-17.08/examples/distributor/Makefile
dpdk-17.08/examples/distributor/main.c
dpdk-17.08/examples/ethtool/
dpdk-17.08/examples/ethtool/Makefile
dpdk-17.08/examples/ethtool/ethtool-app/
dpdk-17.08/examples/ethtool/ethtool-app/Makefile
dpdk-17.08/examples/ethtool/ethtool-app/ethapp.c
dpdk-17.08/examples/ethtool/ethtool-app/ethapp.h
dpdk-17.08/examples/ethtool/ethtool-app/main.c
dpdk-17.08/examples/ethtool/lib/
dpdk-17.08/examples/ethtool/lib/Makefile
dpdk-17.08/examples/ethtool/lib/rte_ethtool.c
dpdk-17.08/examples/ethtool/lib/rte_ethtool.h
dpdk-17.08/examples/eventdev_pipeline_sw_pmd/
dpdk-17.08/examples/eventdev_pipeline_sw_pmd/Makefile
dpdk-17.08/examples/eventdev_pipeline_sw_pmd/main.c
dpdk-17.08/examples/exception_path/
dpdk-17.08/examples/exception_path/Makefile
dpdk-17.08/examples/exception_path/main.c
dpdk-17.08/examples/helloworld/
dpdk-17.08/examples/helloworld/Makefile
dpdk-17.08/examples/helloworld/main.c
dpdk-17.08/examples/ip_fragmentation/
dpdk-17.08/examples/ip_fragmentation/Makefile
dpdk-17.08/examples/ip_fragmentation/main.c
dpdk-17.08/examples/ip_pipeline/
dpdk-17.08/examples/ip_pipeline/Makefile
dpdk-17.08/examples/ip_pipeline/app.h
dpdk-17.08/examples/ip_pipeline/config/
dpdk-17.08/examples/ip_pipeline/config/action.cfg
dpdk-17.08/examples/ip_pipeline/config/action.sh
dpdk-17.08/examples/ip_pipeline/config/action.txt
dpdk-17.08/examples/ip_pipeline/config/diagram-generator.py
dpdk-17.08/examples/ip_pipeline/config/edge_router_downstream.cfg
dpdk-17.08/examples/ip_pipeline/config/edge_router_downstream.sh
dpdk-17.08/examples/ip_pipeline/config/edge_router_upstream.cfg
dpdk-17.08/examples/ip_pipeline/config/edge_router_upstream.sh
dpdk-17.08/examples/ip_pipeline/config/firewall.cfg
dpdk-17.08/examples/ip_pipeline/config/firewall.sh
dpdk-17.08/examples/ip_pipeline/config/firewall.txt
dpdk-17.08/examples/ip_pipeline/config/flow.cfg
dpdk-17.08/examples/ip_pipeline/config/flow.sh
dpdk-17.08/examples/ip_pipeline/config/flow.txt
dpdk-17.08/examples/ip_pipeline/config/ip_pipeline.cfg
dpdk-17.08/examples/ip_pipeline/config/ip_pipeline.sh
dpdk-17.08/examples/ip_pipeline/config/kni.cfg
dpdk-17.08/examples/ip_pipeline/config/l2fwd.cfg
dpdk-17.08/examples/ip_pipeline/config/l3fwd.cfg
dpdk-17.08/examples/ip_pipeline/config/l3fwd.sh
dpdk-17.08/examples/ip_pipeline/config/l3fwd_arp.cfg
dpdk-17.08/examples/ip_pipeline/config/l3fwd_arp.sh
dpdk-17.08/examples/ip_pipeline/config/network_layers.cfg
dpdk-17.08/examples/ip_pipeline/config/network_layers.sh
dpdk-17.08/examples/ip_pipeline/config/pipeline-to-core-mapping.py
dpdk-17.08/examples/ip_pipeline/config/tap.cfg
dpdk-17.08/examples/ip_pipeline/config/tm_profile.cfg
dpdk-17.08/examples/ip_pipeline/config_check.c
dpdk-17.08/examples/ip_pipeline/config_parse.c
dpdk-17.08/examples/ip_pipeline/config_parse_tm.c
dpdk-17.08/examples/ip_pipeline/cpu_core_map.c
dpdk-17.08/examples/ip_pipeline/cpu_core_map.h
dpdk-17.08/examples/ip_pipeline/init.c
dpdk-17.08/examples/ip_pipeline/main.c
dpdk-17.08/examples/ip_pipeline/parser.c
dpdk-17.08/examples/ip_pipeline/parser.h
dpdk-17.08/examples/ip_pipeline/pipeline.h
dpdk-17.08/examples/ip_pipeline/pipeline/
dpdk-17.08/examples/ip_pipeline/pipeline/hash_func.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_actions_common.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_common_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_common_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_common_fe.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_common_fe.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_firewall.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_firewall.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_firewall_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_firewall_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_actions.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_actions.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_actions_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_actions_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_classification.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_classification.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_classification_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_flow_classification_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_master.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_master.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_master_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_master_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_passthrough.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_passthrough.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_passthrough_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_passthrough_be.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_routing.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_routing.h
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_routing_be.c
dpdk-17.08/examples/ip_pipeline/pipeline/pipeline_routing_be.h
dpdk-17.08/examples/ip_pipeline/pipeline_be.h
dpdk-17.08/examples/ip_pipeline/thread.c
dpdk-17.08/examples/ip_pipeline/thread.h
dpdk-17.08/examples/ip_pipeline/thread_fe.c
dpdk-17.08/examples/ip_pipeline/thread_fe.h
dpdk-17.08/examples/ip_reassembly/
dpdk-17.08/examples/ip_reassembly/Makefile
dpdk-17.08/examples/ip_reassembly/main.c
dpdk-17.08/examples/ipsec-secgw/
dpdk-17.08/examples/ipsec-secgw/Makefile
dpdk-17.08/examples/ipsec-secgw/ep0.cfg
dpdk-17.08/examples/ipsec-secgw/ep1.cfg
dpdk-17.08/examples/ipsec-secgw/esp.c
dpdk-17.08/examples/ipsec-secgw/esp.h
dpdk-17.08/examples/ipsec-secgw/ipip.h
dpdk-17.08/examples/ipsec-secgw/ipsec-secgw.c
dpdk-17.08/examples/ipsec-secgw/ipsec.c
dpdk-17.08/examples/ipsec-secgw/ipsec.h
dpdk-17.08/examples/ipsec-secgw/parser.c
dpdk-17.08/examples/ipsec-secgw/parser.h
dpdk-17.08/examples/ipsec-secgw/rt.c
dpdk-17.08/examples/ipsec-secgw/sa.c
dpdk-17.08/examples/ipsec-secgw/sp4.c
dpdk-17.08/examples/ipsec-secgw/sp6.c
dpdk-17.08/examples/ipv4_multicast/
dpdk-17.08/examples/ipv4_multicast/Makefile
dpdk-17.08/examples/ipv4_multicast/main.c
dpdk-17.08/examples/kni/
dpdk-17.08/examples/kni/Makefile
dpdk-17.08/examples/kni/main.c
dpdk-17.08/examples/l2fwd-cat/
dpdk-17.08/examples/l2fwd-cat/Makefile
dpdk-17.08/examples/l2fwd-cat/cat.c
dpdk-17.08/examples/l2fwd-cat/cat.h
dpdk-17.08/examples/l2fwd-cat/l2fwd-cat.c
dpdk-17.08/examples/l2fwd-crypto/
dpdk-17.08/examples/l2fwd-crypto/Makefile
dpdk-17.08/examples/l2fwd-crypto/main.c
dpdk-17.08/examples/l2fwd-jobstats/
dpdk-17.08/examples/l2fwd-jobstats/Makefile
dpdk-17.08/examples/l2fwd-jobstats/main.c
dpdk-17.08/examples/l2fwd-keepalive/
dpdk-17.08/examples/l2fwd-keepalive/Makefile
dpdk-17.08/examples/l2fwd-keepalive/ka-agent/
dpdk-17.08/examples/l2fwd-keepalive/ka-agent/Makefile
dpdk-17.08/examples/l2fwd-keepalive/ka-agent/main.c
dpdk-17.08/examples/l2fwd-keepalive/main.c
dpdk-17.08/examples/l2fwd-keepalive/shm.c
dpdk-17.08/examples/l2fwd-keepalive/shm.h
dpdk-17.08/examples/l2fwd/
dpdk-17.08/examples/l2fwd/Makefile
dpdk-17.08/examples/l2fwd/main.c
dpdk-17.08/examples/l3fwd-acl/
dpdk-17.08/examples/l3fwd-acl/Makefile
dpdk-17.08/examples/l3fwd-acl/main.c
dpdk-17.08/examples/l3fwd-power/
dpdk-17.08/examples/l3fwd-power/Makefile
dpdk-17.08/examples/l3fwd-power/main.c
dpdk-17.08/examples/l3fwd-vf/
dpdk-17.08/examples/l3fwd-vf/Makefile
dpdk-17.08/examples/l3fwd-vf/main.c
dpdk-17.08/examples/l3fwd/
dpdk-17.08/examples/l3fwd/Makefile
dpdk-17.08/examples/l3fwd/l3fwd.h
dpdk-17.08/examples/l3fwd/l3fwd_common.h
dpdk-17.08/examples/l3fwd/l3fwd_em.c
dpdk-17.08/examples/l3fwd/l3fwd_em.h
dpdk-17.08/examples/l3fwd/l3fwd_em_hlm.h
dpdk-17.08/examples/l3fwd/l3fwd_em_hlm_neon.h
dpdk-17.08/examples/l3fwd/l3fwd_em_hlm_sse.h
dpdk-17.08/examples/l3fwd/l3fwd_em_sequential.h
dpdk-17.08/examples/l3fwd/l3fwd_lpm.c
dpdk-17.08/examples/l3fwd/l3fwd_lpm.h
dpdk-17.08/examples/l3fwd/l3fwd_lpm_neon.h
dpdk-17.08/examples/l3fwd/l3fwd_lpm_sse.h
dpdk-17.08/examples/l3fwd/l3fwd_neon.h
dpdk-17.08/examples/l3fwd/l3fwd_sse.h
dpdk-17.08/examples/l3fwd/main.c
dpdk-17.08/examples/link_status_interrupt/
dpdk-17.08/examples/link_status_interrupt/Makefile
dpdk-17.08/examples/link_status_interrupt/main.c
dpdk-17.08/examples/load_balancer/
dpdk-17.08/examples/load_balancer/Makefile
dpdk-17.08/examples/load_balancer/config.c
dpdk-17.08/examples/load_balancer/init.c
dpdk-17.08/examples/load_balancer/main.c
dpdk-17.08/examples/load_balancer/main.h
dpdk-17.08/examples/load_balancer/runtime.c
dpdk-17.08/examples/multi_process/
dpdk-17.08/examples/multi_process/Makefile
dpdk-17.08/examples/multi_process/client_server_mp/
dpdk-17.08/examples/multi_process/client_server_mp/Makefile
dpdk-17.08/examples/multi_process/client_server_mp/mp_client/
dpdk-17.08/examples/multi_process/client_server_mp/mp_client/Makefile
dpdk-17.08/examples/multi_process/client_server_mp/mp_client/client.c
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/Makefile
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/args.c
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/args.h
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/init.c
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/init.h
dpdk-17.08/examples/multi_process/client_server_mp/mp_server/main.c
dpdk-17.08/examples/multi_process/client_server_mp/shared/
dpdk-17.08/examples/multi_process/client_server_mp/shared/common.h
dpdk-17.08/examples/multi_process/l2fwd_fork/
dpdk-17.08/examples/multi_process/l2fwd_fork/Makefile
dpdk-17.08/examples/multi_process/l2fwd_fork/flib.c
dpdk-17.08/examples/multi_process/l2fwd_fork/flib.h
dpdk-17.08/examples/multi_process/l2fwd_fork/main.c
dpdk-17.08/examples/multi_process/simple_mp/
dpdk-17.08/examples/multi_process/simple_mp/Makefile
dpdk-17.08/examples/multi_process/simple_mp/main.c
dpdk-17.08/examples/multi_process/simple_mp/mp_commands.c
dpdk-17.08/examples/multi_process/simple_mp/mp_commands.h
dpdk-17.08/examples/multi_process/symmetric_mp/
dpdk-17.08/examples/multi_process/symmetric_mp/Makefile
dpdk-17.08/examples/multi_process/symmetric_mp/main.c
dpdk-17.08/examples/netmap_compat/
dpdk-17.08/examples/netmap_compat/Makefile
dpdk-17.08/examples/netmap_compat/bridge/
dpdk-17.08/examples/netmap_compat/bridge/Makefile
dpdk-17.08/examples/netmap_compat/bridge/bridge.c
dpdk-17.08/examples/netmap_compat/lib/
dpdk-17.08/examples/netmap_compat/lib/compat_netmap.c
dpdk-17.08/examples/netmap_compat/lib/compat_netmap.h
dpdk-17.08/examples/netmap_compat/netmap/
dpdk-17.08/examples/netmap_compat/netmap/netmap.h
dpdk-17.08/examples/netmap_compat/netmap/netmap_user.h
dpdk-17.08/examples/packet_ordering/
dpdk-17.08/examples/packet_ordering/Makefile
dpdk-17.08/examples/packet_ordering/main.c
dpdk-17.08/examples/performance-thread/
dpdk-17.08/examples/performance-thread/Makefile
dpdk-17.08/examples/performance-thread/common/
dpdk-17.08/examples/performance-thread/common/arch/
dpdk-17.08/examples/performance-thread/common/arch/arm64/
dpdk-17.08/examples/performance-thread/common/arch/arm64/ctx.c
dpdk-17.08/examples/performance-thread/common/arch/arm64/ctx.h
dpdk-17.08/examples/performance-thread/common/arch/arm64/stack.h
dpdk-17.08/examples/performance-thread/common/arch/x86/
dpdk-17.08/examples/performance-thread/common/arch/x86/ctx.c
dpdk-17.08/examples/performance-thread/common/arch/x86/ctx.h
dpdk-17.08/examples/performance-thread/common/arch/x86/stack.h
dpdk-17.08/examples/performance-thread/common/common.mk
dpdk-17.08/examples/performance-thread/common/lthread.c
dpdk-17.08/examples/performance-thread/common/lthread.h
dpdk-17.08/examples/performance-thread/common/lthread_api.h
dpdk-17.08/examples/performance-thread/common/lthread_cond.c
dpdk-17.08/examples/performance-thread/common/lthread_cond.h
dpdk-17.08/examples/performance-thread/common/lthread_diag.c
dpdk-17.08/examples/performance-thread/common/lthread_diag.h
dpdk-17.08/examples/performance-thread/common/lthread_diag_api.h
dpdk-17.08/examples/performance-thread/common/lthread_int.h
dpdk-17.08/examples/performance-thread/common/lthread_mutex.c
dpdk-17.08/examples/performance-thread/common/lthread_mutex.h
dpdk-17.08/examples/performance-thread/common/lthread_objcache.h
dpdk-17.08/examples/performance-thread/common/lthread_pool.h
dpdk-17.08/examples/performance-thread/common/lthread_queue.h
dpdk-17.08/examples/performance-thread/common/lthread_sched.c
dpdk-17.08/examples/performance-thread/common/lthread_sched.h
dpdk-17.08/examples/performance-thread/common/lthread_timer.h
dpdk-17.08/examples/performance-thread/common/lthread_tls.c
dpdk-17.08/examples/performance-thread/common/lthread_tls.h
dpdk-17.08/examples/performance-thread/l3fwd-thread/
dpdk-17.08/examples/performance-thread/l3fwd-thread/Makefile
dpdk-17.08/examples/performance-thread/l3fwd-thread/main.c
dpdk-17.08/examples/performance-thread/l3fwd-thread/test.sh
dpdk-17.08/examples/performance-thread/pthread_shim/
dpdk-17.08/examples/performance-thread/pthread_shim/Makefile
dpdk-17.08/examples/performance-thread/pthread_shim/main.c
dpdk-17.08/examples/performance-thread/pthread_shim/pthread_shim.c
dpdk-17.08/examples/performance-thread/pthread_shim/pthread_shim.h
dpdk-17.08/examples/ptpclient/
dpdk-17.08/examples/ptpclient/Makefile
dpdk-17.08/examples/ptpclient/ptpclient.c
dpdk-17.08/examples/qos_meter/
dpdk-17.08/examples/qos_meter/Makefile
dpdk-17.08/examples/qos_meter/main.c
dpdk-17.08/examples/qos_meter/main.h
dpdk-17.08/examples/qos_meter/rte_policer.c
dpdk-17.08/examples/qos_meter/rte_policer.h
dpdk-17.08/examples/qos_sched/
dpdk-17.08/examples/qos_sched/Makefile
dpdk-17.08/examples/qos_sched/app_thread.c
dpdk-17.08/examples/qos_sched/args.c
dpdk-17.08/examples/qos_sched/cfg_file.c
dpdk-17.08/examples/qos_sched/cfg_file.h
dpdk-17.08/examples/qos_sched/cmdline.c
dpdk-17.08/examples/qos_sched/init.c
dpdk-17.08/examples/qos_sched/main.c
dpdk-17.08/examples/qos_sched/main.h
dpdk-17.08/examples/qos_sched/profile.cfg
dpdk-17.08/examples/qos_sched/profile_ov.cfg
dpdk-17.08/examples/qos_sched/stats.c
dpdk-17.08/examples/quota_watermark/
dpdk-17.08/examples/quota_watermark/Makefile
dpdk-17.08/examples/quota_watermark/include/
dpdk-17.08/examples/quota_watermark/include/conf.h
dpdk-17.08/examples/quota_watermark/qw/
dpdk-17.08/examples/quota_watermark/qw/Makefile
dpdk-17.08/examples/quota_watermark/qw/args.c
dpdk-17.08/examples/quota_watermark/qw/args.h
dpdk-17.08/examples/quota_watermark/qw/init.c
dpdk-17.08/examples/quota_watermark/qw/init.h
dpdk-17.08/examples/quota_watermark/qw/main.c
dpdk-17.08/examples/quota_watermark/qw/main.h
dpdk-17.08/examples/quota_watermark/qwctl/
dpdk-17.08/examples/quota_watermark/qwctl/Makefile
dpdk-17.08/examples/quota_watermark/qwctl/commands.c
dpdk-17.08/examples/quota_watermark/qwctl/commands.h
dpdk-17.08/examples/quota_watermark/qwctl/qwctl.c
dpdk-17.08/examples/quota_watermark/qwctl/qwctl.h
dpdk-17.08/examples/rxtx_callbacks/
dpdk-17.08/examples/rxtx_callbacks/Makefile
dpdk-17.08/examples/rxtx_callbacks/main.c
dpdk-17.08/examples/server_node_efd/
dpdk-17.08/examples/server_node_efd/Makefile
dpdk-17.08/examples/server_node_efd/node/
dpdk-17.08/examples/server_node_efd/node/Makefile
dpdk-17.08/examples/server_node_efd/node/node.c
dpdk-17.08/examples/server_node_efd/server/
dpdk-17.08/examples/server_node_efd/server/Makefile
dpdk-17.08/examples/server_node_efd/server/args.c
dpdk-17.08/examples/server_node_efd/server/args.h
dpdk-17.08/examples/server_node_efd/server/init.c
dpdk-17.08/examples/server_node_efd/server/init.h
dpdk-17.08/examples/server_node_efd/server/main.c
dpdk-17.08/examples/server_node_efd/shared/
dpdk-17.08/examples/server_node_efd/shared/common.h
dpdk-17.08/examples/skeleton/
dpdk-17.08/examples/skeleton/Makefile
dpdk-17.08/examples/skeleton/basicfwd.c
dpdk-17.08/examples/tep_termination/
dpdk-17.08/examples/tep_termination/Makefile
dpdk-17.08/examples/tep_termination/main.c
dpdk-17.08/examples/tep_termination/main.h
dpdk-17.08/examples/tep_termination/vxlan.c
dpdk-17.08/examples/tep_termination/vxlan.h
dpdk-17.08/examples/tep_termination/vxlan_setup.c
dpdk-17.08/examples/tep_termination/vxlan_setup.h
dpdk-17.08/examples/timer/
dpdk-17.08/examples/timer/Makefile
dpdk-17.08/examples/timer/main.c
dpdk-17.08/examples/vhost/
dpdk-17.08/examples/vhost/Makefile
dpdk-17.08/examples/vhost/main.c
dpdk-17.08/examples/vhost/main.h
dpdk-17.08/examples/vhost/virtio_net.c
dpdk-17.08/examples/vhost_scsi/
dpdk-17.08/examples/vhost_scsi/Makefile
dpdk-17.08/examples/vhost_scsi/scsi.c
dpdk-17.08/examples/vhost_scsi/scsi_spec.h
dpdk-17.08/examples/vhost_scsi/vhost_scsi.c
dpdk-17.08/examples/vhost_scsi/vhost_scsi.h
dpdk-17.08/examples/vhost_xen/
dpdk-17.08/examples/vhost_xen/Makefile
dpdk-17.08/examples/vhost_xen/main.c
dpdk-17.08/examples/vhost_xen/main.h
dpdk-17.08/examples/vhost_xen/vhost_monitor.c
dpdk-17.08/examples/vhost_xen/virtio-net.h
dpdk-17.08/examples/vhost_xen/xen_vhost.h
dpdk-17.08/examples/vhost_xen/xenstore_parse.c
dpdk-17.08/examples/vm_power_manager/
dpdk-17.08/examples/vm_power_manager/Makefile
dpdk-17.08/examples/vm_power_manager/channel_manager.c
dpdk-17.08/examples/vm_power_manager/channel_manager.h
dpdk-17.08/examples/vm_power_manager/channel_monitor.c
dpdk-17.08/examples/vm_power_manager/channel_monitor.h
dpdk-17.08/examples/vm_power_manager/guest_cli/
dpdk-17.08/examples/vm_power_manager/guest_cli/Makefile
dpdk-17.08/examples/vm_power_manager/guest_cli/main.c
dpdk-17.08/examples/vm_power_manager/guest_cli/vm_power_cli_guest.c
dpdk-17.08/examples/vm_power_manager/guest_cli/vm_power_cli_guest.h
dpdk-17.08/examples/vm_power_manager/main.c
dpdk-17.08/examples/vm_power_manager/power_manager.c
dpdk-17.08/examples/vm_power_manager/power_manager.h
dpdk-17.08/examples/vm_power_manager/vm_power_cli.c
dpdk-17.08/examples/vm_power_manager/vm_power_cli.h
dpdk-17.08/examples/vmdq/
dpdk-17.08/examples/vmdq/Makefile
dpdk-17.08/examples/vmdq/main.c
dpdk-17.08/examples/vmdq_dcb/
dpdk-17.08/examples/vmdq_dcb/Makefile
dpdk-17.08/examples/vmdq_dcb/main.c
dpdk-17.08/lib/
dpdk-17.08/lib/Makefile
dpdk-17.08/lib/librte_acl/
dpdk-17.08/lib/librte_acl/Makefile
dpdk-17.08/lib/librte_acl/acl.h
dpdk-17.08/lib/librte_acl/acl_bld.c
dpdk-17.08/lib/librte_acl/acl_gen.c
dpdk-17.08/lib/librte_acl/acl_run.h
dpdk-17.08/lib/librte_acl/acl_run_altivec.c
dpdk-17.08/lib/librte_acl/acl_run_altivec.h
dpdk-17.08/lib/librte_acl/acl_run_avx2.c
dpdk-17.08/lib/librte_acl/acl_run_avx2.h
dpdk-17.08/lib/librte_acl/acl_run_neon.c
dpdk-17.08/lib/librte_acl/acl_run_neon.h
dpdk-17.08/lib/librte_acl/acl_run_scalar.c
dpdk-17.08/lib/librte_acl/acl_run_sse.c
dpdk-17.08/lib/librte_acl/acl_run_sse.h
dpdk-17.08/lib/librte_acl/acl_vect.h
dpdk-17.08/lib/librte_acl/rte_acl.c
dpdk-17.08/lib/librte_acl/rte_acl.h
dpdk-17.08/lib/librte_acl/rte_acl_osdep.h
dpdk-17.08/lib/librte_acl/rte_acl_version.map
dpdk-17.08/lib/librte_acl/tb_mem.c
dpdk-17.08/lib/librte_acl/tb_mem.h
dpdk-17.08/lib/librte_bitratestats/
dpdk-17.08/lib/librte_bitratestats/Makefile
dpdk-17.08/lib/librte_bitratestats/rte_bitrate.c
dpdk-17.08/lib/librte_bitratestats/rte_bitrate.h
dpdk-17.08/lib/librte_bitratestats/rte_bitratestats_version.map
dpdk-17.08/lib/librte_cfgfile/
dpdk-17.08/lib/librte_cfgfile/Makefile
dpdk-17.08/lib/librte_cfgfile/rte_cfgfile.c
dpdk-17.08/lib/librte_cfgfile/rte_cfgfile.h
dpdk-17.08/lib/librte_cfgfile/rte_cfgfile_version.map
dpdk-17.08/lib/librte_cmdline/
dpdk-17.08/lib/librte_cmdline/Makefile
dpdk-17.08/lib/librte_cmdline/cmdline.c
dpdk-17.08/lib/librte_cmdline/cmdline.h
dpdk-17.08/lib/librte_cmdline/cmdline_cirbuf.c
dpdk-17.08/lib/librte_cmdline/cmdline_cirbuf.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse_etheraddr.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse_etheraddr.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse_ipaddr.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse_ipaddr.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse_num.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse_num.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse_portlist.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse_portlist.h
dpdk-17.08/lib/librte_cmdline/cmdline_parse_string.c
dpdk-17.08/lib/librte_cmdline/cmdline_parse_string.h
dpdk-17.08/lib/librte_cmdline/cmdline_rdline.c
dpdk-17.08/lib/librte_cmdline/cmdline_rdline.h
dpdk-17.08/lib/librte_cmdline/cmdline_socket.c
dpdk-17.08/lib/librte_cmdline/cmdline_socket.h
dpdk-17.08/lib/librte_cmdline/cmdline_vt100.c
dpdk-17.08/lib/librte_cmdline/cmdline_vt100.h
dpdk-17.08/lib/librte_cmdline/rte_cmdline_version.map
dpdk-17.08/lib/librte_compat/
dpdk-17.08/lib/librte_compat/Makefile
dpdk-17.08/lib/librte_compat/rte_compat.h
dpdk-17.08/lib/librte_cryptodev/
dpdk-17.08/lib/librte_cryptodev/Makefile
dpdk-17.08/lib/librte_cryptodev/rte_crypto.h
dpdk-17.08/lib/librte_cryptodev/rte_crypto_sym.h
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev.c
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev.h
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev_pci.h
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev_pmd.c
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev_pmd.h
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev_vdev.h
dpdk-17.08/lib/librte_cryptodev/rte_cryptodev_version.map
dpdk-17.08/lib/librte_distributor/
dpdk-17.08/lib/librte_distributor/Makefile
dpdk-17.08/lib/librte_distributor/rte_distributor.c
dpdk-17.08/lib/librte_distributor/rte_distributor.h
dpdk-17.08/lib/librte_distributor/rte_distributor_match_generic.c
dpdk-17.08/lib/librte_distributor/rte_distributor_match_sse.c
dpdk-17.08/lib/librte_distributor/rte_distributor_private.h
dpdk-17.08/lib/librte_distributor/rte_distributor_v1705.h
dpdk-17.08/lib/librte_distributor/rte_distributor_v20.c
dpdk-17.08/lib/librte_distributor/rte_distributor_v20.h
dpdk-17.08/lib/librte_distributor/rte_distributor_version.map
dpdk-17.08/lib/librte_eal/
dpdk-17.08/lib/librte_eal/Makefile
dpdk-17.08/lib/librte_eal/bsdapp/
dpdk-17.08/lib/librte_eal/bsdapp/Makefile
dpdk-17.08/lib/librte_eal/bsdapp/contigmem/
dpdk-17.08/lib/librte_eal/bsdapp/contigmem/BSDmakefile
dpdk-17.08/lib/librte_eal/bsdapp/contigmem/Makefile
dpdk-17.08/lib/librte_eal/bsdapp/contigmem/contigmem.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/
dpdk-17.08/lib/librte_eal/bsdapp/eal/Makefile
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_alarm.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_debug.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_hugepage_info.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_interrupts.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_lcore.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_memory.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_pci.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_thread.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/eal_timer.c
dpdk-17.08/lib/librte_eal/bsdapp/eal/include/
dpdk-17.08/lib/librte_eal/bsdapp/eal/include/exec-env/
dpdk-17.08/lib/librte_eal/bsdapp/eal/include/exec-env/rte_dom0_common.h
dpdk-17.08/lib/librte_eal/bsdapp/eal/include/exec-env/rte_interrupts.h
dpdk-17.08/lib/librte_eal/bsdapp/eal/rte_eal_version.map
dpdk-17.08/lib/librte_eal/bsdapp/nic_uio/
dpdk-17.08/lib/librte_eal/bsdapp/nic_uio/BSDmakefile
dpdk-17.08/lib/librte_eal/bsdapp/nic_uio/Makefile
dpdk-17.08/lib/librte_eal/bsdapp/nic_uio/nic_uio.c
dpdk-17.08/lib/librte_eal/common/
dpdk-17.08/lib/librte_eal/common/Makefile
dpdk-17.08/lib/librte_eal/common/arch/
dpdk-17.08/lib/librte_eal/common/arch/arm/
dpdk-17.08/lib/librte_eal/common/arch/arm/rte_cpuflags.c
dpdk-17.08/lib/librte_eal/common/arch/ppc_64/
dpdk-17.08/lib/librte_eal/common/arch/ppc_64/rte_cpuflags.c
dpdk-17.08/lib/librte_eal/common/arch/x86/
dpdk-17.08/lib/librte_eal/common/arch/x86/rte_cpuflags.c
dpdk-17.08/lib/librte_eal/common/arch/x86/rte_spinlock.c
dpdk-17.08/lib/librte_eal/common/eal_common_bus.c
dpdk-17.08/lib/librte_eal/common/eal_common_cpuflags.c
dpdk-17.08/lib/librte_eal/common/eal_common_dev.c
dpdk-17.08/lib/librte_eal/common/eal_common_devargs.c
dpdk-17.08/lib/librte_eal/common/eal_common_errno.c
dpdk-17.08/lib/librte_eal/common/eal_common_hexdump.c
dpdk-17.08/lib/librte_eal/common/eal_common_launch.c
dpdk-17.08/lib/librte_eal/common/eal_common_lcore.c
dpdk-17.08/lib/librte_eal/common/eal_common_log.c
dpdk-17.08/lib/librte_eal/common/eal_common_memory.c
dpdk-17.08/lib/librte_eal/common/eal_common_memzone.c
dpdk-17.08/lib/librte_eal/common/eal_common_options.c
dpdk-17.08/lib/librte_eal/common/eal_common_pci.c
dpdk-17.08/lib/librte_eal/common/eal_common_pci_uio.c
dpdk-17.08/lib/librte_eal/common/eal_common_proc.c
dpdk-17.08/lib/librte_eal/common/eal_common_string_fns.c
dpdk-17.08/lib/librte_eal/common/eal_common_tailqs.c
dpdk-17.08/lib/librte_eal/common/eal_common_thread.c
dpdk-17.08/lib/librte_eal/common/eal_common_timer.c
dpdk-17.08/lib/librte_eal/common/eal_common_vdev.c
dpdk-17.08/lib/librte_eal/common/eal_filesystem.h
dpdk-17.08/lib/librte_eal/common/eal_hugepages.h
dpdk-17.08/lib/librte_eal/common/eal_internal_cfg.h
dpdk-17.08/lib/librte_eal/common/eal_options.h
dpdk-17.08/lib/librte_eal/common/eal_private.h
dpdk-17.08/lib/librte_eal/common/eal_thread.h
dpdk-17.08/lib/librte_eal/common/include/
dpdk-17.08/lib/librte_eal/common/include/arch/
dpdk-17.08/lib/librte_eal/common/include/arch/arm/
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_atomic.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_atomic_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_atomic_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_byteorder.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cpuflags.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cpuflags_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cpuflags_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cycles.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cycles_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_cycles_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_io.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_io_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_memcpy.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_memcpy_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_memcpy_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_pause.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_pause_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_pause_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_prefetch.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_prefetch_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_prefetch_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_rwlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_spinlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/arm/rte_vect.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_atomic.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_byteorder.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_cpuflags.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_cycles.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_io.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_memcpy.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_pause.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_prefetch.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_rwlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_spinlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/ppc_64/rte_vect.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_atomic.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_atomic_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_atomic_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_byteorder.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_byteorder_32.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_byteorder_64.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_cpuflags.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_cycles.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_io.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_memcpy.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_pause.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_prefetch.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_rtm.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_rwlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_spinlock.h
dpdk-17.08/lib/librte_eal/common/include/arch/x86/rte_vect.h
dpdk-17.08/lib/librte_eal/common/include/generic/
dpdk-17.08/lib/librte_eal/common/include/generic/rte_atomic.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_byteorder.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_cpuflags.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_cycles.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_io.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_memcpy.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_pause.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_prefetch.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_rwlock.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_spinlock.h
dpdk-17.08/lib/librte_eal/common/include/generic/rte_vect.h
dpdk-17.08/lib/librte_eal/common/include/rte_alarm.h
dpdk-17.08/lib/librte_eal/common/include/rte_branch_prediction.h
dpdk-17.08/lib/librte_eal/common/include/rte_bus.h
dpdk-17.08/lib/librte_eal/common/include/rte_common.h
dpdk-17.08/lib/librte_eal/common/include/rte_debug.h
dpdk-17.08/lib/librte_eal/common/include/rte_dev.h
dpdk-17.08/lib/librte_eal/common/include/rte_devargs.h
dpdk-17.08/lib/librte_eal/common/include/rte_eal.h
dpdk-17.08/lib/librte_eal/common/include/rte_eal_memconfig.h
dpdk-17.08/lib/librte_eal/common/include/rte_errno.h
dpdk-17.08/lib/librte_eal/common/include/rte_hexdump.h
dpdk-17.08/lib/librte_eal/common/include/rte_interrupts.h
dpdk-17.08/lib/librte_eal/common/include/rte_keepalive.h
dpdk-17.08/lib/librte_eal/common/include/rte_launch.h
dpdk-17.08/lib/librte_eal/common/include/rte_lcore.h
dpdk-17.08/lib/librte_eal/common/include/rte_log.h
dpdk-17.08/lib/librte_eal/common/include/rte_malloc.h
dpdk-17.08/lib/librte_eal/common/include/rte_malloc_heap.h
dpdk-17.08/lib/librte_eal/common/include/rte_memory.h
dpdk-17.08/lib/librte_eal/common/include/rte_memzone.h
dpdk-17.08/lib/librte_eal/common/include/rte_pci.h
dpdk-17.08/lib/librte_eal/common/include/rte_pci_dev_feature_defs.h
dpdk-17.08/lib/librte_eal/common/include/rte_pci_dev_features.h
dpdk-17.08/lib/librte_eal/common/include/rte_per_lcore.h
dpdk-17.08/lib/librte_eal/common/include/rte_random.h
dpdk-17.08/lib/librte_eal/common/include/rte_service.h
dpdk-17.08/lib/librte_eal/common/include/rte_service_component.h
dpdk-17.08/lib/librte_eal/common/include/rte_string_fns.h
dpdk-17.08/lib/librte_eal/common/include/rte_tailq.h
dpdk-17.08/lib/librte_eal/common/include/rte_time.h
dpdk-17.08/lib/librte_eal/common/include/rte_vdev.h
dpdk-17.08/lib/librte_eal/common/include/rte_version.h
dpdk-17.08/lib/librte_eal/common/malloc_elem.c
dpdk-17.08/lib/librte_eal/common/malloc_elem.h
dpdk-17.08/lib/librte_eal/common/malloc_heap.c
dpdk-17.08/lib/librte_eal/common/malloc_heap.h
dpdk-17.08/lib/librte_eal/common/rte_keepalive.c
dpdk-17.08/lib/librte_eal/common/rte_malloc.c
dpdk-17.08/lib/librte_eal/common/rte_service.c
dpdk-17.08/lib/librte_eal/linuxapp/
dpdk-17.08/lib/librte_eal/linuxapp/Makefile
dpdk-17.08/lib/librte_eal/linuxapp/eal/
dpdk-17.08/lib/librte_eal/linuxapp/eal/Makefile
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_alarm.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_debug.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_hugepage_info.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_interrupts.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_lcore.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_log.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_memory.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_pci.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_pci_init.h
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_pci_uio.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_pci_vfio.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_thread.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_timer.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_vfio.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_vfio.h
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_vfio_mp_sync.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/eal_xen_memory.c
dpdk-17.08/lib/librte_eal/linuxapp/eal/include/
dpdk-17.08/lib/librte_eal/linuxapp/eal/include/exec-env/
dpdk-17.08/lib/librte_eal/linuxapp/eal/include/exec-env/rte_dom0_common.h
dpdk-17.08/lib/librte_eal/linuxapp/eal/include/exec-env/rte_interrupts.h
dpdk-17.08/lib/librte_eal/linuxapp/eal/include/exec-env/rte_kni_common.h
dpdk-17.08/lib/librte_eal/linuxapp/eal/rte_eal_version.map
dpdk-17.08/lib/librte_eal/linuxapp/igb_uio/
dpdk-17.08/lib/librte_eal/linuxapp/igb_uio/Makefile
dpdk-17.08/lib/librte_eal/linuxapp/igb_uio/compat.h
dpdk-17.08/lib/librte_eal/linuxapp/igb_uio/igb_uio.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/
dpdk-17.08/lib/librte_eal/linuxapp/kni/Makefile
dpdk-17.08/lib/librte_eal/linuxapp/kni/compat.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/README
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_82575.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_82575.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_api.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_api.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_defines.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_hw.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_i210.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_i210.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_mac.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_mac.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_manage.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_manage.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_mbx.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_mbx.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_nvm.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_nvm.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_osdep.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_phy.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_phy.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/e1000_regs.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_ethtool.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_main.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_param.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_regtest.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_vmdq.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/igb_vmdq.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/igb/kcompat.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_82598.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_82598.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_82599.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_82599.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_api.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_api.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_common.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_common.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_dcb.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_ethtool.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_fcoe.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_main.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_mbx.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_osdep.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_phy.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_phy.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_type.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_x540.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/ixgbe_x540.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/kcompat.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/ethtool/ixgbe/kcompat.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/kni_dev.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/kni_ethtool.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/kni_fifo.h
dpdk-17.08/lib/librte_eal/linuxapp/kni/kni_misc.c
dpdk-17.08/lib/librte_eal/linuxapp/kni/kni_net.c
dpdk-17.08/lib/librte_eal/linuxapp/xen_dom0/
dpdk-17.08/lib/librte_eal/linuxapp/xen_dom0/Makefile
dpdk-17.08/lib/librte_eal/linuxapp/xen_dom0/compat.h
dpdk-17.08/lib/librte_eal/linuxapp/xen_dom0/dom0_mm_dev.h
dpdk-17.08/lib/librte_eal/linuxapp/xen_dom0/dom0_mm_misc.c
dpdk-17.08/lib/librte_efd/
dpdk-17.08/lib/librte_efd/Makefile
dpdk-17.08/lib/librte_efd/rte_efd.c
dpdk-17.08/lib/librte_efd/rte_efd.h
dpdk-17.08/lib/librte_efd/rte_efd_arm64.h
dpdk-17.08/lib/librte_efd/rte_efd_version.map
dpdk-17.08/lib/librte_efd/rte_efd_x86.h
dpdk-17.08/lib/librte_ether/
dpdk-17.08/lib/librte_ether/Makefile
dpdk-17.08/lib/librte_ether/rte_dev_info.h
dpdk-17.08/lib/librte_ether/rte_eth_ctrl.h
dpdk-17.08/lib/librte_ether/rte_ethdev.c
dpdk-17.08/lib/librte_ether/rte_ethdev.h
dpdk-17.08/lib/librte_ether/rte_ethdev_pci.h
dpdk-17.08/lib/librte_ether/rte_ethdev_vdev.h
dpdk-17.08/lib/librte_ether/rte_ether_version.map
dpdk-17.08/lib/librte_ether/rte_flow.c
dpdk-17.08/lib/librte_ether/rte_flow.h
dpdk-17.08/lib/librte_ether/rte_flow_driver.h
dpdk-17.08/lib/librte_ether/rte_tm.c
dpdk-17.08/lib/librte_ether/rte_tm.h
dpdk-17.08/lib/librte_ether/rte_tm_driver.h
dpdk-17.08/lib/librte_eventdev/
dpdk-17.08/lib/librte_eventdev/Makefile
dpdk-17.08/lib/librte_eventdev/rte_event_ring.c
dpdk-17.08/lib/librte_eventdev/rte_event_ring.h
dpdk-17.08/lib/librte_eventdev/rte_eventdev.c
dpdk-17.08/lib/librte_eventdev/rte_eventdev.h
dpdk-17.08/lib/librte_eventdev/rte_eventdev_pmd.h
dpdk-17.08/lib/librte_eventdev/rte_eventdev_pmd_pci.h
dpdk-17.08/lib/librte_eventdev/rte_eventdev_pmd_vdev.h
dpdk-17.08/lib/librte_eventdev/rte_eventdev_version.map
dpdk-17.08/lib/librte_gro/
dpdk-17.08/lib/librte_gro/Makefile
dpdk-17.08/lib/librte_gro/gro_tcp4.c
dpdk-17.08/lib/librte_gro/gro_tcp4.h
dpdk-17.08/lib/librte_gro/rte_gro.c
dpdk-17.08/lib/librte_gro/rte_gro.h
dpdk-17.08/lib/librte_gro/rte_gro_version.map
dpdk-17.08/lib/librte_hash/
dpdk-17.08/lib/librte_hash/Makefile
dpdk-17.08/lib/librte_hash/rte_cmp_arm64.h
dpdk-17.08/lib/librte_hash/rte_cmp_x86.h
dpdk-17.08/lib/librte_hash/rte_crc_arm64.h
dpdk-17.08/lib/librte_hash/rte_cuckoo_hash.c
dpdk-17.08/lib/librte_hash/rte_cuckoo_hash.h
dpdk-17.08/lib/librte_hash/rte_cuckoo_hash_x86.h
dpdk-17.08/lib/librte_hash/rte_fbk_hash.c
dpdk-17.08/lib/librte_hash/rte_fbk_hash.h
dpdk-17.08/lib/librte_hash/rte_hash.h
dpdk-17.08/lib/librte_hash/rte_hash_crc.h
dpdk-17.08/lib/librte_hash/rte_hash_version.map
dpdk-17.08/lib/librte_hash/rte_jhash.h
dpdk-17.08/lib/librte_hash/rte_thash.h
dpdk-17.08/lib/librte_ip_frag/
dpdk-17.08/lib/librte_ip_frag/Makefile
dpdk-17.08/lib/librte_ip_frag/ip_frag_common.h
dpdk-17.08/lib/librte_ip_frag/ip_frag_internal.c
dpdk-17.08/lib/librte_ip_frag/rte_ip_frag.h
dpdk-17.08/lib/librte_ip_frag/rte_ip_frag_common.c
dpdk-17.08/lib/librte_ip_frag/rte_ipfrag_version.map
dpdk-17.08/lib/librte_ip_frag/rte_ipv4_fragmentation.c
dpdk-17.08/lib/librte_ip_frag/rte_ipv4_reassembly.c
dpdk-17.08/lib/librte_ip_frag/rte_ipv6_fragmentation.c
dpdk-17.08/lib/librte_ip_frag/rte_ipv6_reassembly.c
dpdk-17.08/lib/librte_jobstats/
dpdk-17.08/lib/librte_jobstats/Makefile
dpdk-17.08/lib/librte_jobstats/rte_jobstats.c
dpdk-17.08/lib/librte_jobstats/rte_jobstats.h
dpdk-17.08/lib/librte_jobstats/rte_jobstats_version.map
dpdk-17.08/lib/librte_kni/
dpdk-17.08/lib/librte_kni/Makefile
dpdk-17.08/lib/librte_kni/rte_kni.c
dpdk-17.08/lib/librte_kni/rte_kni.h
dpdk-17.08/lib/librte_kni/rte_kni_fifo.h
dpdk-17.08/lib/librte_kni/rte_kni_version.map
dpdk-17.08/lib/librte_kvargs/
dpdk-17.08/lib/librte_kvargs/Makefile
dpdk-17.08/lib/librte_kvargs/rte_kvargs.c
dpdk-17.08/lib/librte_kvargs/rte_kvargs.h
dpdk-17.08/lib/librte_kvargs/rte_kvargs_version.map
dpdk-17.08/lib/librte_latencystats/
dpdk-17.08/lib/librte_latencystats/Makefile
dpdk-17.08/lib/librte_latencystats/rte_latencystats.c
dpdk-17.08/lib/librte_latencystats/rte_latencystats.h
dpdk-17.08/lib/librte_latencystats/rte_latencystats_version.map
dpdk-17.08/lib/librte_lpm/
dpdk-17.08/lib/librte_lpm/Makefile
dpdk-17.08/lib/librte_lpm/rte_lpm.c
dpdk-17.08/lib/librte_lpm/rte_lpm.h
dpdk-17.08/lib/librte_lpm/rte_lpm6.c
dpdk-17.08/lib/librte_lpm/rte_lpm6.h
dpdk-17.08/lib/librte_lpm/rte_lpm_altivec.h
dpdk-17.08/lib/librte_lpm/rte_lpm_neon.h
dpdk-17.08/lib/librte_lpm/rte_lpm_sse.h
dpdk-17.08/lib/librte_lpm/rte_lpm_version.map
dpdk-17.08/lib/librte_mbuf/
dpdk-17.08/lib/librte_mbuf/Makefile
dpdk-17.08/lib/librte_mbuf/rte_mbuf.c
dpdk-17.08/lib/librte_mbuf/rte_mbuf.h
dpdk-17.08/lib/librte_mbuf/rte_mbuf_ptype.c
dpdk-17.08/lib/librte_mbuf/rte_mbuf_ptype.h
dpdk-17.08/lib/librte_mbuf/rte_mbuf_version.map
dpdk-17.08/lib/librte_mempool/
dpdk-17.08/lib/librte_mempool/Makefile
dpdk-17.08/lib/librte_mempool/rte_mempool.c
dpdk-17.08/lib/librte_mempool/rte_mempool.h
dpdk-17.08/lib/librte_mempool/rte_mempool_ops.c
dpdk-17.08/lib/librte_mempool/rte_mempool_version.map
dpdk-17.08/lib/librte_meter/
dpdk-17.08/lib/librte_meter/Makefile
dpdk-17.08/lib/librte_meter/rte_meter.c
dpdk-17.08/lib/librte_meter/rte_meter.h
dpdk-17.08/lib/librte_meter/rte_meter_version.map
dpdk-17.08/lib/librte_metrics/
dpdk-17.08/lib/librte_metrics/Makefile
dpdk-17.08/lib/librte_metrics/rte_metrics.c
dpdk-17.08/lib/librte_metrics/rte_metrics.h
dpdk-17.08/lib/librte_metrics/rte_metrics_version.map
dpdk-17.08/lib/librte_net/
dpdk-17.08/lib/librte_net/Makefile
dpdk-17.08/lib/librte_net/net_crc_neon.h
dpdk-17.08/lib/librte_net/net_crc_sse.h
dpdk-17.08/lib/librte_net/rte_arp.h
dpdk-17.08/lib/librte_net/rte_ether.h
dpdk-17.08/lib/librte_net/rte_gre.h
dpdk-17.08/lib/librte_net/rte_icmp.h
dpdk-17.08/lib/librte_net/rte_ip.h
dpdk-17.08/lib/librte_net/rte_net.c
dpdk-17.08/lib/librte_net/rte_net.h
dpdk-17.08/lib/librte_net/rte_net_crc.c
dpdk-17.08/lib/librte_net/rte_net_crc.h
dpdk-17.08/lib/librte_net/rte_net_version.map
dpdk-17.08/lib/librte_net/rte_sctp.h
dpdk-17.08/lib/librte_net/rte_tcp.h
dpdk-17.08/lib/librte_net/rte_udp.h
dpdk-17.08/lib/librte_pdump/
dpdk-17.08/lib/librte_pdump/Makefile
dpdk-17.08/lib/librte_pdump/rte_pdump.c
dpdk-17.08/lib/librte_pdump/rte_pdump.h
dpdk-17.08/lib/librte_pdump/rte_pdump_version.map
dpdk-17.08/lib/librte_pipeline/
dpdk-17.08/lib/librte_pipeline/Makefile
dpdk-17.08/lib/librte_pipeline/rte_pipeline.c
dpdk-17.08/lib/librte_pipeline/rte_pipeline.h
dpdk-17.08/lib/librte_pipeline/rte_pipeline_version.map
dpdk-17.08/lib/librte_port/
dpdk-17.08/lib/librte_port/Makefile
dpdk-17.08/lib/librte_port/rte_port.h
dpdk-17.08/lib/librte_port/rte_port_ethdev.c
dpdk-17.08/lib/librte_port/rte_port_ethdev.h
dpdk-17.08/lib/librte_port/rte_port_fd.c
dpdk-17.08/lib/librte_port/rte_port_fd.h
dpdk-17.08/lib/librte_port/rte_port_frag.c
dpdk-17.08/lib/librte_port/rte_port_frag.h
dpdk-17.08/lib/librte_port/rte_port_kni.c
dpdk-17.08/lib/librte_port/rte_port_kni.h
dpdk-17.08/lib/librte_port/rte_port_ras.c
dpdk-17.08/lib/librte_port/rte_port_ras.h
dpdk-17.08/lib/librte_port/rte_port_ring.c
dpdk-17.08/lib/librte_port/rte_port_ring.h
dpdk-17.08/lib/librte_port/rte_port_sched.c
dpdk-17.08/lib/librte_port/rte_port_sched.h
dpdk-17.08/lib/librte_port/rte_port_source_sink.c
dpdk-17.08/lib/librte_port/rte_port_source_sink.h
dpdk-17.08/lib/librte_port/rte_port_version.map
dpdk-17.08/lib/librte_power/
dpdk-17.08/lib/librte_power/Makefile
dpdk-17.08/lib/librte_power/channel_commands.h
dpdk-17.08/lib/librte_power/guest_channel.c
dpdk-17.08/lib/librte_power/guest_channel.h
dpdk-17.08/lib/librte_power/rte_power.c
dpdk-17.08/lib/librte_power/rte_power.h
dpdk-17.08/lib/librte_power/rte_power_acpi_cpufreq.c
dpdk-17.08/lib/librte_power/rte_power_acpi_cpufreq.h
dpdk-17.08/lib/librte_power/rte_power_common.h
dpdk-17.08/lib/librte_power/rte_power_kvm_vm.c
dpdk-17.08/lib/librte_power/rte_power_kvm_vm.h
dpdk-17.08/lib/librte_power/rte_power_version.map
dpdk-17.08/lib/librte_reorder/
dpdk-17.08/lib/librte_reorder/Makefile
dpdk-17.08/lib/librte_reorder/rte_reorder.c
dpdk-17.08/lib/librte_reorder/rte_reorder.h
dpdk-17.08/lib/librte_reorder/rte_reorder_version.map
dpdk-17.08/lib/librte_ring/
dpdk-17.08/lib/librte_ring/Makefile
dpdk-17.08/lib/librte_ring/rte_ring.c
dpdk-17.08/lib/librte_ring/rte_ring.h
dpdk-17.08/lib/librte_ring/rte_ring_version.map
dpdk-17.08/lib/librte_sched/
dpdk-17.08/lib/librte_sched/Makefile
dpdk-17.08/lib/librte_sched/rte_approx.c
dpdk-17.08/lib/librte_sched/rte_approx.h
dpdk-17.08/lib/librte_sched/rte_bitmap.h
dpdk-17.08/lib/librte_sched/rte_reciprocal.c
dpdk-17.08/lib/librte_sched/rte_reciprocal.h
dpdk-17.08/lib/librte_sched/rte_red.c
dpdk-17.08/lib/librte_sched/rte_red.h
dpdk-17.08/lib/librte_sched/rte_sched.c
dpdk-17.08/lib/librte_sched/rte_sched.h
dpdk-17.08/lib/librte_sched/rte_sched_common.h
dpdk-17.08/lib/librte_sched/rte_sched_version.map
dpdk-17.08/lib/librte_table/
dpdk-17.08/lib/librte_table/Makefile
dpdk-17.08/lib/librte_table/rte_lru.h
dpdk-17.08/lib/librte_table/rte_lru_arm64.h
dpdk-17.08/lib/librte_table/rte_lru_x86.h
dpdk-17.08/lib/librte_table/rte_table.h
dpdk-17.08/lib/librte_table/rte_table_acl.c
dpdk-17.08/lib/librte_table/rte_table_acl.h
dpdk-17.08/lib/librte_table/rte_table_array.c
dpdk-17.08/lib/librte_table/rte_table_array.h
dpdk-17.08/lib/librte_table/rte_table_hash.h
dpdk-17.08/lib/librte_table/rte_table_hash_cuckoo.c
dpdk-17.08/lib/librte_table/rte_table_hash_ext.c
dpdk-17.08/lib/librte_table/rte_table_hash_key16.c
dpdk-17.08/lib/librte_table/rte_table_hash_key32.c
dpdk-17.08/lib/librte_table/rte_table_hash_key8.c
dpdk-17.08/lib/librte_table/rte_table_hash_lru.c
dpdk-17.08/lib/librte_table/rte_table_lpm.c
dpdk-17.08/lib/librte_table/rte_table_lpm.h
dpdk-17.08/lib/librte_table/rte_table_lpm_ipv6.c
dpdk-17.08/lib/librte_table/rte_table_lpm_ipv6.h
dpdk-17.08/lib/librte_table/rte_table_stub.c
dpdk-17.08/lib/librte_table/rte_table_stub.h
dpdk-17.08/lib/librte_table/rte_table_version.map
dpdk-17.08/lib/librte_timer/
dpdk-17.08/lib/librte_timer/Makefile
dpdk-17.08/lib/librte_timer/rte_timer.c
dpdk-17.08/lib/librte_timer/rte_timer.h
dpdk-17.08/lib/librte_timer/rte_timer_version.map
dpdk-17.08/lib/librte_vhost/
dpdk-17.08/lib/librte_vhost/Makefile
dpdk-17.08/lib/librte_vhost/fd_man.c
dpdk-17.08/lib/librte_vhost/fd_man.h
dpdk-17.08/lib/librte_vhost/rte_vhost.h
dpdk-17.08/lib/librte_vhost/rte_vhost_version.map
dpdk-17.08/lib/librte_vhost/socket.c
dpdk-17.08/lib/librte_vhost/vhost.c
dpdk-17.08/lib/librte_vhost/vhost.h
dpdk-17.08/lib/librte_vhost/vhost_user.c
dpdk-17.08/lib/librte_vhost/vhost_user.h
dpdk-17.08/lib/librte_vhost/virtio_net.c
dpdk-17.08/mk/
dpdk-17.08/mk/arch/
dpdk-17.08/mk/arch/arm/
dpdk-17.08/mk/arch/arm/rte.vars.mk
dpdk-17.08/mk/arch/arm64/
dpdk-17.08/mk/arch/arm64/rte.vars.mk
dpdk-17.08/mk/arch/i686/
dpdk-17.08/mk/arch/i686/rte.vars.mk
dpdk-17.08/mk/arch/ppc_64/
dpdk-17.08/mk/arch/ppc_64/rte.vars.mk
dpdk-17.08/mk/arch/x86_64/
dpdk-17.08/mk/arch/x86_64/rte.vars.mk
dpdk-17.08/mk/arch/x86_x32/
dpdk-17.08/mk/arch/x86_x32/rte.vars.mk
dpdk-17.08/mk/exec-env/
dpdk-17.08/mk/exec-env/bsdapp/
dpdk-17.08/mk/exec-env/bsdapp/rte.app.mk
dpdk-17.08/mk/exec-env/bsdapp/rte.vars.mk
dpdk-17.08/mk/exec-env/linuxapp/
dpdk-17.08/mk/exec-env/linuxapp/rte.app.mk
dpdk-17.08/mk/exec-env/linuxapp/rte.vars.mk
dpdk-17.08/mk/internal/
dpdk-17.08/mk/internal/rte.build-post.mk
dpdk-17.08/mk/internal/rte.build-pre.mk
dpdk-17.08/mk/internal/rte.clean-post.mk
dpdk-17.08/mk/internal/rte.clean-pre.mk
dpdk-17.08/mk/internal/rte.compile-post.mk
dpdk-17.08/mk/internal/rte.compile-pre.mk
dpdk-17.08/mk/internal/rte.extvars.mk
dpdk-17.08/mk/internal/rte.install-post.mk
dpdk-17.08/mk/internal/rte.install-pre.mk
dpdk-17.08/mk/machine/
dpdk-17.08/mk/machine/armv7a/
dpdk-17.08/mk/machine/armv7a/rte.vars.mk
dpdk-17.08/mk/machine/armv8a/
dpdk-17.08/mk/machine/armv8a/rte.vars.mk
dpdk-17.08/mk/machine/atm/
dpdk-17.08/mk/machine/atm/rte.vars.mk
dpdk-17.08/mk/machine/default/
dpdk-17.08/mk/machine/default/rte.vars.mk
dpdk-17.08/mk/machine/dpaa2/
dpdk-17.08/mk/machine/dpaa2/rte.vars.mk
dpdk-17.08/mk/machine/hsw/
dpdk-17.08/mk/machine/hsw/rte.vars.mk
dpdk-17.08/mk/machine/ivb/
dpdk-17.08/mk/machine/ivb/rte.vars.mk
dpdk-17.08/mk/machine/native/
dpdk-17.08/mk/machine/native/rte.vars.mk
dpdk-17.08/mk/machine/nhm/
dpdk-17.08/mk/machine/nhm/rte.vars.mk
dpdk-17.08/mk/machine/power8/
dpdk-17.08/mk/machine/power8/rte.vars.mk
dpdk-17.08/mk/machine/snb/
dpdk-17.08/mk/machine/snb/rte.vars.mk
dpdk-17.08/mk/machine/thunderx/
dpdk-17.08/mk/machine/thunderx/rte.vars.mk
dpdk-17.08/mk/machine/tilegx/
dpdk-17.08/mk/machine/tilegx/rte.vars.mk
dpdk-17.08/mk/machine/wsm/
dpdk-17.08/mk/machine/wsm/rte.vars.mk
dpdk-17.08/mk/machine/xgene1/
dpdk-17.08/mk/machine/xgene1/rte.vars.mk
dpdk-17.08/mk/rte.app.mk
dpdk-17.08/mk/rte.bsdmodule.mk
dpdk-17.08/mk/rte.combinedlib.mk
dpdk-17.08/mk/rte.cpuflags.mk
dpdk-17.08/mk/rte.extapp.mk
dpdk-17.08/mk/rte.extlib.mk
dpdk-17.08/mk/rte.extobj.mk
dpdk-17.08/mk/rte.extshared.mk
dpdk-17.08/mk/rte.extsubdir.mk
dpdk-17.08/mk/rte.gnuconfigure.mk
dpdk-17.08/mk/rte.hostapp.mk
dpdk-17.08/mk/rte.hostlib.mk
dpdk-17.08/mk/rte.install.mk
dpdk-17.08/mk/rte.lib.mk
dpdk-17.08/mk/rte.module.mk
dpdk-17.08/mk/rte.obj.mk
dpdk-17.08/mk/rte.sdkbuild.mk
dpdk-17.08/mk/rte.sdkconfig.mk
dpdk-17.08/mk/rte.sdkdepdirs.mk
dpdk-17.08/mk/rte.sdkdoc.mk
dpdk-17.08/mk/rte.sdkexamples.mk
dpdk-17.08/mk/rte.sdkgcov.mk
dpdk-17.08/mk/rte.sdkinstall.mk
dpdk-17.08/mk/rte.sdkroot.mk
dpdk-17.08/mk/rte.sdktest.mk
dpdk-17.08/mk/rte.shared.mk
dpdk-17.08/mk/rte.subdir.mk
dpdk-17.08/mk/rte.vars.mk
dpdk-17.08/mk/target/
dpdk-17.08/mk/target/generic/
dpdk-17.08/mk/target/generic/rte.app.mk
dpdk-17.08/mk/target/generic/rte.vars.mk
dpdk-17.08/mk/toolchain/
dpdk-17.08/mk/toolchain/clang/
dpdk-17.08/mk/toolchain/clang/rte.toolchain-compat.mk
dpdk-17.08/mk/toolchain/clang/rte.vars.mk
dpdk-17.08/mk/toolchain/gcc/
dpdk-17.08/mk/toolchain/gcc/rte.toolchain-compat.mk
dpdk-17.08/mk/toolchain/gcc/rte.vars.mk
dpdk-17.08/mk/toolchain/icc/
dpdk-17.08/mk/toolchain/icc/rte.toolchain-compat.mk
dpdk-17.08/mk/toolchain/icc/rte.vars.mk
dpdk-17.08/pkg/
dpdk-17.08/pkg/dpdk.spec
dpdk-17.08/test/
dpdk-17.08/test/Makefile
dpdk-17.08/test/cmdline_test/
dpdk-17.08/test/cmdline_test/Makefile
dpdk-17.08/test/cmdline_test/cmdline_test.c
dpdk-17.08/test/cmdline_test/cmdline_test.h
dpdk-17.08/test/cmdline_test/cmdline_test.py
dpdk-17.08/test/cmdline_test/cmdline_test_data.py
dpdk-17.08/test/cmdline_test/commands.c
dpdk-17.08/test/test-acl/
dpdk-17.08/test/test-acl/Makefile
dpdk-17.08/test/test-acl/main.c
dpdk-17.08/test/test-pipeline/
dpdk-17.08/test/test-pipeline/Makefile
dpdk-17.08/test/test-pipeline/config.c
dpdk-17.08/test/test-pipeline/init.c
dpdk-17.08/test/test-pipeline/main.c
dpdk-17.08/test/test-pipeline/main.h
dpdk-17.08/test/test-pipeline/pipeline_acl.c
dpdk-17.08/test/test-pipeline/pipeline_hash.c
dpdk-17.08/test/test-pipeline/pipeline_lpm.c
dpdk-17.08/test/test-pipeline/pipeline_lpm_ipv6.c
dpdk-17.08/test/test-pipeline/pipeline_stub.c
dpdk-17.08/test/test-pipeline/runtime.c
dpdk-17.08/test/test/
dpdk-17.08/test/test/Makefile
dpdk-17.08/test/test/autotest.py
dpdk-17.08/test/test/autotest_data.py
dpdk-17.08/test/test/autotest_runner.py
dpdk-17.08/test/test/autotest_test_funcs.py
dpdk-17.08/test/test/commands.c
dpdk-17.08/test/test/packet_burst_generator.c
dpdk-17.08/test/test/packet_burst_generator.h
dpdk-17.08/test/test/process.h
dpdk-17.08/test/test/resource.c
dpdk-17.08/test/test/resource.h
dpdk-17.08/test/test/test.c
dpdk-17.08/test/test/test.h
dpdk-17.08/test/test/test_acl.c
dpdk-17.08/test/test/test_acl.h
dpdk-17.08/test/test/test_alarm.c
dpdk-17.08/test/test/test_atomic.c
dpdk-17.08/test/test/test_byteorder.c
dpdk-17.08/test/test/test_cfgfile.c
dpdk-17.08/test/test/test_cfgfiles/
dpdk-17.08/test/test/test_cfgfiles/etc/
dpdk-17.08/test/test/test_cfgfiles/etc/empty.ini
dpdk-17.08/test/test/test_cfgfiles/etc/empty_key_value.ini
dpdk-17.08/test/test/test_cfgfiles/etc/invalid_section.ini
dpdk-17.08/test/test/test_cfgfiles/etc/line_too_long.ini
dpdk-17.08/test/test/test_cfgfiles/etc/missing_section.ini
dpdk-17.08/test/test/test_cfgfiles/etc/sample1.ini
dpdk-17.08/test/test/test_cfgfiles/etc/sample2.ini
dpdk-17.08/test/test/test_cmdline.c
dpdk-17.08/test/test/test_cmdline.h
dpdk-17.08/test/test/test_cmdline_cirbuf.c
dpdk-17.08/test/test/test_cmdline_etheraddr.c
dpdk-17.08/test/test/test_cmdline_ipaddr.c
dpdk-17.08/test/test/test_cmdline_lib.c
dpdk-17.08/test/test/test_cmdline_num.c
dpdk-17.08/test/test/test_cmdline_portlist.c
dpdk-17.08/test/test/test_cmdline_string.c
dpdk-17.08/test/test/test_common.c
dpdk-17.08/test/test/test_cpuflags.c
dpdk-17.08/test/test/test_crc.c
dpdk-17.08/test/test/test_cryptodev.c
dpdk-17.08/test/test/test_cryptodev.h
dpdk-17.08/test/test/test_cryptodev_aes_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_blockcipher.c
dpdk-17.08/test/test/test_cryptodev_blockcipher.h
dpdk-17.08/test/test/test_cryptodev_des_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_gcm_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_hash_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_hmac_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_kasumi_hash_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_kasumi_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_perf.c
dpdk-17.08/test/test/test_cryptodev_snow3g_hash_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_snow3g_test_vectors.h
dpdk-17.08/test/test/test_cryptodev_zuc_test_vectors.h
dpdk-17.08/test/test/test_cycles.c
dpdk-17.08/test/test/test_debug.c
dpdk-17.08/test/test/test_devargs.c
dpdk-17.08/test/test/test_distributor.c
dpdk-17.08/test/test/test_distributor_perf.c
dpdk-17.08/test/test/test_eal_flags.c
dpdk-17.08/test/test/test_eal_fs.c
dpdk-17.08/test/test/test_efd.c
dpdk-17.08/test/test/test_efd_perf.c
dpdk-17.08/test/test/test_errno.c
dpdk-17.08/test/test/test_event_ring.c
dpdk-17.08/test/test/test_eventdev.c
dpdk-17.08/test/test/test_eventdev_octeontx.c
dpdk-17.08/test/test/test_eventdev_sw.c
dpdk-17.08/test/test/test_func_reentrancy.c
dpdk-17.08/test/test/test_hash.c
dpdk-17.08/test/test/test_hash_functions.c
dpdk-17.08/test/test/test_hash_multiwriter.c
dpdk-17.08/test/test/test_hash_perf.c
dpdk-17.08/test/test/test_hash_scaling.c
dpdk-17.08/test/test/test_interrupts.c
dpdk-17.08/test/test/test_kni.c
dpdk-17.08/test/test/test_kvargs.c
dpdk-17.08/test/test/test_link_bonding.c
dpdk-17.08/test/test/test_link_bonding_mode4.c
dpdk-17.08/test/test/test_link_bonding_rssconf.c
dpdk-17.08/test/test/test_logs.c
dpdk-17.08/test/test/test_lpm.c
dpdk-17.08/test/test/test_lpm6.c
dpdk-17.08/test/test/test_lpm6_data.h
dpdk-17.08/test/test/test_lpm6_perf.c
dpdk-17.08/test/test/test_lpm_perf.c
dpdk-17.08/test/test/test_malloc.c
dpdk-17.08/test/test/test_mbuf.c
dpdk-17.08/test/test/test_memcpy.c
dpdk-17.08/test/test/test_memcpy_perf.c
dpdk-17.08/test/test/test_memory.c
dpdk-17.08/test/test/test_mempool.c
dpdk-17.08/test/test/test_mempool_perf.c
dpdk-17.08/test/test/test_memzone.c
dpdk-17.08/test/test/test_meter.c
dpdk-17.08/test/test/test_mp_secondary.c
dpdk-17.08/test/test/test_per_lcore.c
dpdk-17.08/test/test/test_pmd_perf.c
dpdk-17.08/test/test/test_pmd_ring.c
dpdk-17.08/test/test/test_pmd_ring_perf.c
dpdk-17.08/test/test/test_power.c
dpdk-17.08/test/test/test_power_acpi_cpufreq.c
dpdk-17.08/test/test/test_power_kvm_vm.c
dpdk-17.08/test/test/test_prefetch.c
dpdk-17.08/test/test/test_red.c
dpdk-17.08/test/test/test_reorder.c
dpdk-17.08/test/test/test_resource.c
dpdk-17.08/test/test/test_ring.c
dpdk-17.08/test/test/test_ring_perf.c
dpdk-17.08/test/test/test_rwlock.c
dpdk-17.08/test/test/test_sched.c
dpdk-17.08/test/test/test_service_cores.c
dpdk-17.08/test/test/test_spinlock.c
dpdk-17.08/test/test/test_string_fns.c
dpdk-17.08/test/test/test_table.c
dpdk-17.08/test/test/test_table.h
dpdk-17.08/test/test/test_table_acl.c
dpdk-17.08/test/test/test_table_acl.h
dpdk-17.08/test/test/test_table_combined.c
dpdk-17.08/test/test/test_table_combined.h
dpdk-17.08/test/test/test_table_pipeline.c
dpdk-17.08/test/test/test_table_pipeline.h
dpdk-17.08/test/test/test_table_ports.c
dpdk-17.08/test/test/test_table_ports.h
dpdk-17.08/test/test/test_table_tables.c
dpdk-17.08/test/test/test_table_tables.h
dpdk-17.08/test/test/test_tailq.c
dpdk-17.08/test/test/test_thash.c
dpdk-17.08/test/test/test_timer.c
dpdk-17.08/test/test/test_timer_perf.c
dpdk-17.08/test/test/test_timer_racecond.c
dpdk-17.08/test/test/test_version.c
dpdk-17.08/test/test/test_xmmt_ops.h
dpdk-17.08/test/test/virtual_pmd.c
dpdk-17.08/test/test/virtual_pmd.h
dpdk-17.08/usertools/
dpdk-17.08/usertools/cpu_layout.py
dpdk-17.08/usertools/dpdk-devbind.py
dpdk-17.08/usertools/dpdk-pmdinfo.py
dpdk-17.08/usertools/dpdk-setup.sh
make: Entering directory '/home/vagrant/dev/netbricks/3rdparty/dpdk'
Configuration done using x86_64-native-linuxapp-gcc
make: Leaving directory '/home/vagrant/dev/netbricks/3rdparty/dpdk'
make: Entering directory '/home/vagrant/dev/netbricks/3rdparty/dpdk'
== Build lib
== Build lib/librte_compat
== Build lib/librte_eal
  SYMLINK-FILE include/rte_compat.h
== Build lib/librte_eal/common
  SYMLINK-FILE include/generic/rte_atomic.h
  SYMLINK-FILE include/generic/rte_byteorder.h
  SYMLINK-FILE include/generic/rte_cycles.h
  SYMLINK-FILE include/generic/rte_prefetch.h
  SYMLINK-FILE include/generic/rte_spinlock.h
  SYMLINK-FILE include/generic/rte_memcpy.h
  SYMLINK-FILE include/generic/rte_rwlock.h
  SYMLINK-FILE include/generic/rte_vect.h
  SYMLINK-FILE include/generic/rte_cpuflags.h
  SYMLINK-FILE include/generic/rte_pause.h
  SYMLINK-FILE include/generic/rte_io.h
  SYMLINK-FILE include/rte_branch_prediction.h
  SYMLINK-FILE include/rte_common.h
  SYMLINK-FILE include/rte_debug.h
  SYMLINK-FILE include/rte_eal.h
  SYMLINK-FILE include/rte_errno.h
  SYMLINK-FILE include/rte_launch.h
  SYMLINK-FILE include/rte_lcore.h
  SYMLINK-FILE include/rte_log.h
  SYMLINK-FILE include/rte_memory.h
  SYMLINK-FILE include/rte_memzone.h
  SYMLINK-FILE include/rte_pci.h
  SYMLINK-FILE include/rte_per_lcore.h
  SYMLINK-FILE include/rte_random.h
  SYMLINK-FILE include/rte_tailq.h
  SYMLINK-FILE include/rte_interrupts.h
  SYMLINK-FILE include/rte_string_fns.h
  SYMLINK-FILE include/rte_version.h
  SYMLINK-FILE include/rte_alarm.h
  SYMLINK-FILE include/rte_eal_memconfig.h
  SYMLINK-FILE include/rte_malloc_heap.h
  SYMLINK-FILE include/rte_hexdump.h
  SYMLINK-FILE include/rte_devargs.h
  SYMLINK-FILE include/rte_bus.h
  SYMLINK-FILE include/rte_dev.h
  SYMLINK-FILE include/rte_vdev.h
  SYMLINK-FILE include/rte_pci_dev_feature_defs.h
  SYMLINK-FILE include/rte_pci_dev_features.h
  SYMLINK-FILE include/rte_malloc.h
  SYMLINK-FILE include/rte_keepalive.h
  SYMLINK-FILE include/rte_time.h
  SYMLINK-FILE include/rte_service.h
  SYMLINK-FILE include/rte_service_component.h
  SYMLINK-FILE include/rte_rwlock.h
  SYMLINK-FILE include/rte_memcpy.h
  SYMLINK-FILE include/rte_cycles.h
  SYMLINK-FILE include/rte_pause.h
  SYMLINK-FILE include/rte_spinlock.h
  SYMLINK-FILE include/rte_atomic_32.h
  SYMLINK-FILE include/rte_vect.h
  SYMLINK-FILE include/rte_prefetch.h
  SYMLINK-FILE include/rte_byteorder_32.h
  SYMLINK-FILE include/rte_atomic_64.h
  SYMLINK-FILE include/rte_rtm.h
  SYMLINK-FILE include/rte_cpuflags.h
  SYMLINK-FILE include/rte_byteorder_64.h
  SYMLINK-FILE include/rte_atomic.h
  SYMLINK-FILE include/rte_io.h
  SYMLINK-FILE include/rte_byteorder.h
== Build lib/librte_eal/linuxapp
== Build lib/librte_eal/linuxapp/eal
== Build lib/librte_eal/linuxapp/igb_uio
  CC eal.o
  CC eal_hugepage_info.o
  CC eal_memory.o
  CC eal_thread.o
  CC eal_log.o
  CC eal_vfio.o
  CC eal_vfio_mp_sync.o
  CC eal_pci.o
  CC eal_pci_uio.o
  CC eal_pci_vfio.o
  CC eal_debug.o
  CC eal_lcore.o
  CC eal_timer.o
  CC eal_interrupts.o
  CC eal_alarm.o
  CC eal_common_lcore.o
  CC eal_common_timer.o
  CC eal_common_memzone.o
  CC eal_common_log.o
  CC eal_common_launch.o
  CC eal_common_vdev.o
  CC eal_common_pci.o
  CC eal_common_pci_uio.o
  CC eal_common_memory.o
  CC eal_common_tailqs.o
  CC eal_common_errno.o
  CC eal_common_cpuflags.o
  CC eal_common_string_fns.o
  CC eal_common_hexdump.o
  CC eal_common_devargs.o
  CC eal_common_dev.o
  CC eal_common_bus.o
  CC eal_common_options.o
  CC eal_common_thread.o
  CC eal_common_proc.o
  CC rte_malloc.o
  CC malloc_elem.o
  CC malloc_heap.o
  CC rte_keepalive.o
  CC rte_service.o
  CC rte_cpuflags.o
  CC rte_spinlock.o
  SYMLINK-FILE include/exec-env/rte_interrupts.h
  SYMLINK-FILE include/exec-env/rte_kni_common.h
  SYMLINK-FILE include/exec-env/rte_dom0_common.h
  AR librte_eal.a
  INSTALL-LIB librte_eal.a
  CC [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/igb_uio/igb_uio.o
== Build lib/librte_eal/linuxapp/kni
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/igb_uio/igb_uio.mod.o
  LD [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/igb_uio/igb_uio.ko
INSTALL-MODULE igb_uio.ko
  CC [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/kni/kni_misc.o
  CC [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/kni/kni_net.o
  LD [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/kni/rte_kni.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/kni/rte_kni.mod.o
  LD [M]  /home/vagrant/dev/netbricks/3rdparty/dpdk/build/build/lib/librte_eal/linuxapp/kni/rte_kni.ko
INSTALL-MODULE rte_kni.ko
== Build lib/librte_timer
== Build lib/librte_cfgfile
== Build lib/librte_cmdline
== Build lib/librte_kvargs
== Build lib/librte_lpm
== Build lib/librte_ring
  CC cmdline.o
  CC rte_cfgfile.o
  CC rte_lpm.o
  CC rte_timer.o
  CC rte_kvargs.o
  CC rte_ring.o
  SYMLINK-FILE include/rte_kvargs.h
  AR librte_kvargs.a
  INSTALL-LIB librte_kvargs.a
  CC cmdline_cirbuf.o
== Build lib/librte_acl
  SYMLINK-FILE include/rte_ring.h
  AR librte_ring.a
  INSTALL-LIB librte_ring.a
  SYMLINK-FILE include/rte_cfgfile.h
  SYMLINK-FILE include/rte_timer.h
  AR librte_cfgfile.a
  CC rte_lpm6.o
  INSTALL-LIB librte_cfgfile.a
== Build lib/librte_jobstats
  CC cmdline_parse.o
  AR librte_timer.a
  INSTALL-LIB librte_timer.a
== Build lib/librte_metrics
  CC tb_mem.o
  CC rte_jobstats.o
  CC cmdline_parse_etheraddr.o
  CC rte_metrics.o
  CC cmdline_parse_ipaddr.o
  CC rte_acl.o
  SYMLINK-FILE include/rte_metrics.h
  AR librte_metrics.a
  INSTALL-LIB librte_metrics.a
  SYMLINK-FILE include/rte_jobstats.h
  CC cmdline_parse_num.o
  CC cmdline_parse_string.o
  AR librte_jobstats.a
  INSTALL-LIB librte_jobstats.a
  CC acl_bld.o
== Build lib/librte_power
  CC acl_gen.o
  SYMLINK-FILE include/rte_lpm.h
  CC cmdline_rdline.o
  SYMLINK-FILE include/rte_lpm6.h
  SYMLINK-FILE include/rte_lpm_sse.h
  AR librte_lpm.a
  INSTALL-LIB librte_lpm.a
== Build lib/librte_meter
  CC cmdline_vt100.o
  CC rte_power.o
  CC rte_power_acpi_cpufreq.o
  CC rte_meter.o
  CC cmdline_socket.o
  CC cmdline_parse_portlist.o
  CC rte_power_kvm_vm.o
  SYMLINK-FILE include/rte_meter.h
  AR librte_meter.a
  SYMLINK-FILE include/cmdline.h
  INSTALL-LIB librte_meter.a
  SYMLINK-FILE include/cmdline_parse.h
  SYMLINK-FILE include/cmdline_parse_num.h
  CC acl_run_scalar.o
  SYMLINK-FILE include/cmdline_parse_ipaddr.h
  CC guest_channel.o
  SYMLINK-FILE include/cmdline_parse_etheraddr.h
  SYMLINK-FILE include/cmdline_parse_string.h
  SYMLINK-FILE include/cmdline_rdline.h
  CC acl_run_sse.o
  SYMLINK-FILE include/cmdline_vt100.h
  SYMLINK-FILE include/cmdline_socket.h
  SYMLINK-FILE include/cmdline_cirbuf.h
== Build lib/librte_mempool
  SYMLINK-FILE include/cmdline_parse_portlist.h
  AR librte_cmdline.a
  INSTALL-LIB librte_cmdline.a
== Build lib/librte_eventdev
  SYMLINK-FILE include/rte_power.h
  AR librte_power.a
  INSTALL-LIB librte_power.a
== Build lib/librte_hash
  CC rte_mempool.o
  CC rte_eventdev.o
  CC rte_cuckoo_hash.o
  CC rte_event_ring.o
  CC acl_run_avx2.o
  SYMLINK-FILE include/rte_eventdev.h
  SYMLINK-FILE include/rte_eventdev_pmd.h
  SYMLINK-FILE include/rte_eventdev_pmd_pci.h
  SYMLINK-FILE include/rte_eventdev_pmd_vdev.h
  SYMLINK-FILE include/rte_acl_osdep.h
  SYMLINK-FILE include/rte_acl.h
  SYMLINK-FILE include/rte_event_ring.h
  CC rte_mempool_ops.o
  SYMLINK-FILE include/rte_mempool.h
  CC rte_fbk_hash.o
  AR librte_eventdev.a
  SYMLINK-FILE include/rte_hash.h
  INSTALL-LIB librte_eventdev.a
  SYMLINK-FILE include/rte_hash_crc.h
  SYMLINK-FILE include/rte_jhash.h
  SYMLINK-FILE include/rte_thash.h
  SYMLINK-FILE include/rte_fbk_hash.h
  AR librte_mempool.a
  INSTALL-LIB librte_mempool.a
== Build lib/librte_mbuf
  SYMLINK-FILE include/rte_mbuf.h
  CC rte_mbuf_ptype.o
  CC rte_mbuf.o
  SYMLINK-FILE include/rte_mbuf_ptype.h
  AR librte_mbuf.a
  INSTALL-LIB librte_mbuf.a
== Build lib/librte_net
== Build lib/librte_reorder
== Build lib/librte_cryptodev
  SYMLINK-FILE include/rte_reorder.h
  CC rte_net.o
  CC rte_reorder.o
  CC rte_net_crc.o
  CC rte_cryptodev.o
  AR librte_hash.a
  INSTALL-LIB librte_hash.a
  CC rte_cryptodev_pmd.o
  SYMLINK-FILE include/rte_ip.h
  SYMLINK-FILE include/rte_tcp.h
  SYMLINK-FILE include/rte_crypto.h
  SYMLINK-FILE include/rte_udp.h
  SYMLINK-FILE include/rte_crypto_sym.h
  SYMLINK-FILE include/rte_sctp.h
  SYMLINK-FILE include/rte_cryptodev.h
  SYMLINK-FILE include/rte_cryptodev_pmd.h
  SYMLINK-FILE include/rte_icmp.h
  SYMLINK-FILE include/rte_arp.h
  SYMLINK-FILE include/rte_cryptodev_vdev.h
  SYMLINK-FILE include/rte_ether.h
  SYMLINK-FILE include/rte_cryptodev_pci.h
  SYMLINK-FILE include/rte_gre.h
  SYMLINK-FILE include/rte_net.h
  SYMLINK-FILE include/rte_net_crc.h
== Build lib/librte_efd
  AR librte_net.a
  INSTALL-LIB librte_net.a
== Build lib/librte_ether
== Build lib/librte_sched
  AR librte_reorder.a
  INSTALL-LIB librte_reorder.a
  SYMLINK-FILE include/rte_efd.h
  CC rte_efd.o
  CC rte_flow.o
  CC rte_ethdev.o
  AR librte_cryptodev.a
  INSTALL-LIB librte_cryptodev.a
  CC rte_tm.o
  AR librte_acl.a
  INSTALL-LIB librte_acl.a
  SYMLINK-FILE include/rte_ethdev.h
  SYMLINK-FILE include/rte_ethdev_pci.h
  CC rte_sched.o
  CC rte_red.o
  CC rte_approx.o
  CC rte_reciprocal.o
  SYMLINK-FILE include/rte_sched.h
  SYMLINK-FILE include/rte_ethdev_vdev.h
  SYMLINK-FILE include/rte_bitmap.h
  SYMLINK-FILE include/rte_eth_ctrl.h
  SYMLINK-FILE include/rte_sched_common.h
  SYMLINK-FILE include/rte_dev_info.h
  SYMLINK-FILE include/rte_red.h
  SYMLINK-FILE include/rte_flow.h
  SYMLINK-FILE include/rte_approx.h
  SYMLINK-FILE include/rte_flow_driver.h
  SYMLINK-FILE include/rte_reciprocal.h
  SYMLINK-FILE include/rte_tm.h
  SYMLINK-FILE include/rte_tm_driver.h
  AR librte_efd.a
  INSTALL-LIB librte_efd.a
  AR librte_ethdev.a
  INSTALL-LIB librte_ethdev.a
== Build lib/librte_ip_frag
== Build lib/librte_bitratestats
== Build lib/librte_gro
== Build lib/librte_vhost
== Build lib/librte_latencystats
  AR librte_sched.a
  INSTALL-LIB librte_sched.a
== Build lib/librte_distributor
  CC rte_bitrate.o
  CC rte_gro.o
  CC rte_latencystats.o
  CC fd_man.o
  CC rte_ipv4_fragmentation.o
  CC rte_distributor_v20.o
  CC socket.o
  SYMLINK-FILE include/rte_bitrate.h
  AR librte_bitratestats.a
  INSTALL-LIB librte_bitratestats.a
== Build lib/librte_kni
  CC gro_tcp4.o
  SYMLINK-FILE include/rte_latencystats.h
  AR librte_latencystats.a
  INSTALL-LIB librte_latencystats.a
  CC rte_ipv6_fragmentation.o
  CC rte_distributor.o
  SYMLINK-FILE include/rte_gro.h
  CC vhost.o
  CC rte_distributor_match_sse.o
  CC rte_kni.o
  AR librte_gro.a
  INSTALL-LIB librte_gro.a
== Build lib/librte_pdump
  SYMLINK-FILE include/rte_distributor.h
  CC rte_ipv4_reassembly.o
  CC rte_ipv6_reassembly.o
  CC vhost_user.o
  CC rte_pdump.o
  SYMLINK-FILE include/rte_pdump.h
  CC rte_ip_frag_common.o
  CC virtio_net.o
  AR librte_distributor.a
  SYMLINK-FILE include/rte_kni.h
  INSTALL-LIB librte_distributor.a
  AR librte_kni.a
  CC ip_frag_internal.o
  INSTALL-LIB librte_kni.a
  SYMLINK-FILE include/rte_vhost.h
  SYMLINK-FILE include/rte_ip_frag.h
  AR librte_pdump.a
  INSTALL-LIB librte_pdump.a
  AR librte_ip_frag.a
  INSTALL-LIB librte_ip_frag.a
== Build lib/librte_port
  CC rte_port_ethdev.o
  CC rte_port_ring.o
  CC rte_port_ras.o
  CC rte_port_frag.o
  CC rte_port_sched.o
  CC rte_port_fd.o
  CC rte_port_kni.o
  CC rte_port_source_sink.o
  AR librte_vhost.a
  INSTALL-LIB librte_vhost.a
  SYMLINK-FILE include/rte_port.h
  SYMLINK-FILE include/rte_port_ethdev.h
  SYMLINK-FILE include/rte_port_ring.h
  SYMLINK-FILE include/rte_port_frag.h
  SYMLINK-FILE include/rte_port_ras.h
  SYMLINK-FILE include/rte_port_sched.h
  SYMLINK-FILE include/rte_port_fd.h
  SYMLINK-FILE include/rte_port_kni.h
  SYMLINK-FILE include/rte_port_source_sink.h
  AR librte_port.a
  INSTALL-LIB librte_port.a
== Build lib/librte_table
  CC rte_table_lpm.o
  CC rte_table_lpm_ipv6.o
  CC rte_table_acl.o
  CC rte_table_hash_cuckoo.o
  CC rte_table_hash_key8.o
  CC rte_table_hash_key16.o
  CC rte_table_hash_key32.o
  CC rte_table_hash_ext.o
  CC rte_table_hash_lru.o
  CC rte_table_array.o
  CC rte_table_stub.o
  SYMLINK-FILE include/rte_table.h
  SYMLINK-FILE include/rte_table_lpm.h
  SYMLINK-FILE include/rte_table_lpm_ipv6.h
  SYMLINK-FILE include/rte_table_acl.h
  SYMLINK-FILE include/rte_table_hash.h
  SYMLINK-FILE include/rte_lru.h
  SYMLINK-FILE include/rte_lru_x86.h
  SYMLINK-FILE include/rte_table_array.h
  SYMLINK-FILE include/rte_table_stub.h
  AR librte_table.a
  INSTALL-LIB librte_table.a
== Build lib/librte_pipeline
  SYMLINK-FILE include/rte_pipeline.h
  CC rte_pipeline.o
  AR librte_pipeline.a
  INSTALL-LIB librte_pipeline.a
== Build buildtools
== Build buildtools/pmdinfogen
  HOSTCC pmdinfogen.o
  HOSTLD dpdk-pmdinfogen
  INSTALL-HOSTAPP dpdk-pmdinfogen
== Build drivers
== Build drivers/bus
== Build drivers/mempool
== Build drivers/event
== Build drivers/event/skeleton
== Build drivers/event/octeontx
== Build drivers/event/sw
== Build drivers/mempool/ring
== Build drivers/mempool/stack
  CC rte_mempool_ring.o
  CC skeleton_eventdev.o
  CC rte_mempool_stack.o
  CC sw_evdev_worker.o
  CC sw_evdev.o
  CC ssovf_worker.o
  PMDINFO skeleton_eventdev.o.pmd.c
  CC skeleton_eventdev.o.pmd.o
  LD skeleton_eventdev.o
  AR librte_pmd_skeleton_event.a
  INSTALL-LIB librte_pmd_skeleton_event.a
  CC sw_evdev_scheduler.o
  CC ssovf_evdev.o
  CC sw_evdev_xstats.o
  PMDINFO ssovf_evdev.o.pmd.c
  CC ssovf_evdev.o.pmd.o
  AR librte_mempool_stack.a
  INSTALL-LIB librte_mempool_stack.a
  LD ssovf_evdev.o
  CC ssovf_probe.o
  CC ssovf_mbox.o
  PMDINFO sw_evdev.o.pmd.c
  CC sw_evdev.o.pmd.o
  LD sw_evdev.o
  PMDINFO ssovf_probe.o.pmd.c
  CC ssovf_probe.o.pmd.o
  SYMLINK-FILE include/rte_pmd_octeontx_ssovf.h
  LD ssovf_probe.o
  AR librte_pmd_octeontx_ssovf.a
  INSTALL-LIB librte_pmd_octeontx_ssovf.a
  AR librte_mempool_ring.a
  INSTALL-LIB librte_mempool_ring.a
== Build drivers/crypto
== Build drivers/net
== Build drivers/crypto/null
== Build drivers/crypto/scheduler
== Build drivers/net/af_packet
== Build drivers/net/ark
== Build drivers/net/avp
  AR librte_pmd_sw_event.a
  INSTALL-LIB librte_pmd_sw_event.a
== Build drivers/net/bonding
  CC scheduler_pmd.o
  CC null_crypto_pmd.o
  CC rte_eth_af_packet.o
  CC avp_ethdev.o
  CC ark_ddm.o
  CC rte_eth_bond_api.o
  CC ark_ethdev.o
  CC scheduler_pmd_ops.o
  PMDINFO null_crypto_pmd.o.pmd.c
  CC null_crypto_pmd.o.pmd.o
  LD null_crypto_pmd.o
  CC null_crypto_pmd_ops.o
  CC rte_eth_bond_pmd.o
  PMDINFO ark_ethdev.o.pmd.c
  CC ark_ethdev.o.pmd.o
  LD ark_ethdev.o
  CC ark_ethdev_rx.o
  CC rte_cryptodev_scheduler.o
  AR librte_pmd_null_crypto.a
  INSTALL-LIB librte_pmd_null_crypto.a
  CC scheduler_roundrobin.o
  PMDINFO rte_eth_af_packet.o.pmd.c
  CC rte_eth_af_packet.o.pmd.o
  LD rte_eth_af_packet.o
  AR librte_pmd_af_packet.a
  INSTALL-LIB librte_pmd_af_packet.a
  CC scheduler_pkt_size_distr.o
  CC scheduler_failover.o
  CC ark_ethdev_tx.o
  CC scheduler_multicore.o
  PMDINFO avp_ethdev.o.pmd.c
  CC avp_ethdev.o.pmd.o
  LD avp_ethdev.o
  SYMLINK-FILE include/rte_avp_common.h
  SYMLINK-FILE include/rte_avp_fifo.h
  AR librte_pmd_avp.a
  INSTALL-LIB librte_pmd_avp.a
== Build drivers/net/cxgbe
  CC rte_eth_bond_args.o
  CC cxgbe_ethdev.o
  CC cxgbe_main.o
  CC ark_mpu.o
  CC ark_pktchkr.o
  CC rte_eth_bond_8023ad.o
  SYMLINK-FILE include/rte_cryptodev_scheduler_operations.h
  SYMLINK-FILE include/rte_cryptodev_scheduler.h
  AR librte_pmd_crypto_scheduler.a
  INSTALL-LIB librte_pmd_crypto_scheduler.a
  CC ark_pktdir.o
  PMDINFO rte_eth_bond_pmd.o.pmd.c
  CC rte_eth_bond_pmd.o.pmd.o
  LD rte_eth_bond_pmd.o
  CC ark_pktgen.o
  PMDINFO cxgbe_ethdev.o.pmd.c
  CC cxgbe_ethdev.o.pmd.o
  LD cxgbe_ethdev.o
  CC ark_rqp.o
  CC sge.o
  CC t4_hw.o
  CC ark_udm.o
  CC rte_eth_bond_alb.o
  SYMLINK-FILE include/rte_eth_bond.h
  SYMLINK-FILE include/rte_eth_bond_8023ad.h
== Build drivers/net/e1000
  AR librte_pmd_ark.a
  CC e1000_80003es2lan.o
  INSTALL-LIB librte_pmd_ark.a
== Build drivers/net/ena
== Build drivers/net/enic
  CC ena_ethdev.o
  CC enic_ethdev.o
  CC e1000_82540.o
  CC e1000_82541.o
  AR librte_pmd_bond.a
  INSTALL-LIB librte_pmd_bond.a
== Build drivers/net/failsafe
  PMDINFO enic_ethdev.o.pmd.c
  CC enic_ethdev.o.pmd.o
  CC e1000_82542.o
  LD enic_ethdev.o
  CC enic_main.o
== Build drivers/net/fm10k
  CC failsafe.o
  CC e1000_82543.o
  PMDINFO ena_ethdev.o.pmd.c
  CC ena_ethdev.o.pmd.o
  LD ena_ethdev.o
  CC fm10k_ethdev.o
  CC ena_com.o
  CC e1000_82571.o
  AR librte_pmd_cxgbe.a
  PMDINFO failsafe.o.pmd.c
  CC failsafe.o.pmd.o
  INSTALL-LIB librte_pmd_cxgbe.a
  LD failsafe.o
  CC enic_rxtx.o
  CC failsafe_args.o
  CC e1000_82575.o
  CC ena_eth_com.o
  CC failsafe_eal.o
== Build drivers/net/i40e
  AR librte_pmd_ena.a
  INSTALL-LIB librte_pmd_ena.a
== Build drivers/net/ixgbe
  CC i40e_adminq.o
  CC failsafe_ops.o
  CC enic_clsf.o
  CC ixgbe_common.o
  CC e1000_i210.o
  CC e1000_api.o
  CC enic_res.o
  CC i40e_common.o
  CC e1000_ich8lan.o
  CC failsafe_rxtx.o
  CC enic_flow.o
  CC failsafe_ether.o
  CC ixgbe_82598.o
  PMDINFO fm10k_ethdev.o.pmd.c
  CC fm10k_ethdev.o.pmd.o
  LD fm10k_ethdev.o
  CC fm10k_rxtx.o
  CC base/vnic_cq.o
  CC ixgbe_82599.o
  CC failsafe_flow.o
  CC base/vnic_wq.o
  CC e1000_mac.o
  AR librte_pmd_failsafe.a
  INSTALL-LIB librte_pmd_failsafe.a
  CC ixgbe_x540.o
  CC base/vnic_dev.o
== Build drivers/net/liquidio
  CC fm10k_pf.o
  CC i40e_diag.o
  CC e1000_manage.o
  CC lio_ethdev.o
  CC ixgbe_x550.o
  CC e1000_mbx.o
  CC i40e_hmc.o
  CC fm10k_tlv.o
  CC e1000_nvm.o
  CC base/vnic_intr.o
  CC fm10k_common.o
  CC base/vnic_rq.o
  PMDINFO lio_ethdev.o.pmd.c
  CC lio_ethdev.o.pmd.o
  LD lio_ethdev.o
  CC lio_rxtx.o
  CC i40e_lan_hmc.o
  CC e1000_osdep.o
  CC fm10k_mbx.o
  CC ixgbe_phy.o
  CC e1000_phy.o
  CC base/vnic_rss.o
  AR librte_pmd_enic.a
  INSTALL-LIB librte_pmd_enic.a
  CC i40e_nvm.o
== Build drivers/net/nfp
  CC fm10k_vf.o
  CC ixgbe_api.o
  CC nfp_net.o
  CC fm10k_api.o
  CC e1000_vf.o
  CC fm10k_rxtx_vec.o
  CC igb_ethdev.o
  CC ixgbe_vf.o
  CC i40e_dcb.o
  CC lio_23xx_vf.o
  CC ixgbe_hv_vf.o
  CC ixgbe_dcb.o
  CC lio_mbox.o
  CC i40e_ethdev.o
  CC ixgbe_dcb_82599.o
  AR librte_pmd_fm10k.a
  INSTALL-LIB librte_pmd_fm10k.a
== Build drivers/net/bnxt
  PMDINFO nfp_net.o.pmd.c
  CC nfp_net.o.pmd.o
  LD nfp_net.o
  AR librte_pmd_nfp.a
  INSTALL-LIB librte_pmd_nfp.a
  CC i40e_rxtx.o
  CC ixgbe_dcb_82598.o
  CC bnxt_cpr.o
  AR librte_pmd_lio.a
  INSTALL-LIB librte_pmd_lio.a
== Build drivers/net/null
  CC ixgbe_mbx.o
  CC rte_eth_null.o
  CC bnxt_ethdev.o
  CC ixgbe_rxtx.o
  PMDINFO igb_ethdev.o.pmd.c
  CC igb_ethdev.o.pmd.o
  LD igb_ethdev.o
  CC igb_rxtx.o
  PMDINFO rte_eth_null.o.pmd.c
  CC rte_eth_null.o.pmd.o
  LD rte_eth_null.o
  AR librte_pmd_null.a
  INSTALL-LIB librte_pmd_null.a
== Build drivers/net/pcap
  PMDINFO bnxt_ethdev.o.pmd.c
  CC bnxt_ethdev.o.pmd.o
  LD bnxt_ethdev.o
  CC bnxt_filter.o
  CC rte_eth_pcap.o
  CC bnxt_hwrm.o
  CC ixgbe_ethdev.o
  CC igb_pf.o
  PMDINFO rte_eth_pcap.o.pmd.c
  CC rte_eth_pcap.o.pmd.o
  LD rte_eth_pcap.o
  AR librte_pmd_pcap.a
  INSTALL-LIB librte_pmd_pcap.a
  CC igb_flow.o
  CC bnxt_ring.o
  CC bnxt_rxq.o
  CC bnxt_rxr.o
  PMDINFO i40e_ethdev.o.pmd.c
  CC i40e_ethdev.o.pmd.o
  LD i40e_ethdev.o
  CC em_ethdev.o
  CC i40e_rxtx_vec_sse.o
== Build drivers/net/qede
  CC bnxt_stats.o
  CC bnxt_txq.o
  CC ecore_dev.o
  CC em_rxtx.o
  CC bnxt_txr.o
  PMDINFO em_ethdev.o.pmd.c
  CC em_ethdev.o.pmd.o
  LD em_ethdev.o
  CC bnxt_vnic.o
  PMDINFO ixgbe_ethdev.o.pmd.c
  CC ixgbe_ethdev.o.pmd.o
  LD ixgbe_ethdev.o
  CC ixgbe_fdir.o
  CC i40e_ethdev_vf.o
== Build drivers/net/ring
  CC bnxt_irq.o
  CC rte_eth_ring.o
  CC rte_pmd_bnxt.o
  AR librte_pmd_e1000.a
  INSTALL-LIB librte_pmd_e1000.a
== Build drivers/net/sfc
  CC ixgbe_pf.o
  CC ecore_hw.o
  CC sfc_ethdev.o
  SYMLINK-FILE include/rte_pmd_bnxt.h
  AR librte_pmd_bnxt.a
  INSTALL-LIB librte_pmd_bnxt.a
  CC ecore_cxt.o
  PMDINFO rte_eth_ring.o.pmd.c
  CC rte_eth_ring.o.pmd.o
  LD rte_eth_ring.o
  SYMLINK-FILE include/rte_eth_ring.h
  AR librte_pmd_ring.a
  PMDINFO i40e_ethdev_vf.o.pmd.c
  CC i40e_ethdev_vf.o.pmd.o
  CC ixgbe_flow.o
  INSTALL-LIB librte_pmd_ring.a
== Build drivers/net/tap
  LD i40e_ethdev_vf.o
  CC i40e_pf.o
  CC sfc_kvargs.o
  CC rte_eth_tap.o
== Build drivers/net/thunderx
  PMDINFO sfc_ethdev.o.pmd.c
  CC sfc_ethdev.o.pmd.o
  LD sfc_ethdev.o
  CC sfc.o
  CC nicvf_rxtx.o
  CC ecore_l2.o
  CC i40e_fdir.o
  CC ixgbe_rxtx_vec_sse.o
  CC sfc_mcdi.o
  CC nicvf_hw.o
  CC ecore_sp_commands.o
  CC sfc_intr.o
  CC nicvf_mbox.o
  PMDINFO rte_eth_tap.o.pmd.c
  CC rte_eth_tap.o.pmd.o
  LD rte_eth_tap.o
  CC tap_flow.o
  CC i40e_flow.o
  CC nicvf_ethdev.o
  CC sfc_ev.o
  CC ecore_init_fw_funcs.o
  CC rte_pmd_ixgbe.o
  PMDINFO nicvf_ethdev.o.pmd.c
  CC nicvf_ethdev.o.pmd.o
  LD nicvf_ethdev.o
  CC tap_netlink.o
  CC nicvf_bsvf.o
  CC tap_tcmsgs.o
  CC sfc_port.o
  CC nicvf_svf.o
  AR librte_pmd_thunderx_nicvf.a
  CC ixgbe_tm.o
  INSTALL-LIB librte_pmd_thunderx_nicvf.a
== Build drivers/net/virtio
  CC ecore_spq.o
  AR librte_pmd_tap.a
  INSTALL-LIB librte_pmd_tap.a
  CC ecore_init_ops.o
  CC rte_pmd_i40e.o
  CC virtqueue.o
  CC sfc_rx.o
  CC virtio_pci.o
  SYMLINK-FILE include/rte_pmd_ixgbe.h
  AR librte_pmd_ixgbe.a
  INSTALL-LIB librte_pmd_ixgbe.a
== Build drivers/net/vmxnet3
  CC i40e_tm.o
  CC ecore_mcp.o
  CC vmxnet3_rxtx.o
  CC virtio_rxtx.o
  CC vmxnet3_ethdev.o
  CC sfc_tx.o
  SYMLINK-FILE include/rte_pmd_i40e.h
  AR librte_pmd_i40e.a
  INSTALL-LIB librte_pmd_i40e.a
== Build drivers/net/kni
  CC rte_eth_kni.o
  CC ecore_int.o
  PMDINFO vmxnet3_ethdev.o.pmd.c
  CC vmxnet3_ethdev.o.pmd.o
  LD vmxnet3_ethdev.o
  CC virtio_ethdev.o
  PMDINFO rte_eth_kni.o.pmd.c
  CC rte_eth_kni.o.pmd.o
  LD rte_eth_kni.o
  AR librte_pmd_kni.a
  INSTALL-LIB librte_pmd_kni.a
  CC ecore_dcbx.o
  CC sfc_tso.o
  AR librte_pmd_vmxnet3_uio.a
  INSTALL-LIB librte_pmd_vmxnet3_uio.a
== Build drivers/net/vhost
  CC sfc_filter.o
  CC rte_eth_vhost.o
  SYMLINK-FILE include/rte_eth_vhost.h
  CC bcm_osal.o
  CC virtio_rxtx_simple.o
  CC sfc_flow.o
  PMDINFO virtio_ethdev.o.pmd.c
  CC virtio_ethdev.o.pmd.o
  LD virtio_ethdev.o
  CC virtio_rxtx_simple_sse.o
  CC sfc_dp.o
  CC ecore_sriov.o
  CC virtio_user/vhost_user.o
  CC virtio_user/vhost_kernel.o
  PMDINFO rte_eth_vhost.o.pmd.c
  CC rte_eth_vhost.o.pmd.o
  LD rte_eth_vhost.o
  AR librte_pmd_vhost.a
  INSTALL-LIB librte_pmd_vhost.a
  CC virtio_user/vhost_kernel_tap.o
  CC virtio_user/virtio_user_dev.o
  CC virtio_user_ethdev.o
  CC ecore_vf.o
  CC sfc_ef10_rx.o
  CC qede_ethdev.o
  PMDINFO virtio_user_ethdev.o.pmd.c
  CC virtio_user_ethdev.o.pmd.o
  LD virtio_user_ethdev.o
  CC sfc_ef10_tx.o
  AR librte_pmd_virtio.a
  INSTALL-LIB librte_pmd_virtio.a
  CC qede_main.o
  CC qede_rxtx.o
  CC qede_fdir.o
  CC efx_bootcfg.o
  CC efx_crc32.o
  CC efx_ev.o
  PMDINFO qede_ethdev.o.pmd.c
  CC qede_ethdev.o.pmd.o
  LD qede_ethdev.o
  CC efx_filter.o
  CC efx_hash.o
  CC efx_intr.o
  CC efx_lic.o
  CC efx_mac.o
  CC efx_mcdi.o
  CC efx_mon.o
  CC efx_nic.o
  CC efx_nvram.o
  CC efx_phy.o
  CC efx_port.o
  CC efx_rx.o
  CC efx_sram.o
  CC efx_tx.o
  CC efx_vpd.o
  CC mcdi_mon.o
  CC siena_mac.o
  CC siena_mcdi.o
  AR librte_pmd_qede.a
  CC siena_nic.o
  CC siena_nvram.o
  INSTALL-LIB librte_pmd_qede.a
  CC siena_phy.o
  CC siena_sram.o
  CC ef10_ev.o
  CC siena_vpd.o
  CC ef10_filter.o
  CC ef10_intr.o
  CC ef10_mac.o
  CC ef10_mcdi.o
  CC ef10_nic.o
  CC ef10_nvram.o
  CC ef10_phy.o
  CC ef10_rx.o
  CC ef10_tx.o
  CC ef10_vpd.o
  CC hunt_nic.o
  CC medford_nic.o
  AR librte_pmd_sfc_efx.a
  INSTALL-LIB librte_pmd_sfc_efx.a
== Build app
== Build app/test-pmd
== Build app/proc_info
== Build app/pdump
== Build app/test-crypto-perf
== Build app/test-eventdev
  CC main.o
  CC main.o
  CC cperf_ops.o
  CC main.o
  CC evt_main.o
  CC testpmd.o
  CC evt_options.o
  CC cperf_options_parsing.o
  CC evt_test.o
  LD dpdk-procinfo
  CC cperf_test_vectors.o
  CC parser.o
  LD dpdk-pdump
  CC test_order_common.o
  CC parameters.o
  CC cperf_test_throughput.o
  CC cperf_test_latency.o
  CC test_order_queue.o
  CC test_order_atq.o
  CC cmdline.o
  CC cperf_test_verify.o
  CC cperf_test_vector_parsing.o
  CC test_perf_common.o
  CC test_perf_queue.o
  LD dpdk-test-crypto-perf
  CC cmdline_flow.o
  CC test_perf_atq.o
  LD dpdk-test-eventdev
  CC config.o
  INSTALL-APP dpdk-procinfo
  INSTALL-MAP dpdk-procinfo.map
  CC iofwd.o
  INSTALL-APP dpdk-pdump
  INSTALL-MAP dpdk-pdump.map
  CC macfwd.o
  CC macswap.o
  CC flowgen.o
  CC rxonly.o
  CC txonly.o
  CC csumonly.o
  CC icmpecho.o
  INSTALL-APP dpdk-test-crypto-perf
  INSTALL-MAP dpdk-test-crypto-perf.map
  INSTALL-APP dpdk-test-eventdev
  INSTALL-MAP dpdk-test-eventdev.map
  LD testpmd
  INSTALL-APP testpmd
  INSTALL-MAP testpmd.map
Build complete [x86_64-native-linuxapp-gcc]
make: Leaving directory '/home/vagrant/dev/netbricks/3rdparty/dpdk'
Building rust
Done with deps
make: Entering directory '/home/vagrant/dev/netbricks/native'
/home/vagrant/dev/netbricks/3rdparty/dpdk /home/vagrant/dev/netbricks/3rdparty/dpdk/build/include
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o init.o init.c
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o mempool.o mempool.c
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o ring.o ring.c
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o pmd.o pmd.c
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o ethpacket.o ethpacket.c
gcc -std=gnu99 -g3 -ggdb3 -O3 -Wall -Werror -m64 -march=native -Wno-unused-function -Wno-unused-but-set-variable -Wno-implicit-fallthrough -I/home/vagrant/dev/netbricks/3rdparty/dpdk/build/include -Iinclude/ -D_GNU_SOURCE -fPIC   -c -o utils.o utils.c
gcc -shared  init.o mempool.o ring.o pmd.o ethpacket.o utils.o -o libzcsi.so -L/home/vagrant/dev/netbricks/3rdparty/dpdk/build/lib -Wl,--whole-archive -ldpdk -Wl,--no-whole-archive -Wl,-rpath=/home/vagrant/dev/netbricks/3rdparty/dpdk/build/lib -lm -lpthread -ldl -lpcap -lnuma
make: Leaving directory '/home/vagrant/dev/netbricks/native'
make: Entering directory '/home/vagrant/dev/netbricks/native'
mkdir -p /home/vagrant/dev/netbricks/target/native
cp libzcsi.so /home/vagrant/dev/netbricks/target/native
make: Leaving directory '/home/vagrant/dev/netbricks/native'
SCTP library found
~/dev/netbricks/framework ~/dev/netbricks
    Updating crates.io index
    Updating git repository `https://github.com/netsys/rust-sctp`
    Updating git repository `https://github.com/jethrosun/rust-headless-chrome`
    Updating git repository `https://github.com/jethrosun/http`
   Compiling e2d2 v0.2.0 (/home/vagrant/dev/netbricks/framework)
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 8.85s
~/dev/netbricks
~/dev/netbricks/test/lpm ~/dev/netbricks
   Compiling e2d2 v0.2.0 (/home/vagrant/dev/netbricks/framework)
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling zcsi-lpm v0.1.0 (/home/vagrant/dev/netbricks/test/lpm)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/lpm/src/main.rs:85:29
   |
85 |             let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                             ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/lpm/src/main.rs:92:27
   |
92 |                 let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                           ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 40.40s
~/dev/netbricks
~/dev/netbricks/test/nat ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling zcsi-nat v0.1.0 (/home/vagrant/dev/netbricks/test/nat)
warning: unused import: `Duration`
  --> test/nat/src/nf.rs:12:17
   |
12 | use std::time::{Duration, Instant};
   |                 ^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/nat/src/main.rs:68:29
   |
68 |             let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                             ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/nat/src/main.rs:74:27
   |
74 |                 let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                           ^^^^^^^^^^^^^^^^^^^^^

warning: field is never read: `flow`
  --> test/nat/src/nf.rs:19:5
   |
19 |     pub flow: Flow,
   |     ^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: field is never read: `time`
  --> test/nat/src/nf.rs:20:5
   |
20 |     pub time: u64,
   |     ^^^^^^^^^^^^^

warning: field is never read: `used`
  --> test/nat/src/nf.rs:21:5
   |
21 |     pub used: bool,
   |     ^^^^^^^^^^^^^^

warning: 6 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 32.48s
~/dev/netbricks
~/dev/netbricks/test/acl-fw ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling zcsi-aclfw v0.1.0 (/home/vagrant/dev/netbricks/test/acl-fw)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/acl-fw/src/main.rs:79:21
   |
79 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/acl-fw/src/main.rs:86:19
   |
86 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 32.15s
~/dev/netbricks
~/dev/netbricks/test/maglev ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling zcsi-maglev v0.1.0 (/home/vagrant/dev/netbricks/test/maglev)
warning: unused import: `Duration`
  --> test/maglev/src/nf.rs:11:17
   |
11 | use std::time::{Duration, Instant};
   |                 ^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/maglev/src/main.rs:70:29
   |
70 |             let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                             ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/maglev/src/main.rs:77:27
   |
77 |                 let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                           ^^^^^^^^^^^^^^^^^^^^^

warning: 3 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 44.66s
~/dev/netbricks
~/dev/netbricks/test/app-tlsv_t ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling tlsv v0.2.0 (/home/vagrant/dev/netbricks/pvnf/tlsv)
warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

   Compiling pvn-tlsv-transform-app v0.2.0 (/home/vagrant/dev/netbricks/test/app-tlsv_t)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-tlsv_t/src/main.rs:71:21
   |
71 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-tlsv_t/src/main.rs:78:19
   |
78 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 47.31s
~/dev/netbricks
~/dev/netbricks/test/app-rdr_t ~/dev/netbricks
   Compiling e2d2 v0.2.0 (/home/vagrant/dev/netbricks/framework)
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

   Compiling rdr v0.2.0 (/home/vagrant/dev/netbricks/pvnf/rdr)
warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

warning: 3 warnings emitted

   Compiling pvn-rdr-transform-app v0.2.0 (/home/vagrant/dev/netbricks/test/app-rdr_t)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-rdr_t/src/main.rs:76:21
   |
76 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-rdr_t/src/main.rs:83:19
   |
83 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 1m 18s
~/dev/netbricks
~/dev/netbricks/test/app-p2p_t ~/dev/netbricks
   Compiling e2d2 v0.2.0 (/home/vagrant/dev/netbricks/framework)
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

   Compiling p2p v0.2.0 (/home/vagrant/dev/netbricks/pvnf/p2p)
warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

warning: 3 warnings emitted

   Compiling pvn-p2p-transform-app v0.2.0 (/home/vagrant/dev/netbricks/test/app-p2p_t)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-p2p_t/src/main.rs:70:29
   |
70 |             let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                             ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-p2p_t/src/main.rs:80:27
   |
80 |                 let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                           ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 09s
~/dev/netbricks
~/dev/netbricks/test/app-xcdr_t ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling xcdr v0.1.0 (/home/vagrant/dev/netbricks/pvnf/xcdr)
   Compiling pvn-transcoder-transform-app v0.1.0 (/home/vagrant/dev/netbricks/test/app-xcdr_t)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-xcdr_t/src/main.rs:80:21
   |
80 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/app-xcdr_t/src/main.rs:87:19
   |
87 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: 2 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 55.51s
~/dev/netbricks
~/dev/netbricks/pvnf/tlsv ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 0.15s
~/dev/netbricks
~/dev/netbricks/pvnf/rdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

    Finished release [optimized + debuginfo] target(s) in 0.24s
~/dev/netbricks
~/dev/netbricks/pvnf/p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 0.32s
~/dev/netbricks
~/dev/netbricks/pvnf/xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 0.11s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-rdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling tlsv v0.2.0 (/home/vagrant/dev/netbricks/pvnf/tlsv)
warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

   Compiling pvn-tlsv-rdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-rdr)
warning: unused import: `e2d2::allocators::CacheAligned`
  --> test/co-tlsv-rdr/src/main.rs:11:5
   |
11 | use e2d2::allocators::CacheAligned;
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused import: `merge`
 --> test/co-tlsv-rdr/src/nf.rs:2:23
  |
2 | use e2d2::operators::{merge, Batch, CompositionBatch};
  |                       ^^^^^

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr/src/main.rs:71:21
   |
71 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr/src/main.rs:78:19
   |
78 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `pivot`
  --> test/co-tlsv-rdr/src/nf.rs:64:13
   |
64 |     let mut pivot = 1_usize;
   |             ^^^^^ help: if this is intentional, prefix it with an underscore: `_pivot`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr/src/nf.rs:64:9
   |
64 |     let mut pivot = 1_usize;
   |         ----^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: 6 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 1m 34s
~/dev/netbricks
~/dev/netbricks/test/co-rdr-p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling rdr v0.2.0 (/home/vagrant/dev/netbricks/pvnf/rdr)
warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

   Compiling pvn-rdr-p2p-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-rdr-p2p)
warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-p2p/src/main.rs:75:21
   |
75 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-p2p/src/main.rs:82:19
   |
82 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `rdr_match_port`
   --> test/co-rdr-p2p/src/nf.rs:114:21
    |
114 |                 let rdr_match_port = 443_u16;
    |                     ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_rdr_match_port`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `pkt`
   --> test/co-rdr-p2p/src/nf.rs:173:30
    |
173 |         .transform(box move |pkt| {
    |                              ^^^ help: if this is intentional, prefix it with an underscore: `_pkt`

warning: variable does not need to be mutable
   --> test/co-rdr-p2p/src/nf.rs:251:29
    |
251 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 43s
~/dev/netbricks
~/dev/netbricks/test/co-rdr-xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling rdr v0.2.0 (/home/vagrant/dev/netbricks/pvnf/rdr)
   Compiling xcdr v0.1.0 (/home/vagrant/dev/netbricks/pvnf/xcdr)
warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

   Compiling pvn-rdr-xcdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-rdr-xcdr)
warning: unused import: `Job`
 --> test/co-rdr-xcdr/src/nf.rs:7:15
  |
7 | use faktory::{Job, Producer};
  |               ^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-xcdr/src/main.rs:75:21
   |
75 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-xcdr/src/main.rs:82:19
   |
82 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `pkt`
   --> test/co-rdr-xcdr/src/nf.rs:202:30
    |
202 |         .transform(box move |pkt| {
    |                              ^^^ help: if this is intentional, prefix it with an underscore: `_pkt`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `now`
  --> test/co-rdr-xcdr/src/nf.rs:44:9
   |
44 |     let now = Instant::now();
   |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `start`
  --> test/co-rdr-xcdr/src/nf.rs:95:13
   |
95 |     let mut start = Instant::now();
   |             ^^^^^ help: if this is intentional, prefix it with an underscore: `_start`

warning: variable does not need to be mutable
  --> test/co-rdr-xcdr/src/nf.rs:95:9
   |
95 |     let mut start = Instant::now();
   |         ----^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: 7 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 1m 30s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling tlsv v0.2.0 (/home/vagrant/dev/netbricks/pvnf/tlsv)
warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

   Compiling pvn-tlsv-p2p-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-p2p)
warning: unused import: `e2d2::pvn::rdr::*`
 --> test/co-tlsv-p2p/src/nf.rs:5:5
  |
5 | use e2d2::pvn::rdr::*;
  |     ^^^^^^^^^^^^^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-p2p/src/main.rs:74:21
   |
74 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-p2p/src/main.rs:81:19
   |
81 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `metric_exec`
  --> test/co-tlsv-p2p/src/nf.rs:48:13
   |
48 |     let mut metric_exec = true;
   |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
   --> test/co-tlsv-p2p/src/nf.rs:324:29
    |
324 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
  --> test/co-tlsv-p2p/src/nf.rs:48:9
   |
48 |     let mut metric_exec = true;
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 6 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 04s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling tlsv v0.2.0 (/home/vagrant/dev/netbricks/pvnf/tlsv)
warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

   Compiling pvn-tlsv-xcdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-xcdr)
warning: unused import: `Job`
 --> test/co-tlsv-xcdr/src/nf.rs:7:15
  |
7 | use faktory::{Job, Producer};
  |               ^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-xcdr/src/main.rs:72:21
   |
72 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-xcdr/src/main.rs:79:19
   |
79 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `match_ip`
   --> test/co-tlsv-xcdr/src/nf.rs:116:21
    |
116 |                 let match_ip = 180_907_852_u32; // 10.200.111.76
    |                     ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_match_ip`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `now`
  --> test/co-tlsv-xcdr/src/nf.rs:54:9
   |
54 |     let now = Instant::now();
   |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `workload_exec`
  --> test/co-tlsv-xcdr/src/nf.rs:57:13
   |
57 |     let mut workload_exec = true;
   |             ^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload_exec`

warning: unused variable: `metric_exec`
  --> test/co-tlsv-xcdr/src/nf.rs:63:13
   |
63 |     let mut metric_exec = true;
   |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `start`
  --> test/co-tlsv-xcdr/src/nf.rs:82:13
   |
82 |     let mut start = Instant::now();
   |             ^^^^^ help: if this is intentional, prefix it with an underscore: `_start`

warning: variable does not need to be mutable
  --> test/co-tlsv-xcdr/src/nf.rs:57:9
   |
57 |     let mut workload_exec = true;
   |         ----^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
  --> test/co-tlsv-xcdr/src/nf.rs:63:9
   |
63 |     let mut metric_exec = true;
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-xcdr/src/nf.rs:82:9
   |
82 |     let mut start = Instant::now();
   |         ----^^^^^
   |         |
   |         help: remove this `mut`

warning: 11 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 59.49s
~/dev/netbricks
~/dev/netbricks/test/co-xcdr-p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling xcdr v0.1.0 (/home/vagrant/dev/netbricks/pvnf/xcdr)
   Compiling p2p v0.2.0 (/home/vagrant/dev/netbricks/pvnf/p2p)
warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

   Compiling pvn-xcdr-p2p-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-xcdr-p2p)
warning: unused import: `TcpHeader`
 --> test/co-xcdr-p2p/src/nf.rs:1:54
  |
1 | use e2d2::headers::{IpHeader, MacHeader, NullHeader, TcpHeader};
  |                                                      ^^^^^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused import: `Job`
 --> test/co-xcdr-p2p/src/nf.rs:7:15
  |
7 | use faktory::{Job, Producer};
  |               ^^^

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-xcdr-p2p/src/main.rs:74:21
   |
74 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-xcdr-p2p/src/main.rs:81:19
   |
81 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `pkt`
   --> test/co-xcdr-p2p/src/nf.rs:186:30
    |
186 |         .transform(box move |pkt| {
    |                              ^^^ help: if this is intentional, prefix it with an underscore: `_pkt`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `now`
  --> test/co-xcdr-p2p/src/nf.rs:39:9
   |
39 |     let now = Instant::now();
   |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `metric_exec`
  --> test/co-xcdr-p2p/src/nf.rs:54:13
   |
54 |     let mut metric_exec = true;
   |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: variable does not need to be mutable
   --> test/co-xcdr-p2p/src/nf.rs:259:29
    |
259 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
  --> test/co-xcdr-p2p/src/nf.rs:54:9
   |
54 |     let mut metric_exec = true;
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 9 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 07s
~/dev/netbricks
~/dev/netbricks/test/co-rdr-xcdr-p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

   Compiling rdr v0.2.0 (/home/vagrant/dev/netbricks/pvnf/rdr)
warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

   Compiling pvn-rdr-xcdr-p2p-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-rdr-xcdr-p2p)
warning: unused import: `Job`
 --> test/co-rdr-xcdr-p2p/src/nf.rs:8:15
  |
8 | use faktory::{Job, Producer};
  |               ^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unnecessary parentheses around function argument
  --> test/co-rdr-xcdr-p2p/src/nf.rs:34:40
   |
34 |     let latencyv = Arc::new(Mutex::new((Vec::<u128>::new())));
   |                                        ^^^^^^^^^^^^^^^^^^^^ help: remove these parentheses
   |
   = note: `#[warn(unused_parens)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-xcdr-p2p/src/main.rs:75:21
   |
75 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-rdr-xcdr-p2p/src/main.rs:82:19
   |
82 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `w`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:114:25
    |
114 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `end`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:115:21
    |
115 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `end`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:206:25
    |
206 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:262:25
    |
262 |                 let mut w = t2_3.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:263:21
    |
263 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `pkt`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:217:30
    |
217 |         .transform(box move |pkt| {
    |                              ^^^ help: if this is intentional, prefix it with an underscore: `_pkt`

warning: unused variable: `w`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:302:25
    |
302 |                 let mut w = t2_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:303:21
    |
303 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:366:25
    |
366 |                 let mut w = t2_4.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-rdr-xcdr-p2p/src/nf.rs:367:21
    |
367 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `latv_1`
  --> test/co-rdr-xcdr-p2p/src/nf.rs:35:9
   |
35 |     let latv_1 = Arc::clone(&latencyv);
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_latv_1`

warning: unused variable: `now`
  --> test/co-rdr-xcdr-p2p/src/nf.rs:54:9
   |
54 |     let now = Instant::now();
   |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: variable does not need to be mutable
   --> test/co-rdr-xcdr-p2p/src/nf.rs:114:21
    |
114 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> test/co-rdr-xcdr-p2p/src/nf.rs:262:21
    |
262 |                 let mut w = t2_3.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-rdr-xcdr-p2p/src/nf.rs:302:21
    |
302 |                 let mut w = t2_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-rdr-xcdr-p2p/src/nf.rs:342:29
    |
342 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-rdr-xcdr-p2p/src/nf.rs:366:21
    |
366 |                 let mut w = t2_4.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-rdr-xcdr-p2p/src/nf.rs:67:9
   |
67 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |         ----^^^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 22 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 56s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-rdr-p2p ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

   Compiling pvn-tlsv-rdr-p2p-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-rdr-p2p)
warning: unused imports: `ClientHello`, `ClientKeyExchange`, `ServerHello`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:11:59
   |
11 | use rustls::internal::msgs::handshake::HandshakePayload::{ClientHello, ClientKeyExchange, ServerHello};
   |                                                           ^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused import: `tlsv::utils::*`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:15:5
   |
15 | use tlsv::utils::*;
   |     ^^^^^^^^^^^^^^

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-p2p/src/main.rs:73:21
   |
73 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-p2p/src/main.rs:80:19
   |
80 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:106:25
    |
106 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:107:21
    |
107 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `rdr_match_port`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:128:21
    |
128 |                 let rdr_match_port = 443 as u16;
    |                     ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_rdr_match_port`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:151:25
    |
151 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:184:25
    |
184 |                 let mut w = t2_3.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:185:21
    |
185 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `p`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:161:30
    |
161 |         .transform(box move |p| {
    |                              ^ help: if this is intentional, prefix it with an underscore: `_p`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:260:25
    |
260 |                 let mut w = t2_4.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p/src/nf.rs:261:21
    |
261 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `payload_cache`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:24:13
   |
24 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_payload_cache`

warning: unused variable: `tmp_payload_cache`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:26:13
   |
26 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_payload_cache`

warning: unused variable: `seqnum_map`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:28:13
   |
28 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_seqnum_map`

warning: unused variable: `tmp_seqnum_map`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:30:13
   |
30 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_seqnum_map`

warning: unused variable: `unsafe_connection`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:32:13
   |
32 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_unsafe_connection`

warning: unused variable: `name_cache`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:34:13
   |
34 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_name_cache`

warning: unused variable: `cert_count`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:36:13
   |
36 |     let mut cert_count = 0;
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_cert_count`

warning: unused variable: `stop_ts_not_matched`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:59:13
   |
59 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |             ^^^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_not_matched`

warning: unused variable: `t1_2`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:63:9
   |
63 |     let t1_2 = Arc::clone(&start_ts);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:64:9
   |
64 |     let t2_1 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
  --> test/co-tlsv-rdr-p2p/src/nf.rs:65:9
   |
65 |     let t2_2 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p/src/nf.rs:106:21
    |
106 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p/src/nf.rs:184:21
    |
184 |                 let mut w = t2_3.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p/src/nf.rs:260:21
    |
260 |                 let mut w = t2_4.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:24:9
   |
24 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:26:9
   |
26 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:28:9
   |
28 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:30:9
   |
30 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:32:9
   |
32 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:34:9
   |
34 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:36:9
   |
36 |     let mut cert_count = 0;
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:55:9
   |
55 |     let mut latency_exec = true;
   |         ----^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p/src/nf.rs:59:9
   |
59 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |         ----^^^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 36 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 3m 01s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-p2p-xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

   Compiling pvn-tlsv-p2p-xcdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-p2p-xcdr)
warning: unused import: `e2d2::pvn::rdr::*`
 --> test/co-tlsv-p2p-xcdr/src/nf.rs:5:5
  |
5 | use e2d2::pvn::rdr::*;
  |     ^^^^^^^^^^^^^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused import: `Job`
 --> test/co-tlsv-p2p-xcdr/src/nf.rs:9:15
  |
9 | use faktory::{Job, Producer};
  |               ^^^

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-p2p-xcdr/src/main.rs:73:21
   |
73 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-p2p-xcdr/src/main.rs:80:19
   |
80 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `w`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:102:25
    |
102 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `end`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:103:21
    |
103 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `rdr_match_port`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:124:21
    |
124 |                 let rdr_match_port = 443 as u16;
    |                     ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_rdr_match_port`

warning: unused variable: `end`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:189:25
    |
189 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:320:25
    |
320 |                 let mut w = t2_3.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:321:21
    |
321 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:384:25
    |
384 |                 let mut w = t2_4.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:385:21
    |
385 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:424:25
    |
424 |                 let mut w = t2_5.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:425:21
    |
425 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `latv_1`
  --> test/co-tlsv-p2p-xcdr/src/nf.rs:54:9
   |
54 |     let latv_1 = Arc::clone(&latencyv);
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_latv_1`

warning: unused variable: `metric_exec`
  --> test/co-tlsv-p2p-xcdr/src/nf.rs:73:13
   |
73 |     let mut metric_exec = true;
   |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `t2_1`
  --> test/co-tlsv-p2p-xcdr/src/nf.rs:83:9
   |
83 |     let t2_1 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: variable does not need to be mutable
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:102:21
    |
102 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:320:21
    |
320 |                 let mut w = t2_3.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:384:21
    |
384 |                 let mut w = t2_4.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-p2p-xcdr/src/nf.rs:424:21
    |
424 |                 let mut w = t2_5.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-p2p-xcdr/src/nf.rs:73:9
   |
73 |     let mut metric_exec = true;
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-p2p-xcdr/src/nf.rs:78:9
   |
78 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |         ----^^^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 23 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 18s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-rdr-xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

   Compiling pvn-tlsv-rdr-xcdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-rdr-xcdr)
warning: unused import: `Job`
 --> test/co-tlsv-rdr-xcdr/src/nf.rs:8:15
  |
8 | use faktory::{Job, Producer};
  |               ^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused imports: `ClientHello`, `ClientKeyExchange`, `ServerHello`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:11:59
   |
11 | use rustls::internal::msgs::handshake::HandshakePayload::{ClientHello, ClientKeyExchange, ServerHello};
   |                                                           ^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^

warning: unused import: `std::cmp::Ordering`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:12:5
   |
12 | use std::cmp::Ordering;
   |     ^^^^^^^^^^^^^^^^^^

warning: unused import: `tlsv::utils::*`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:16:5
   |
16 | use tlsv::utils::*;
   |     ^^^^^^^^^^^^^^

warning: unnecessary parentheses around function argument
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:51:40
   |
51 |     let latencyv = Arc::new(Mutex::new((Vec::<u128>::new())));
   |                                        ^^^^^^^^^^^^^^^^^^^^ help: remove these parentheses
   |
   = note: `#[warn(unused_parens)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-xcdr/src/main.rs:75:21
   |
75 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-xcdr/src/main.rs:82:19
   |
82 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `w`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:124:25
    |
124 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `end`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:125:21
    |
125 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:182:25
    |
182 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:215:25
    |
215 |                 let mut w = t2_3.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:216:21
    |
216 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `p`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:192:30
    |
192 |         .transform(box move |p| {
    |                              ^ help: if this is intentional, prefix it with an underscore: `_p`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:268:25
    |
268 |                 let mut w = t2_4.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:269:21
    |
269 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `payload_cache`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:25:13
   |
25 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_payload_cache`

warning: unused variable: `tmp_payload_cache`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:27:13
   |
27 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_payload_cache`

warning: unused variable: `seqnum_map`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:29:13
   |
29 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_seqnum_map`

warning: unused variable: `tmp_seqnum_map`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:31:13
   |
31 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_seqnum_map`

warning: unused variable: `unsafe_connection`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:33:13
   |
33 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_unsafe_connection`

warning: unused variable: `name_cache`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:35:13
   |
35 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_name_cache`

warning: unused variable: `cert_count`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:37:13
   |
37 |     let mut cert_count = 0;
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_cert_count`

warning: unused variable: `latv_1`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:52:9
   |
52 |     let latv_1 = Arc::clone(&latencyv);
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_latv_1`

warning: unused variable: `now`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:64:9
   |
64 |     let now = Instant::now();
   |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `stop_ts_not_matched`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:77:13
   |
77 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |             ^^^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_not_matched`

warning: unused variable: `t1_2`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:81:9
   |
81 |     let t1_2 = Arc::clone(&start_ts);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:82:9
   |
82 |     let t2_1 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:83:9
   |
83 |     let t2_2 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `start`
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:116:13
    |
116 |     let mut start = Instant::now();
    |             ^^^^^ help: if this is intentional, prefix it with an underscore: `_start`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:124:21
    |
124 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:215:21
    |
215 |                 let mut w = t2_3.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:268:21
    |
268 |                 let mut w = t2_4.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:25:9
   |
25 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:27:9
   |
27 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:29:9
   |
29 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:31:9
   |
31 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:33:9
   |
33 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:35:9
   |
35 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:37:9
   |
37 |     let mut cert_count = 0;
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-xcdr/src/nf.rs:77:9
   |
77 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |         ----^^^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-xcdr/src/nf.rs:116:9
    |
116 |     let mut start = Instant::now();
    |         ----^^^^^
    |         |
    |         help: remove this `mut`

warning: 41 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 1m 38s
~/dev/netbricks
~/dev/netbricks/test/co-tlsv-rdr-p2p-xcdr ~/dev/netbricks
warning: unused variable: `p2p_ext_map`
  --> framework/src/pvn/p2p.rs:93:14
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |              ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_p2p_ext_map`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: variable does not need to be mutable
  --> framework/src/pvn/p2p.rs:93:10
   |
93 |     let (mut p2p_ext_map, mut p2p_controlled_map, mut p2p_general_map) = construct_p2p_job().unwrap();
   |          ----^^^^^^^^^^^
   |          |
   |          help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: field is never read: `last_run`
  --> framework/src/scheduler/standalone_scheduler.rs:13:5
   |
13 |     pub last_run: u64,
   |     ^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(dead_code)]` on by default

warning: 3 warnings emitted

warning: unused `#[macro_use]` import
  --> pvnf/tlsv/src/lib.rs:12:1
   |
12 | #[macro_use]
   | ^^^^^^^^^^^^
   |
   = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `total_time1`
   --> pvnf/tlsv/src/lib.rs:159:29
    |
159 |                         let total_time1 = Duration::new(0, 0);
    |                             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_total_time1`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `w`
   --> pvnf/tlsv/src/lib.rs:510:25
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> pvnf/tlsv/src/lib.rs:511:21
    |
511 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `param`
   --> pvnf/tlsv/src/lib.rs:342:9
    |
342 |     let param = read_setup_param("/home/jethros/setup".to_string()).unwrap();
    |         ^^^^^ help: if this is intentional, prefix it with an underscore: `_param`

warning: unused variable: `metric_exec`
   --> pvnf/tlsv/src/lib.rs:343:13
    |
343 |     let mut metric_exec = true;
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_metric_exec`

warning: unused variable: `stop_ts_tcp`
   --> pvnf/tlsv/src/lib.rs:377:13
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |             ^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_tcp`

warning: unused variable: `t1_2`
   --> pvnf/tlsv/src/lib.rs:380:9
    |
380 |     let t1_2 = Arc::clone(&start_ts_1);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_1`
   --> pvnf/tlsv/src/lib.rs:381:9
    |
381 |     let t2_1 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_1`

warning: unused variable: `t2_2`
   --> pvnf/tlsv/src/lib.rs:382:9
    |
382 |     let t2_2 = Arc::clone(&stop_ts_non_tcp);
    |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `now`
   --> pvnf/tlsv/src/lib.rs:384:9
    |
384 |     let now = Instant::now();
    |         ^^^ help: if this is intentional, prefix it with an underscore: `_now`

warning: unused variable: `e`
  --> pvnf/tlsv/src/utils.rs:73:13
   |
73 |         Err(e) => false,
   |             ^ help: if this is intentional, prefix it with an underscore: `_e`

warning: variable does not need to be mutable
  --> pvnf/tlsv/src/lib.rs:99:9
   |
99 |     let mut stop_ts_tcp = Arc::new(Mutex::new(Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON)));
   |         ----^^^^^^^^^^^
   |         |
   |         help: remove this `mut`
   |
   = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:510:21
    |
510 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:343:9
    |
343 |     let mut metric_exec = true;
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: variable does not need to be mutable
   --> pvnf/tlsv/src/lib.rs:377:9
    |
377 |     let mut stop_ts_tcp: Vec<Instant> = Vec::with_capacity(TOTAL_MEASURED_PKT + EPSILON);
    |         ----^^^^^^^^^^^
    |         |
    |         help: remove this `mut`

warning: 16 warnings emitted

warning: unused variable: `ConnectionClosed`
  --> pvnf/rdr/src/utils.rs:86:21
   |
86 |                     ConnectionClosed => {
   |                     ^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_ConnectionClosed`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: 1 warning emitted

warning: unused imports: `Write`, `self`
 --> pvnf/p2p/src/utils.rs:7:15
  |
7 | use std::io::{self, Write};
  |               ^^^^  ^^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused variable: `output`
  --> pvnf/p2p/src/utils.rs:88:9
   |
88 |     let output = Command::new(&argv[0])
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`
   |
   = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `workload`
  --> pvnf/p2p/src/utils.rs:82:28
   |
82 | pub fn bt_run_torrents_bak(workload: &str, setup: usize) -> Result<()> {
   |                            ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_workload`

warning: unused variable: `output`
   --> pvnf/p2p/src/utils.rs:111:9
    |
111 |     let output = Command::new(&argv[0])
    |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_output`

warning: variable does not need to be mutable
   --> pvnf/p2p/src/lib.rs:202:29
    |
202 |                         let mut rt = Runtime::new().unwrap();
    |                             ----^^
    |                             |
    |                             help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: 5 warnings emitted

   Compiling pvn-tlsv-p2p-rdr-xcdr-coexist-app v0.2.0 (/home/vagrant/dev/netbricks/test/co-tlsv-rdr-p2p-xcdr)
warning: unused import: `Job`
 --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:9:15
  |
9 | use faktory::{Job, Producer};
  |               ^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: unused imports: `ClientHello`, `ClientKeyExchange`, `ServerHello`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:13:59
   |
13 | use rustls::internal::msgs::handshake::HandshakePayload::{ClientHello, ClientKeyExchange, ServerHello};
   |                                                           ^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^  ^^^^^^^^^^^

warning: unused import: `tlsv::utils::*`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:17:5
   |
17 | use tlsv::utils::*;
   |     ^^^^^^^^^^^^^^

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-p2p-xcdr/src/main.rs:73:21
   |
73 |     let mut start = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                     ^^^^^^^^^^^^^^^^^^^^^
   |
   = note: `#[warn(deprecated)]` on by default

warning: use of deprecated function `time::precise_time_ns`: Use `OffsetDateTime::now() - OffsetDateTime::unix_epoch()` to get a `Duration` since a known epoch.
  --> test/co-tlsv-rdr-p2p-xcdr/src/main.rs:80:19
   |
80 |         let now = time::precise_time_ns() as f64 / CONVERSION_FACTOR;
   |                   ^^^^^^^^^^^^^^^^^^^^^

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:133:25
    |
133 |                 let mut w = t1_1.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`
    |
    = note: `#[warn(unused_variables)]` on by default

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:134:21
    |
134 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `rdr_match_port`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:155:21
    |
155 |                 let rdr_match_port = 443 as u16;
    |                     ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_rdr_match_port`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:193:25
    |
193 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:226:29
    |
226 |                     let mut w = t2_1.lock().unwrap();
    |                             ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:227:25
    |
227 |                     let end = Instant::now();
    |                         ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `p`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:203:30
    |
203 |         .transform(box move |p| {
    |                              ^ help: if this is intentional, prefix it with an underscore: `_p`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:303:25
    |
303 |                 let mut w = t2_3.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:304:21
    |
304 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `w`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:343:25
    |
343 |                 let mut w = t2_4.lock().unwrap();
    |                         ^ help: if this is intentional, prefix it with an underscore: `_w`

warning: unused variable: `end`
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:344:21
    |
344 |                 let end = Instant::now();
    |                     ^^^ help: if this is intentional, prefix it with an underscore: `_end`

warning: unused variable: `payload_cache`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:27:13
   |
27 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_payload_cache`

warning: unused variable: `tmp_payload_cache`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:29:13
   |
29 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_payload_cache`

warning: unused variable: `seqnum_map`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:31:13
   |
31 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_seqnum_map`

warning: unused variable: `tmp_seqnum_map`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:33:13
   |
33 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |             ^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_tmp_seqnum_map`

warning: unused variable: `unsafe_connection`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:35:13
   |
35 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |             ^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_unsafe_connection`

warning: unused variable: `name_cache`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:37:13
   |
37 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_name_cache`

warning: unused variable: `cert_count`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:39:13
   |
39 |     let mut cert_count = 0;
   |             ^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_cert_count`

warning: unused variable: `latv_1`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:61:9
   |
61 |     let latv_1 = Arc::clone(&latencyv);
   |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_latv_1`

warning: unused variable: `stop_ts_not_matched`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:85:13
   |
85 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |             ^^^^^^^^^^^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_stop_ts_not_matched`

warning: unused variable: `t1_2`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:89:9
   |
89 |     let t1_2 = Arc::clone(&start_ts);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t1_2`

warning: unused variable: `t2_2`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:91:9
   |
91 |     let t2_2 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_2`

warning: unused variable: `t2_5`
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:94:9
   |
94 |     let t2_5 = Arc::clone(&stop_ts_matched);
   |         ^^^^ help: if this is intentional, prefix it with an underscore: `_t2_5`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:133:21
    |
133 |                 let mut w = t1_1.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` on by default

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:226:25
    |
226 |                     let mut w = t2_1.lock().unwrap();
    |                         ----^
    |                         |
    |                         help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:303:21
    |
303 |                 let mut w = t2_3.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
   --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:343:21
    |
343 |                 let mut w = t2_4.lock().unwrap();
    |                     ----^
    |                     |
    |                     help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:27:9
   |
27 |     let mut payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:29:9
   |
29 |     let mut tmp_payload_cache = HashMap::<Flow, Vec<u8>>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:31:9
   |
31 |     let mut seqnum_map = HashMap::<Flow, u32>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:33:9
   |
33 |     let mut tmp_seqnum_map = HashMap::<Flow, (u32, u32)>::with_hasher(Default::default());
   |         ----^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:35:9
   |
35 |     let mut unsafe_connection: HashSet<Flow> = HashSet::new();
   |         ----^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:37:9
   |
37 |     let mut name_cache = HashMap::<Flow, webpki::DNSName>::with_hasher(Default::default());
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:39:9
   |
39 |     let mut cert_count = 0;
   |         ----^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: variable does not need to be mutable
  --> test/co-tlsv-rdr-p2p-xcdr/src/nf.rs:85:9
   |
85 |     let mut stop_ts_not_matched: HashMap<usize, Instant> = HashMap::with_capacity(EPSILON);
   |         ----^^^^^^^^^^^^^^^^^^^
   |         |
   |         help: remove this `mut`

warning: 40 warnings emitted

    Finished release [optimized + debuginfo] target(s) in 2m 54s
~/dev/netbricks
vagrant@ubuntu-bionic ~/dev/netbricks:expr>
