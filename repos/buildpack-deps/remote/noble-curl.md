## `buildpack-deps:noble-curl`

```console
$ docker pull buildpack-deps@sha256:65881005aef02cae11ee0cd7485b172671a7e80d6434f11fd24f22b979d18802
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

### `buildpack-deps:noble-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:65f11070bbd2aab4ceb3020973abae6686095876be22ac28d1c9348a27ef96d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45774237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b50e8f6b709ca23b001b1f25b7c3e95a243733ea8e510c5a9f50e83105b23d7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76da91fea88ec220aa84374e857d390278f34b9944494ac4bd6aba63ebb21129`  
		Last Modified: Wed, 02 Dec 2026 05:05:04 GMT  
		Size: 16.0 MB (15980416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:87cfbf48227ba5e78cb7736c11124c579d634c67d6f1edf88fdb7b51438cfe02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2593406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e19a14fdd16be5ad64e18d2879b789a03134617bd5c2c4e514e6c79111b0c8d7`

```dockerfile
```

-	Layers:
	-	`sha256:578039805591afad6753914639d37f5dc0968a34c635b1fcb4b3bd03556969c9`  
		Last Modified: Wed, 02 Dec 2026 05:05:04 GMT  
		Size: 2.6 MB (2586490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c7ceaf2e0a22e04b8b7bb0710e1b713db583c3aa7e1d7fa585b4683fd2c839a`  
		Last Modified: Wed, 02 Dec 2026 05:05:03 GMT  
		Size: 6.9 KB (6916 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:7aab3699ad579723d6b91e0d6868a0c62a56b4f38b8532ca1ab1fa7a3606c9cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.5 MB (41453502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a950daceb98ab3b4b1a3aea0b275ae649c8000d30f43567833f4b1c0560695c6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:44 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:44 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:44 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:55ff284776ed33939aec579ef2257a7d9c01246a36cdef404d05968a4321b9f9 in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:03:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c699d0751bcd1f37b78e9320eba1a8f99fc28f0f34a3435198c89826dc8cb43`  
		Last Modified: Wed, 02 Dec 2026 05:03:35 GMT  
		Size: 14.5 MB (14527417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3c1b0f82c22cb149dfaf9f5cd627b808e06774d7c4d40654ee789c9d7c23e9b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2595774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c063decd2de0f35f13542bd6d9a945349cff36239486eae776321f26b6f2d024`

```dockerfile
```

-	Layers:
	-	`sha256:fac7c01005d45a65a3d78edf96d5d971eeb2d7183f52ac4b72c956bf5b3c5c39`  
		Last Modified: Wed, 02 Dec 2026 05:03:35 GMT  
		Size: 2.6 MB (2588794 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b6bba4e520ce2d181a7df51065ed5ae4f930642321f9eff70b905aba9365749`  
		Last Modified: Wed, 02 Dec 2026 05:03:34 GMT  
		Size: 7.0 KB (6980 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:3ddc8126afa9f8d9ef414e68b5114e24e8aff67ea2617662201236fe90694a4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.6 MB (44644466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2182a257b174859167da0fc8ee68791ac0926aeddcfd81799a1743b236c8de`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aede65cbfefbbc1993bb8757c10bd85fe10f36c26ecb11a1eea2c7123ddd342`  
		Last Modified: Wed, 02 Dec 2026 05:04:59 GMT  
		Size: 15.7 MB (15680087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:0e1e2c39fa34cbd2456afb964c3e367b836f19dfa26aaeac191de1d63b06c2ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2594544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05b1c68c2048d52ed54e87f443a6be3bfff0ef2b82c3098e7f1c4df659fffeeb`

```dockerfile
```

-	Layers:
	-	`sha256:342cc83c143b808004f60cf95f3d3505c81c5ea2bb393a4d951ac596dd921445`  
		Last Modified: Wed, 02 Dec 2026 05:04:58 GMT  
		Size: 2.6 MB (2587548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f16d6a64bd34e1efab3d24d91ca1b211de81b602d9aeb8311efe0df1fc5503cb`  
		Last Modified: Wed, 02 Dec 2026 05:04:58 GMT  
		Size: 7.0 KB (6996 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:071793536b89146baf511d67efa384ffd2b5b39d588197a5100a0d670ed2b1bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (53007321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbbd4666c96e27cc8ef83320ec1f8bb30310e4ea90816dac3062e8151b9a56a4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:03:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5bff1881fa4d6c97b2f75b40eec2a55634f26bf866bf1a28c08e20557e8d08f`  
		Last Modified: Wed, 02 Dec 2026 05:04:11 GMT  
		Size: 18.6 MB (18597536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2a8ae6d4be93a534a6cf141f7d2327b73a68b2d8c91fb28d1738358f5c811505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2598057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfb112d07dcb736c1a0d2a433511b2be0277931579f46c7c689b9ab6c0e3aadf`

```dockerfile
```

-	Layers:
	-	`sha256:4a1090b1108942438aaac45ec75896e9c5d9fc25124df45fe1eb958f61c82be0`  
		Last Modified: Wed, 02 Dec 2026 05:04:11 GMT  
		Size: 2.6 MB (2591109 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79e9af0da56daae8c69b004a94094f690f1c2ba316be0bd066607ca24ab68160`  
		Last Modified: Wed, 02 Dec 2026 05:04:10 GMT  
		Size: 6.9 KB (6948 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:72d249f490c798c121b62f065e1ac9acbf6efb3666a8198792803ab2da85a2a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.4 MB (45375729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49019bad00adaa986138e6ab3316800757f0572a06abd242ed46b8b501d0b459`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 10 Nov 2026 19:16:46 GMT
ARG RELEASE
# Tue, 10 Nov 2026 19:16:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 19:16:48 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 19:17:35 GMT
ADD file:b739783b120e1fea895e515de51bc427a7b45bddacec1b5951a3b9dd61a6372c in / 
# Tue, 10 Nov 2026 19:17:39 GMT
CMD ["/bin/bash"]
# Tue, 24 Nov 2026 06:38:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:7f24f91041ad0797f8c2f3b84db5d26e73fd8ae9bcd2d6669d6c58426319998e`  
		Last Modified: Tue, 10 Nov 2026 20:09:46 GMT  
		Size: 31.1 MB (31074306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0579ca044d77abf83ed1887a1fdd65c130c945b2bc126411907626256543458f`  
		Last Modified: Tue, 24 Nov 2026 06:40:09 GMT  
		Size: 14.3 MB (14301423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:39a7b9a287783463120c77c1018d9799db6b2546fb11fe635a90b9923321bd34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2592484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9df3bc38d082b2ccab8a4f83ebe7e88e2bcc24cc1a767e9602d78381cab4301`

```dockerfile
```

-	Layers:
	-	`sha256:781a219658e75e60d9a9190263216419a8114e8362534a7abcf88c2977cb7f65`  
		Last Modified: Tue, 24 Nov 2026 06:40:07 GMT  
		Size: 2.6 MB (2585536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cfa357db2a66e2695e4bb1465c78f98d25d7e1864abc9a0aa5b3ab45f458d7fc`  
		Last Modified: Tue, 24 Nov 2026 06:40:06 GMT  
		Size: 6.9 KB (6948 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:120c7fbe700296057291f1645b9d16a19fff4d106ab4db53c1b83648c2bca7aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.9 MB (46945316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79936c69907e1a124b00fa52f720a1f2b0efa82556a1afb2a6b8cda77c57b79c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:25 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:25 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:25 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:26 GMT
ADD file:7f7afeaf9dcc91eb4ea279e527398d51b4ca403be49ee34714e4d5b3a2501b8e in / 
# Mon, 23 Nov 2026 10:51:26 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:03:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7b60cea43c94311c004c59947e5791c36a7a68aad2f994d3825c416c21e4be3`  
		Last Modified: Wed, 02 Dec 2026 05:03:38 GMT  
		Size: 17.0 MB (16975948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:00a86c82ae88a30a7f26ca45f81ddcd7ca9a5b25fb471bc60a115dc2ad344042
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2596231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cae04c02a136809fce191d9fc075bac37d979fd1eb00b0a63f6f6d1d3d24961d`

```dockerfile
```

-	Layers:
	-	`sha256:4246e976d30907ed0aeec69c405c799ef1efdd8e9f5f951a11019ac1ffac2e47`  
		Last Modified: Wed, 02 Dec 2026 05:03:38 GMT  
		Size: 2.6 MB (2589315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6bf94bb335d596d9dc887df0066fce936a69af3385633d0797bcd81e1e2d93d1`  
		Last Modified: Wed, 02 Dec 2026 05:03:38 GMT  
		Size: 6.9 KB (6916 bytes)  
		MIME: application/vnd.in-toto+json
