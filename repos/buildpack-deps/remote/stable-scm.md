## `buildpack-deps:stable-scm`

```console
$ docker pull buildpack-deps@sha256:89616a31658cb4824ce7265ae639c9240d91662ac28a88538e644b5ae277e02f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `buildpack-deps:stable-scm` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:1d32756e550eb036b3b91b0bf4c36679d8a60626e365a7ce1b1f951637d3014a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.1 MB (143136180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cee8cce613ee90cf2eb04ee4382a8c7e5f5575e22fb864e7defa50af915bfb6e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:cef6ae8bdfb3257346ffe76f354ab601d34364de36d5d088760aa03ad8f47e07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7846060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3f98998a56d37d3312c43e910313b935a39c250273109836fbb369c8aaff1b0`

```dockerfile
```

-	Layers:
	-	`sha256:db9d4ef8783e338da39161f96dc8f540b81b71776417ce7d450006ea12765980`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 7.8 MB (7838483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd60b89712313677d3f52546d24326568e6121231dda1278f163d681ee02a177`  
		Last Modified: Sat, 19 Dec 2026 03:26:40 GMT  
		Size: 7.6 KB (7577 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; arm variant v5

```console
$ docker pull buildpack-deps@sha256:fe035b4460d1ee7f02b2bf7d5e00cac336180d445a2949b7d7b9692cb2ad34a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.6 MB (137570835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00c87ccdc0e57fea898c6753f7e0af8e5d259b88ce453a67ff69515acde3c2c4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:03:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f41fabf3aecec3351cee762229e08cda931cb238c8e0b34f256c173a18ecab30`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 24.3 MB (24345012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00f82efeb3ef96ecf07445a117e14c6b330edbb00caa70435ae42748b796477d`  
		Last Modified: Sat, 19 Dec 2026 04:03:49 GMT  
		Size: 65.6 MB (65553417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d63b80742b6e9ad05caf53e517fd84a5910277ca07765f94a4877223d1505e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7848632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9167498cb9eb17b35b251702c9aa5d78768294b740cec512248e4d80e8c0c14f`

```dockerfile
```

-	Layers:
	-	`sha256:1b677f29f236ce6f89acdfd9134e6c297a489b0083096ca7640a4185ae70e50c`  
		Last Modified: Sat, 19 Dec 2026 04:03:48 GMT  
		Size: 7.8 MB (7840984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc8eb9bbb11035b4749ecd9f0235a56164781047bc6282b98d9d4270c748d60a`  
		Last Modified: Sat, 19 Dec 2026 04:03:47 GMT  
		Size: 7.6 KB (7648 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:445ce0e867bd347a51e877d65639116536a424f985c414b2679cffe9e3bab738
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.5 MB (132506148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c207dd290c0dc403dee2068282a8755053a5f7c50a1a8208714120c8a02a1948`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:74a15c75acebc91f29e300d5dec163a946bce1285b8b898806b93b61e70220ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7846645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:096c8b2b830f75339a97dfb10a32e279783b35b11ed4c350e2ad22375d4c3ed7`

```dockerfile
```

-	Layers:
	-	`sha256:67163a4d534146004453ed30f8b51cfa6311f8dea6c8f863e183d87a46e3a74a`  
		Last Modified: Sat, 19 Dec 2026 04:46:46 GMT  
		Size: 7.8 MB (7838996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70838449cb9febf5a54de37864e16720d1870a618c4b1f8f45afa1b7a469e901`  
		Last Modified: Sat, 19 Dec 2026 04:46:45 GMT  
		Size: 7.6 KB (7649 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:e41ad102f2f1fa8900e967a03d1655dc70c82c40f938ba718ce599b2a96cd101
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.7 MB (142723852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3613ae9b25684f301b7d0ca01a11eb06eb6be27d81ef5ad5f2744f8d7ea805df`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:8d8ca7d4878a5efee4f34813cb6b14120bacb9d704b11cbcc285dac18e72d0bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7853218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f47da7e67310b87c750cfdca80b467c5ece8e1e6b6d57732b9ae2563cbe2de24`

```dockerfile
```

-	Layers:
	-	`sha256:25623b44892c8e2d7320489c121902b84bab80ebea2e28cd1e8f93459643c21e`  
		Last Modified: Sat, 19 Dec 2026 03:36:31 GMT  
		Size: 7.8 MB (7845551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7cc62891a68b1e894b07756c09780f6d2e03c4345abeb019227ef9ee242e5346`  
		Last Modified: Sat, 19 Dec 2026 03:36:30 GMT  
		Size: 7.7 KB (7667 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; 386

```console
$ docker pull buildpack-deps@sha256:088bf9564bcdf2903f105d8c922983ec840267fad34ec16ca462fe23a7853b9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.9 MB (147902320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3214a363ac67deabecfaa7f54e6ac87d610c9045bef496b91bd730249fd26aa5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:703f00eabe202ad4ebc033068d86a544103d9630db8fab567ac51b4294673a69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7842004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:705f8ed9975dc5ff3871d8bdd09187e93b6b4d98e7b9f74f4e2ac451c8aa990f`

```dockerfile
```

-	Layers:
	-	`sha256:a35271298de917f4d01d26e35ac19639376ae8498d8d5a0e593c84c2f5c310b6`  
		Last Modified: Sat, 19 Dec 2026 03:23:04 GMT  
		Size: 7.8 MB (7834454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64c0acc8b3b5c79c8d563c0b6413cf02c23d37b47152803d162ed41f88911809`  
		Last Modified: Sat, 19 Dec 2026 03:23:03 GMT  
		Size: 7.5 KB (7550 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:88427826157bfe6dde4a659641e3e2f1d964ef0e276e6bab822d6375e4a48629
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.6 MB (153617652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8eb4d9e675d9c0ecb00418d827e8a8b5adf797cb45374d5e054e903d3f7065b9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e8c6cd8ded9a661d5681174b6ab2634108b9ad423f858fe41448ce2bec2bbce6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7853555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6cbf474d0891765c6fa4ed471b673ccf174e49fc1ce0494ce98a8ad9d2740c7`

```dockerfile
```

-	Layers:
	-	`sha256:95ca42cf2553bd26d42436b3d3fa73c82e7b977c9c55e0146d6efcbc3b0513b7`  
		Last Modified: Sat, 19 Dec 2026 11:50:45 GMT  
		Size: 7.8 MB (7845940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e162ac40aeb67766f2987b7ab1182670cb1cce30ed3066b6ae5666d3718e4b9`  
		Last Modified: Sat, 19 Dec 2026 11:50:44 GMT  
		Size: 7.6 KB (7615 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:45f666e149161950ce6d622163964fd506fab892728a2df3e9d3bba66a27358a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.6 MB (139587811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c816fb907f5f6192c0c61a24af5933b26af698af4c93e67e9bfab40cb85f843`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:df097eda6fd6b3260cc32f7d69fba9f565aa66404bd5ba1c5adacdea6b9e15e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7772406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd756a352db00eaa895cae51a006ad0c23fc8679f54c83a10d66a1916c77326c`

```dockerfile
```

-	Layers:
	-	`sha256:ad61e72099f0bd04c0711c9bc0a93f5e7acd14be76614319e95687a813ceebf7`  
		Last Modified: Sun, 29 Nov 2026 14:08:55 GMT  
		Size: 7.8 MB (7764791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5fc418c8bc1325ed01d041972d04b02aec7816c66ff582cfe8d1c2a6576969d`  
		Last Modified: Sun, 29 Nov 2026 14:08:53 GMT  
		Size: 7.6 KB (7615 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:stable-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:5f1ac2526cc87753dbd6553e50a393006dab579d0b6f42b12ebc159a009c9d81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.2 MB (145225405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec5834d337ec5becd780d149c2011ba5e671b142e38eab65240c0e1193d87bee`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:stable-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e3b765d8adcb53384bf112685cf7cc31f530506b60c49e5f8e19a8828eac46a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7846971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd39af021ca374c3bf1563de61ba81155bef7caec4896777787c1f6e2c520143`

```dockerfile
```

-	Layers:
	-	`sha256:392bdf4cebee9b1eaef876c08e093368c027d2b4d53da0e27584917a21493083`  
		Last Modified: Sat, 19 Dec 2026 04:24:36 GMT  
		Size: 7.8 MB (7839394 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76ed7835a2bf8e15d0492794478abe7509e0a434622d2ccb08ad74addb177e61`  
		Last Modified: Sat, 19 Dec 2026 04:24:36 GMT  
		Size: 7.6 KB (7577 bytes)  
		MIME: application/vnd.in-toto+json
