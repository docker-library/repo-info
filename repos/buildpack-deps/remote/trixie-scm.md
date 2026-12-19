## `buildpack-deps:trixie-scm`

```console
$ docker pull buildpack-deps@sha256:d5882767894ccb94da093e7a6efd8e8c7c59c7ea3a33741513ddeaaacdd24864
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

### `buildpack-deps:trixie-scm` - linux; amd64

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

### `buildpack-deps:trixie-scm` - unknown; unknown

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

### `buildpack-deps:trixie-scm` - linux; arm variant v5

```console
$ docker pull buildpack-deps@sha256:02385a934df1a8cff2f9596a2ca936bdf09a380869094130b8d2020600c51989
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.3 MB (137306873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96d8cc336f23b61a965db76e0b52f527b2d2c820f1b7b5888b780b83d0c42435`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:00:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:81e30cd4e7ae71efcf81deb98233bbae603f424a67d390095c38d0b8b2e37386`  
		Last Modified: Tue, 24 Nov 2026 03:40:19 GMT  
		Size: 47.6 MB (47570818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29a87ca490077f54b80c22054cab3bf32cf8e3c1fe5cce03a29c695ed2cd8a0`  
		Last Modified: Tue, 24 Nov 2026 04:39:48 GMT  
		Size: 24.4 MB (24384767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:630eff185c5ed60bf7d671d520e5010b1dd0f6386af977440cfdbddbc7aef680`  
		Last Modified: Tue, 24 Nov 2026 06:01:09 GMT  
		Size: 65.4 MB (65351288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:214a6c44b96a0394cbaa94a7474f883b3e9d14c7a1128b63f206e1dc4e998d9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7783648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799c66c831c197983ac2a2a326700266de03df69e8990f6811ef5567427fb3f0`

```dockerfile
```

-	Layers:
	-	`sha256:9c50495374daa07dec60422917b11ff9d134b7355bc8abe4d4436c319c137f9d`  
		Last Modified: Tue, 24 Nov 2026 06:01:07 GMT  
		Size: 7.8 MB (7775999 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:741a8f3a4e266c0612a9054ebe0d5c94eec045de63f4b1db3398e5e2a9a86737`  
		Last Modified: Tue, 24 Nov 2026 06:01:06 GMT  
		Size: 7.6 KB (7649 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:877b9accf0ec6ae7a4aaedb28ceed9eb8e4f5d796fc13d22c84e32f213d752e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.2 MB (132248985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9ca031b3cb713d4265c07f6d82849172b1971471b734241622c0560d3440e1d`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a206e093b7d6b9756ce6436106bd63bfb623d6bd0cde12e4a8b4c232298b048d`  
		Last Modified: Tue, 24 Nov 2026 05:16:21 GMT  
		Size: 23.7 MB (23657477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8301dea1564c32e919589729d3a99d246c0e513c2f4ce53d05c49a87fcba793e`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 62.8 MB (62752711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2799088933b350dea0baf5b144bb66d60169d46a5cf8fe893ffac4156ef41c51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7783117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90704b24449b6089294386d1bb5fd0c7e9b349e686f433f6d0ebde02e1b1aa38`

```dockerfile
```

-	Layers:
	-	`sha256:d216cf53f8961f265fcd2f1ec2fe710059304e9b7ac4112afbd1a7803bb29427`  
		Last Modified: Tue, 24 Nov 2026 06:42:26 GMT  
		Size: 7.8 MB (7775468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71faf48d7bfe92ba2f873d33fa1d453584bf8721accdff54a407fd0e18faadbf`  
		Last Modified: Tue, 24 Nov 2026 06:42:26 GMT  
		Size: 7.6 KB (7649 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-scm` - linux; arm64 variant v8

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

### `buildpack-deps:trixie-scm` - unknown; unknown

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

### `buildpack-deps:trixie-scm` - linux; 386

```console
$ docker pull buildpack-deps@sha256:b32b5e8d073d9fb0173fb9ab84b90c739f82b883bf2d045aed56f4bb4f1d19c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.6 MB (147593125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:693af99f38b67f6f25e7614252f03b978a0cd4c14d6a83887e83cfa5d160f303`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ad941d6d2e360c11be5bab67f076a725561b77784d7d2677f094938e20cc0c5`  
		Last Modified: Tue, 24 Nov 2026 04:41:39 GMT  
		Size: 26.8 MB (26810342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e57f569e4512c64e1bfa4a948ff7d606bc67eb9529e900abeea67665fe98f04b`  
		Last Modified: Tue, 24 Nov 2026 05:25:20 GMT  
		Size: 69.9 MB (69857338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f1ff6a6236c833fd0c2c82dd36f09640397f403813709d1ea251abdf0f5e3f60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7778649 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f88423d4ac74d1b569242e140da0bcecea4d4787c66f3df7f1e9ad5c167aed34`

```dockerfile
```

-	Layers:
	-	`sha256:5bb43b384c63ccede74e4ee0b6c8d1b816346cdc1dac7b2551f06d95665aa063`  
		Last Modified: Tue, 24 Nov 2026 05:25:18 GMT  
		Size: 7.8 MB (7771099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:474216fdab9eede6c98ddaa784842a0e62901731047f4921e6f80119ab3a2812`  
		Last Modified: Tue, 24 Nov 2026 05:25:18 GMT  
		Size: 7.5 KB (7550 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:d7522ce4210f53e750427aedaf0d2007c79db2e07d9fa82db03863fa5260af35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.4 MB (153359861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9772b0bddccb92c9c018dd0721e9c75dc64661f74f907a2fcd58f445946d2873`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f511b5b325c69d6a4a96a572a778958b1386314d7c6a837c0a1d614395b62b`  
		Last Modified: Tue, 24 Nov 2026 06:53:10 GMT  
		Size: 27.0 MB (27042631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fb0c5e858e334a1201fd045983093765bfba0cfd88b8f8f40614e0937845326`  
		Last Modified: Tue, 24 Nov 2026 14:05:39 GMT  
		Size: 73.1 MB (73087385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c1240a55d9970624502cce1e7d900abc13d3821b6cf1bd649d3055fdd552d39b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7789693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fd5ab25fc9daadb3e4bff0a907f519687f25fbed019b38c216a5b3dc825f7cc`

```dockerfile
```

-	Layers:
	-	`sha256:d5e35f438b606bb44d3219104ca31054c45a5c1c6b17ade4630ba95338c78b93`  
		Last Modified: Tue, 24 Nov 2026 14:05:37 GMT  
		Size: 7.8 MB (7782078 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:643a26f2d185f2b3cf0ecb4f90cb407ac0e1ad77e547dc9076255fd881385a98`  
		Last Modified: Tue, 24 Nov 2026 14:05:36 GMT  
		Size: 7.6 KB (7615 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-scm` - linux; riscv64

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

### `buildpack-deps:trixie-scm` - unknown; unknown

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

### `buildpack-deps:trixie-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:dd8b91f08a4bc16635353b9d19fb9838ee0aa3da61eb89536b279d6eaaa5a945
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.0 MB (144975469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5f0281674ee4793ce7890f6144b2a55002c2ac56c3730e2a77ab6c6f9c9dd69`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:e99295c5b1d848573a03490220a471f79f26f0d941445a1a1aafd0b9580e414f`  
		Last Modified: Tue, 24 Nov 2026 03:39:40 GMT  
		Size: 49.5 MB (49482692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff3f4ce2bcba42a9f49e1dce7fbd9adaa01993b467a604f99739eb8a2c8ef380`  
		Last Modified: Tue, 24 Nov 2026 04:53:37 GMT  
		Size: 26.8 MB (26829608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b882c152e55bcff64f0d4b9871cc103b5a85e1de8b9ff0bc0015cf9263213ba7`  
		Last Modified: Tue, 24 Nov 2026 05:42:22 GMT  
		Size: 68.7 MB (68663169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:14c321d1e6b6af5e16f4f84617348e61b7635f88464875b81222f3d9098771c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7783451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:661bbe7c55965d6992c9b86e0fe278a30bf92d4d5a32ee93764817407c3cdbf1`

```dockerfile
```

-	Layers:
	-	`sha256:458f06f97cb2316e0d59e39a3055004fdaa62ffc90cf957518cccc9f5ce1ccb9`  
		Last Modified: Tue, 24 Nov 2026 05:42:21 GMT  
		Size: 7.8 MB (7775874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fedb89da94294b5ead669f8e13076909cd202411f1eb6a6081c7751008d327e8`  
		Last Modified: Tue, 24 Nov 2026 05:42:21 GMT  
		Size: 7.6 KB (7577 bytes)  
		MIME: application/vnd.in-toto+json
