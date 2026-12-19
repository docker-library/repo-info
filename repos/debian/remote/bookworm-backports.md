## `debian:bookworm-backports`

```console
$ docker pull debian@sha256:0b55a319a2d3cbdb05ba98b90a47a91fd37ea3ea8e1d3457b698c24e716c7471
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `debian:bookworm-backports` - linux; amd64

```console
$ docker pull debian@sha256:7bd41b97790a162176d3027eccb6a313e33947270c95bcfc544a0769fea8a17d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.5 MB (48533999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e7020a4bfece02a471f051a33ffa2aa46844c190690569adc13dc1b93c2e493`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:29 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32ba098be73452db53a83770e62d2831b56aa23a96432b09d1f852cedf5178c`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:76f157c7a6eba1c80ab71b9761a9d7b5abe5f49f0e4cc987eb14143bcc6301b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3749782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a747c8bb5931f7df47d75df82f1e7338f25f942cea33d1a52ba3bf422b97507f`

```dockerfile
```

-	Layers:
	-	`sha256:278fa402e11bfaac0cfdade4f1dd9855127f934ddfa199584f2c1c796146511f`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 3.7 MB (3743978 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eccd9f95a4c9d87a160adbfd84904432dae6653096c94923f6e16c64a204570e`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 5.8 KB (5804 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:e69ae67552aee5c3823f40138a4f66656a4d946d8b58005378ba2a17c0fdd050
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44241861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f952a928e2fe4a6292965e4da049dc0e78760ef17708a1488bf8dce3007798c3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:38 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da69f1525e5dd2eeeb90c0dd5283459dabee4dd3134692bfb81a22250489778f`  
		Last Modified: Sat, 19 Dec 2026 02:12:44 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:86456a1284f00102486787300038225be076c16c2c8f17e37c31ed039cee152e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3752017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50e2ba1feeb0e6cae10dba30d01081f1892f7e32c7fd4db6a5989ce765868560`

```dockerfile
```

-	Layers:
	-	`sha256:ff3d9685449cc7822cf80a0d50cedc2af94fb21452629e804623e57f0ee2c478`  
		Last Modified: Sat, 19 Dec 2026 02:12:44 GMT  
		Size: 3.7 MB (3746157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c8fd2da5f24527ff0c57114968597d2d9e67b9c424fdcd9d4b0611808c2668b`  
		Last Modified: Sat, 19 Dec 2026 02:12:44 GMT  
		Size: 5.9 KB (5860 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:5a812cf3fc8aa714779cb3cdefeeeab5e215326cc14efb8e28834c94612ef1c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.4 MB (48431560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ab70ff387cc3228d7d7675810b85cd876c59963d4c118a94183938c8be5671`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:29 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32ba098be73452db53a83770e62d2831b56aa23a96432b09d1f852cedf5178c`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:678b0c3772ed23f13326a5a9213843d7692d1ccdf4a5d0f0f88dd2118ae30401
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3750065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85ca2de0ec7505c98de295a59d14512aa36fcde1f55ad31ba9b71fbd90698096`

```dockerfile
```

-	Layers:
	-	`sha256:d9ba8ba2731907549de7dac1e469b3b675dbe876d16a46b906fabc4c9d6f5c90`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 3.7 MB (3744193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6cb8859da7338bfdecc75faa46ec5686fe4c93b353d55a8e4f14f3144107f3c6`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 5.9 KB (5872 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; 386

```console
$ docker pull debian@sha256:66285229ea4d8c5b4c17b8f0d67d5c27cd88781ce687f485b76a7d397a6e0dc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49515962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93ebacfba4fe5da1780f2e0cc028c1d1ae98e68e398a793d63fa34ce2e07171e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:34 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5092d8c168ee251ea7cc051a3158c3bf8ae0cc62ef37ad63853ef31ba26b044`  
		Last Modified: Sat, 19 Dec 2026 02:12:41 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:7c513150311025aceeb1a45c79904473291cbb00bb4d643e92fc09b0b6b90cd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3746875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd77ccb1ad7b65eaedaa7d2e04f939e2b5247c7cc80f5666a40a6840f9f6fdd1`

```dockerfile
```

-	Layers:
	-	`sha256:00c448439b167b5eb0e415a2a295cb8c61211967ebab63427435d3c5080dcb08`  
		Last Modified: Sat, 19 Dec 2026 02:12:41 GMT  
		Size: 3.7 MB (3741088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a206d6a1bfcc824fdae47df423f635989597294a9055072a420d4a85e514253`  
		Last Modified: Sat, 19 Dec 2026 02:12:41 GMT  
		Size: 5.8 KB (5787 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:a6b5e4e81d05a09d48c7442754e8fa021386433372c96ddc17dd7b0a90507867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52367020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:655765c68080620a94a6101cb6f4c3120b37e1805b26c94b20c2d799e68c693f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:11:21 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cef96e2737dfd3c5a73d612715a422934e47399f591f20f327bffc3d23f1ac85`  
		Last Modified: Sat, 19 Dec 2026 02:11:34 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:287f87f33c7ca222e0dd60c2506a95526aad482d3601f47ab1f3a123c001586c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3754338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73f47bc7e8f0071cbcd101a22d16fb18e89770de03e2b6be8551892785e5e268`

```dockerfile
```

-	Layers:
	-	`sha256:a2f0e6fd0bf088ea7e0f496084095c1d38a1ee9785c9cffcc4b2781e847e29cb`  
		Last Modified: Sat, 19 Dec 2026 02:11:34 GMT  
		Size: 3.7 MB (3748508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:098947377b1b4ac8d09217ae617cc57ba225f711f35dcc23725a3331bfb04dbd`  
		Last Modified: Sat, 19 Dec 2026 02:11:34 GMT  
		Size: 5.8 KB (5830 bytes)  
		MIME: application/vnd.in-toto+json
