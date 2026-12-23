## `buildpack-deps:trixie-curl`

```console
$ docker pull buildpack-deps@sha256:0ef1f7985094f84de459839374fcab108f9d03dd4b324b68bdc6daf7a7905f4c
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

### `buildpack-deps:trixie-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:949693be37e0c0100b0978f7f2af9261a438912ff4b7d97797d6c854cd94941c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.1 MB (75123234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68290fd4e558d85cc98bcaf47b502f2886f6b34a2afc0777549f85ba5b645201`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e0b7e98d186817575b0616fcceb9ea854d75b3cc8bb0106fa0488e3da25eb411
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4156140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb7a3a866de3cd610ada5e1ca9f1ddd8d789c4a943a2b740ff1088f2a549bd65`

```dockerfile
```

-	Layers:
	-	`sha256:1734547d341a9b350c25f2a2a6c7a75209d9a25e6f3ff519ada9077ec2dd6bb7`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 4.1 MB (4149054 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4491a12b15d339e82777f99343cd2e013e9eebb5eb631e2d3d04775df482fcfd`  
		Last Modified: Sat, 19 Dec 2026 02:40:56 GMT  
		Size: 7.1 KB (7086 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; arm variant v5

```console
$ docker pull buildpack-deps@sha256:bb4eb21f9a881fca748b5d3965241b98401903cb58e32c9ae2d8318a6a4e8c97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.0 MB (72017418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f4d4e0a2fc31c04c2bf9ba0d28e4d4f7b82512b609704cd330cb9d2ec6f96eb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:4071b20eaae4a765e122c7fe7e4f9c3d9ee87e169b5c816e5a2cbe3603ccfc3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4160663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eca48e0c5051ab5043334eb536735dbd96e0534e8e5e2451200ea00b122c1967`

```dockerfile
```

-	Layers:
	-	`sha256:b564c25c59e4081bebaa177de09a2b50ba0835610602c51e9e17131381ca541c`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 4.2 MB (4153505 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf014dd0b5729b77f40daf8150dff87a30e0901c08e68a0aa0ab6dd947b24536`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 7.2 KB (7158 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:1e79ae2499c123ed77899dee9314632b4990db7553e1b8c3c2e2ce7e019efd6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.6 MB (69557216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafd33b135014256fd0e2d7c53ee2a9d4b7da0be86a9178cb7d3309a4f2006c1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:580ff2e633678005c9463a51888e9a1b1d2d0db1e14e7ff197cc1c6b99c06c21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4157713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01287824892ac7b5ef18a863cbca29d300c1e57bf776a5870fc468ac6cf45013`

```dockerfile
```

-	Layers:
	-	`sha256:7d8775efc2d5d792542fd0b0fb08ac3cde7cd67ec00ec0aed506fc07a1268b97`  
		Last Modified: Sat, 19 Dec 2026 03:19:27 GMT  
		Size: 4.2 MB (4150555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d66db5d40beeee2bc45c77f074fc1ccb90dfa75b307252eb6151b882d165952`  
		Last Modified: Sat, 19 Dec 2026 03:19:27 GMT  
		Size: 7.2 KB (7158 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:1e377d357f5c0f72b368e89da02f8e4a2920bc2d8fc883ab70b5c234670230fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.9 MB (74876840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afc6d1c4eb8e333c212d088fdf8b1c564c16a5e66edc31dc48e4a77aa95e67f4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3f10811d87b7cdeb3f9d3f1d8284f3949be8e700a663bd24a9fa4d041611a81f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4157165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55925fccca790b724f5c4f0668e8687a5d8fe6475f79c5329eb985579439f2ec`

```dockerfile
```

-	Layers:
	-	`sha256:12ee3555fd911fb1ebf4b7b37e19e1f738d5b86b2b5fa1869e28006859a56f6c`  
		Last Modified: Sat, 19 Dec 2026 02:45:11 GMT  
		Size: 4.1 MB (4149987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e98516c672b18f752b4c51a83cadc4a2b65b0b662d2b2ec10b07d7d15aff62a`  
		Last Modified: Sat, 19 Dec 2026 02:45:11 GMT  
		Size: 7.2 KB (7178 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; 386

```console
$ docker pull buildpack-deps@sha256:9e606e544e4e01ddd93122d34ad1b7385b4f29700dd73cd33e16650f37bf1444
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.8 MB (77801786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12835cb4086b22c8b9499c4c156ea6204cbb5814b7543ee7f88c89ab92578717`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:38cded203f6b8be48381be1d23122e3988e4f70e2bab9dbaf5183e965ef4be45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4153102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa8efaacd5445cb786ef9d6bc6c68221f6f4dee401310229a741f14f2dfaa0e4`

```dockerfile
```

-	Layers:
	-	`sha256:35c519e06c2d32ab7ebdfb2beca2785a9ba2eb7dfa3aece07199241e96091f48`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 4.1 MB (4146044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:195649dcaa4b80981c19b4caf132ef617e93cb47bf6c3d072381f60dc0d9894b`  
		Last Modified: Sat, 19 Dec 2026 02:43:29 GMT  
		Size: 7.1 KB (7058 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:49a7825d84b525e6416de10e6f81e188b345994f3256cef56e2e9b48c4d6c09b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.3 MB (80317930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc1c1a75c70d8738bb2c43badcfdb8bc9ce8f7de4912a3cc39f59bf66cccd13e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c559713f9afdd7a466e8efcb03ff28bc3be45c0c76b50acfdd17bc37488e01a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4160260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a87b33c6c3e33a8c0e434741253db7a8743c16ac7c59d735e08e5e296726951f`

```dockerfile
```

-	Layers:
	-	`sha256:ff679a91464dae0476743bb7d521e9a5dd69b7a86bc3493249fe26102f43bdea`  
		Last Modified: Sat, 19 Dec 2026 04:48:52 GMT  
		Size: 4.2 MB (4153136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e3bc6d26f08e3e18bd964142867cfd5d55fd2879fa4a0413f9a1e8e98e4ec03`  
		Last Modified: Sat, 19 Dec 2026 04:48:52 GMT  
		Size: 7.1 KB (7124 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:967ea8739025e2745a225f78ee08013c21f9dd371b60a299f01665dfd703b1f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.9 MB (72942638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f55b6aa3ac585229c75630f899887c59267417e2ea212f3c2cb443a9c0c80ac8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 22:58:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:0689aa6edeaaeab6408a6555eefba2b4e210567030df329e46afdbe9787e3019`  
		Last Modified: Sun, 20 Dec 2026 19:05:39 GMT  
		Size: 48.0 MB (47991644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78afac464eacefe3d8a8fc0e6832d4c97a6c74d04f1ea71bcd8d9a5f288f54c3`  
		Last Modified: Tue, 22 Dec 2026 23:00:03 GMT  
		Size: 25.0 MB (24950994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a915506531a52087a893bb43f40fb88f9bb7abac453a580a383f0e0d179c5509
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4149181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56259b27790d9f6347efbb8838ddd3504d3d9ceb2e0e04a66290b224b9bef0c0`

```dockerfile
```

-	Layers:
	-	`sha256:1c53fa977edb8743c488c3e44e036a955761e7c135c1c131f4275251fda08e23`  
		Last Modified: Tue, 22 Dec 2026 23:00:00 GMT  
		Size: 4.1 MB (4142057 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c5cfc744adcb1b2976e7db88738da7cd91d7df7dc6487ecfdbae1fbc6a71ab7`  
		Last Modified: Tue, 22 Dec 2026 22:59:58 GMT  
		Size: 7.1 KB (7124 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:trixie-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:c5572ac53dca5c4d1d367e5c7eee001879114d36f7d3003f02701267767404a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.4 MB (76361020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be594969fb1cd27f77ba27198b2f5361c0f645a2924352cdf9b4efca2194e5f6`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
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

### `buildpack-deps:trixie-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ec1cd2aa1cd73838aa552c78edfe42bef40ce84789189347743a492f222d8284
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4157550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e54cdb908fdb095210b84b6da76af022231c92ec1b74a39da2baaac123a13be0`

```dockerfile
```

-	Layers:
	-	`sha256:479aba433382177d07589f2c358aa7a63cc4fbab7a7c46b94b97a1bdee29a604`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 4.2 MB (4150464 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7b3ea18207abff2b4ddfc912f97f5ffec80333ba982e434df510a1a5d702188`  
		Last Modified: Sat, 19 Dec 2026 03:22:14 GMT  
		Size: 7.1 KB (7086 bytes)  
		MIME: application/vnd.in-toto+json
