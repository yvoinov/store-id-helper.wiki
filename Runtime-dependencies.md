Solaris x86/64
==============
```
# ldd -d ./store-id-helper
        libstdc++.so.6 =>        /opt/csw/lib/64/libstdc++.so.6
        libm.so.2 =>     /lib/64/libm.so.2
        librt.so.1 =>    /lib/64/librt.so.1
        libgcc_s.so.1 =>         /opt/csw/lib/64/libgcc_s.so.1
        libpthread.so.1 =>       /lib/64/libpthread.so.1
        libc.so.1 =>     /lib/64/libc.so.1
        libaio.so.1 =>   /lib/64/libaio.so.1
        libmd.so.1 =>    /lib/64/libmd.so.1
```
Solaris SPARCv9
===============
```
# ldd -d ./store-id-helper
        libstdc++.so.6 =>        /opt/csw/lib/64/libstdc++.so.6
        libm.so.2 =>     /lib/64/libm.so.2
        librt.so.1 =>    /lib/64/librt.so.1
        libgcc_s.so.1 =>         /opt/csw/lib/64/libgcc_s.so.1
        libpthread.so.1 =>       /lib/64/libpthread.so.1
        libc.so.1 =>     /lib/64/libc.so.1
        libaio.so.1 =>   /lib/64/libaio.so.1
        libmd.so.1 =>    /lib/64/libmd.so.1
        /platform/SUNW,Sun-Fire-V490/lib/sparcv9/libc_psr.so.1
        /platform/SUNW,Sun-Fire-V490/lib/sparcv9/libmd_psr.so.1
```
FreeBSD
=======
```
# ldd ./store-id-helper
./store-id-helper:
	libc++.so.1 => /usr/lib/libc++.so.1 (0x800853000)
	libcxxrt.so.1 => /lib/libcxxrt.so.1 (0x800b21000)
	libm.so.5 => /lib/libm.so.5 (0x800d40000)
	libgcc_s.so.1 => /lib/libgcc_s.so.1 (0x800f6d000)
	libthr.so.3 => /lib/libthr.so.3 (0x80117c000)
	libc.so.7 => /lib/libc.so.7 (0x8013a4000)
```
OpenBSD
=======
```
# ldd ./store-id-helper
./store-id-helper:
        Start            End              Type  Open Ref GrpRef Name
        0000163cb7b00000 0000163cb7d3b000 exe   2    0   0      ./store-id-helper
        0000163ec4acb000 0000163ec4daa000 rlib  0    1   0      /usr/lib/libc++.so.2.0
        0000163eec065000 0000163eec2a6000 rlib  0    1   0      /usr/lib/libc++abi.so.0.1
        0000163f61d7e000 0000163f61f88000 rlib  0    1   0      /usr/lib/libpthread.so.25.1
        0000163fa4ba9000 0000163fa4dd3000 rlib  0    1   0      /usr/lib/libm.so.10.1
        0000163fb680f000 0000163fb6afe000 rlib  0    1   0      /usr/lib/libc.so.92.5
        0000163ee5f00000 0000163ee5f00000 ld.so 0    1   0      /usr/libexec/ld.so
```