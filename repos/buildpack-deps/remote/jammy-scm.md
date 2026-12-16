## `buildpack-deps:jammy-scm`

```console
$ docker pull buildpack-deps@sha256:f9f5f1d6168b095fd89d768fc436516d2b2d2b857634b6ff8371063d433abae8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:jammy-scm` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:9f8bfacfa443f9c032584e1e884366f090f6c5dcf063797a25cfc1688938b1a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.5 MB (76466434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de37b0974e3d9253638c59f96d0e54b3112f2097560fcba7b7e384c65cf50f2f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:25:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8d993b842210e98a809dcdd0407dd60267560e060849e737c1d6737254128c`  
		Last Modified: Wed, 16 Dec 2026 02:25:38 GMT  
		Size: 7.0 MB (7049704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96fae767a69739133522455f79e0856c2112babcc150915d031fa9f14ffe1aff`  
		Last Modified: Wed, 16 Dec 2026 03:25:35 GMT  
		Size: 39.5 MB (39539522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:89f8d065109958ee0cbab32ef0973264ab726e7ae5fc6b7dc4ea8951df814cb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5837950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8500cb79eb6aad932322bd2f5e5e48e496f5c2d996562059a7947ac2a43c36cc`

```dockerfile
```

-	Layers:
	-	`sha256:181d1d96767c7d1c0712978bbf901cee37bdae5f4d1b9b3a588117e666e8b42b`  
		Last Modified: Wed, 16 Dec 2026 03:25:34 GMT  
		Size: 5.8 MB (5830669 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd143754472b9f3c4ad993bc90e5bf878d05f0903482138f702693273253d0f5`  
		Last Modified: Wed, 16 Dec 2026 03:25:33 GMT  
		Size: 7.3 KB (7281 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:8c87ac5f80dbbb0aca26b57cb3b257321b8a3fcaaf876336b63a7f51143cd544
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.4 MB (76425294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:905b15f59edc17701eedb873d282206f341ae8682a728b54e21ec730f471213e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:40 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:40 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:40 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:43 GMT
ADD file:a872ab0d3f28a3797c7da6e33a8d7923099a6907c527b58bce44bfad93c122dc in / 
# Tue, 17 Nov 2026 09:18:43 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:10:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:14:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:2fde5ef6b5929fd5892e075a0de0ae7f80762734f112b1892524a5acebc87144`  
		Last Modified: Tue, 17 Nov 2026 10:29:18 GMT  
		Size: 27.2 MB (27174737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d65bec29613007dd234f1af09d77693df4f8932b423186e8d5d177bbeeb4bb3`  
		Last Modified: Fri, 20 Nov 2026 03:10:14 GMT  
		Size: 7.0 MB (6968033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1b7656961d622e1966ae692094159dce97e90fbbb8e61eaa36953de2d4ea837`  
		Last Modified: Fri, 20 Nov 2026 04:14:15 GMT  
		Size: 42.3 MB (42282524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a134f0935348a477c2923acfe201e40f86702793b5967194ff49c84ee8939681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5805111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fc184f163fb417f5a31e590a273d8ad5fca6a38485467b314b68fa5ef6fa021`

```dockerfile
```

-	Layers:
	-	`sha256:86303706f8bf01d35fd91be87c0d49509dc05cac24e34b6ffc09a9fc26fe3bc8`  
		Last Modified: Fri, 20 Nov 2026 04:14:14 GMT  
		Size: 5.8 MB (5797766 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:261ef8a790a45b59d38dd9f5de6a30a905a08c497351d1b897f1517c0a5a8c90`  
		Last Modified: Fri, 20 Nov 2026 04:14:13 GMT  
		Size: 7.3 KB (7345 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:d72ae1290b89855a27293ed79c83d3238c63a8141850c705fdba7edca5a9f1ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.6 MB (76575219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c054e8d9a78316dad397d5a3682351b08fd22967e46b7d108c15ee7c0e2de770`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:54:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1b209c09818844fed1bb03d4b9e524d104a471d16fd82f0ba2a85998a72ceb`  
		Last Modified: Wed, 16 Dec 2026 02:26:33 GMT  
		Size: 7.0 MB (7007631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3747024774fc7381b20157ffdb01948af857aa56d7d2d511ee381cfce0cf4b93`  
		Last Modified: Wed, 16 Dec 2026 03:55:10 GMT  
		Size: 41.8 MB (41757221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3983890f52b9ebf90df72e9789526ba306b649bfeaf59eacd0e058a9a4f5a2ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5844424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:646d2ec8fd1e57bc54575908c622d7ced003aff52cf4c5422921ba8a92294d66`

```dockerfile
```

-	Layers:
	-	`sha256:fc44a74c16afe8f65b5d527757597fe8cc9ed0e9f853e911dd818a4ac55921ee`  
		Last Modified: Wed, 16 Dec 2026 03:55:09 GMT  
		Size: 5.8 MB (5837063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e43e21c81d1f4fdf03f3a8fbd48f201fa17b4db93fe719d78989ea93f5db619d`  
		Last Modified: Wed, 16 Dec 2026 03:55:09 GMT  
		Size: 7.4 KB (7361 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:1e34432fe35d584854c2a2be10ccfeb9f0f56a46980e88a8a15502873ed59e5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.0 MB (86972231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fadad7594f78712562445ebd8a516eca0bc2ecdd4dc5ab6803ea2211abbf738`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 04:27:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:55:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2d091d6bff914e427865c2beafb72a89c485609b6a9241269790526ad6d1ee7`  
		Last Modified: Fri, 20 Nov 2026 04:28:16 GMT  
		Size: 8.1 MB (8147616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79636d0a78692cd1578783f667cb02e337de653f5ad5d5b76d5fe090928f7ac7`  
		Last Modified: Fri, 20 Nov 2026 05:56:30 GMT  
		Size: 43.8 MB (43802953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e8671181d5695f5306b0b2cd9850076efa487c34ef8c4659863136a1c2770fe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5811642 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d587481ccb078f81d43ec3917ee990d13a1e6349582901aab9a91156e766d22`

```dockerfile
```

-	Layers:
	-	`sha256:dc809845cf0835c8c895370290fe8be49558163b2038bbef1183e876959837f4`  
		Last Modified: Fri, 20 Nov 2026 05:56:29 GMT  
		Size: 5.8 MB (5804330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7c1c920c4a21821f3aab2faa3a0c7135b46521e80ee525b11f3334d71b1d344`  
		Last Modified: Fri, 20 Nov 2026 05:56:28 GMT  
		Size: 7.3 KB (7312 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:12bc4e3f8a3c127abd80aba304141f8251c1ffebce6342227fe1a5a40d1610bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.0 MB (77027033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d011c56c194e954e97867dad98c7378a7b88f10cdfcdd1e21baf79e18c486e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:48:46 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:48:46 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:48:47 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:49:47 GMT
ADD file:5cb55490ea5f3b03b8adabd666a708215955e91df90b627429a5fd2bfc0b56cf in / 
# Tue, 17 Nov 2026 09:49:52 GMT
CMD ["/bin/bash"]
# Tue, 24 Nov 2026 06:36:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 27 Nov 2026 01:35:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:57f7480e5d470d9469c16ae82de1e28ee3e3a55326c6c3318db95aeace42add5`  
		Last Modified: Tue, 17 Nov 2026 10:29:33 GMT  
		Size: 27.6 MB (27618859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aa88174789ae5df45b7644617411dd9729562614526dcc816beda933be3ae4a`  
		Last Modified: Tue, 24 Nov 2026 06:37:20 GMT  
		Size: 7.1 MB (7074312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f815151f05adaedcfb3cb381c048441d341a654b31aaefd3100d2f8840dc544`  
		Last Modified: Fri, 27 Nov 2026 01:37:35 GMT  
		Size: 42.3 MB (42333862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:9eb7cdfa82ca9067cd50792d8b8311f9e35a2852836c60713f9b6acccf051d87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5795560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f74ef25d830a7bc5bd040693327373e25b12fd57f6feac7619a13dbf842fe16e`

```dockerfile
```

-	Layers:
	-	`sha256:d09a505a6123adedb8624c06ff4095fa4d00bbdfb3afc23faf385120ed165ea0`  
		Last Modified: Fri, 27 Nov 2026 01:37:29 GMT  
		Size: 5.8 MB (5788248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b624b4e0bc2ea9e6f0cc0d64ef1f55762073b416b6163e503d4422ec72dc1ac8`  
		Last Modified: Fri, 27 Nov 2026 01:37:28 GMT  
		Size: 7.3 KB (7312 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:ba18785b6f01ef55eef1b2ae140197e956f44e7e85256ca09bfde06ef1d509cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.0 MB (74959521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b751280fbf4a8417de30beaaf608c5aec408999a66d6b0a641cdb80062f2b419`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:34 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:34 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:35 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:36 GMT
ADD file:a83bdb195516c0bca280c16e544e4f0bdf6a82e6b162e8d9b57202bce79791b7 in / 
# Tue, 17 Nov 2026 09:18:36 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:08:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:13:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:0210d82c56b8b437087f28e0731e9e1fcb3ad03a1ea704993d475df7f4fc3a8d`  
		Last Modified: Tue, 17 Nov 2026 10:29:39 GMT  
		Size: 28.5 MB (28539018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2527ff1e571b75b8f8e5f37c7aff6b58a08c93d10b0ebccf64d7725d804dc935`  
		Last Modified: Fri, 20 Nov 2026 03:09:03 GMT  
		Size: 7.0 MB (6977641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa32519503bd7ccd53a55b204c5162db38e54daca763996ec5bff9053b80d07e`  
		Last Modified: Fri, 20 Nov 2026 04:13:36 GMT  
		Size: 39.4 MB (39442862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:68f524be99eca011c3964ec7acdf5c8d9d2dc3fd2090ee141b2a55a5fb5df3ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5804686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e33fad91f8703abf84a06564f86e6bf75f62d0c44b526cfa189ef47e695c5299`

```dockerfile
```

-	Layers:
	-	`sha256:86d4c1a8941d3cb06c458f36bdbf2d49b486209a2eec96c7e8e24503f2dc6375`  
		Last Modified: Fri, 20 Nov 2026 04:13:35 GMT  
		Size: 5.8 MB (5797405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4270257ac08ef53c0f3f7261caff0398e038fea8551f6e61fd73af1d8b13c1f1`  
		Last Modified: Fri, 20 Nov 2026 04:13:35 GMT  
		Size: 7.3 KB (7281 bytes)  
		MIME: application/vnd.in-toto+json
