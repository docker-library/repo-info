## `buildpack-deps:noble-scm`

```console
$ docker pull buildpack-deps@sha256:986ae9dd1f0bac31a239bf062859957b41ce5df0d193207ac8c61f67610f9b09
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

### `buildpack-deps:noble-scm` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:3d5d1a9a08c9bf66bc681ec1c4e4a6a4bf81a451352b4781039a1a300b901ab1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.8 MB (88766076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86fb7cd0addbbafb3110a31207cd934f3337de1518616862e6c43d2df3eb0dcd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:25:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7246c16c34d6790f52fcf4dd055b649c2c0ffe8034db8663e8dcab0747ac24c2`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 13.6 MB (13576452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94af61f3a11a28e2ebc4f5ac38e90bfff9a4e2ad96440c51255116ac17ca110a`  
		Last Modified: Wed, 16 Dec 2026 03:26:03 GMT  
		Size: 45.4 MB (45393799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:88169df08cfee105cd11e7c04fdd2f998a6ebbe0b8ae749c34f0bbb789dd0595
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5297858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e7db86260956f7edae85b1a5c05a91f6532d088466ddea381cf24b790094d5a`

```dockerfile
```

-	Layers:
	-	`sha256:347cc24f64219cf20aa6b9f4af0b39598eca748dc08f3af375e3da3c63b0c8db`  
		Last Modified: Wed, 16 Dec 2026 03:26:02 GMT  
		Size: 5.3 MB (5290596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a8b168257fb5ba6d76479c86dec9039ca31adb117522666c45a7b299026a271`  
		Last Modified: Wed, 16 Dec 2026 03:26:01 GMT  
		Size: 7.3 KB (7262 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-scm` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:0cd5419ffe2a36eabcb4695cb32c9c9f58559ca1b8ea13e05a0f2161ff173b57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.6 MB (88599783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea2d89431357a3230e46eb5a520cd044ef25b0f494d85e6d5a15469ad1f3cf33`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:18 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:18 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:18 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:22 GMT
ADD file:f03edd0fb3aac1877f2f30a3079a66c72aa2997df018b355455eb4616350a0aa in / 
# Mon, 14 Dec 2026 21:29:22 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:37:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:29:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:04dc5182560ae1d69a7fcc5fefba124b1afed7511eafd95cd4abd859fb2d8178`  
		Last Modified: Mon, 14 Dec 2026 22:16:11 GMT  
		Size: 26.9 MB (26932608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:712f7f0be784392d1e0d467a277e669923ce5c490fa60b23824cd1f693df63d6`  
		Last Modified: Wed, 16 Dec 2026 02:37:24 GMT  
		Size: 12.7 MB (12739001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f5ab35d7fea2ff27b69aab392a6c83f4a3624cc0287b2f86f6a56e961a99145`  
		Last Modified: Wed, 16 Dec 2026 03:29:39 GMT  
		Size: 48.9 MB (48928174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:36b682e61c9a55e93263114d2ed9401429e1308e84bc2528f82cfc4fbbb12ce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5299219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91e5bc8a8b0d956b1d2e1e73d9c89b498525913157cc62f357d366dbbbab66f`

```dockerfile
```

-	Layers:
	-	`sha256:c6b0a472a7a35d37a0178503f6a48bba5e74bd24a4e521a59f312ff273cfca69`  
		Last Modified: Wed, 16 Dec 2026 03:29:38 GMT  
		Size: 5.3 MB (5291894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0959304746465d492dd23a7e0f8d2cc0ed0a2e5292da527e0168824d96ec002d`  
		Last Modified: Wed, 16 Dec 2026 03:29:38 GMT  
		Size: 7.3 KB (7325 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-scm` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:fb06322aa5f6fcd10aece78815aa21f7b62877ddf1be0e53b01175f5a9740de2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.2 MB (90170244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a6621be73f9f4c815785bc84b2bf74407d7cf925b72aa5794a84b1db15247ec`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:27:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 03:55:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a3d1b47030cfcaf3b35c23f3b3c3b8efa7fc61ab47fde711f84123ebb9e9138`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 13.4 MB (13419513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0139415f379579f3668b7e08eb29c2beab972d3c0fe2026b103e4965ad876825`  
		Last Modified: Wed, 16 Dec 2026 03:55:19 GMT  
		Size: 47.8 MB (47783015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:d4b27a390c94eaba8f635656078f0e88cd1de344b638b0c22c71f00e8705ef5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5305130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d67a4e9438eb8ad42e9300a73665423a2aaa1c845ac02b8032a9bab6e224d062`

```dockerfile
```

-	Layers:
	-	`sha256:ed022a18d8f65018071ff528f2b3e1e69be43ff83db9bbc7c84081a0bc9ca5ec`  
		Last Modified: Wed, 16 Dec 2026 03:55:18 GMT  
		Size: 5.3 MB (5297788 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51061c49b34e91413190223db8477d4e106b54d412bb1f8cd5c0b527b2d2b8cc`  
		Last Modified: Wed, 16 Dec 2026 03:55:18 GMT  
		Size: 7.3 KB (7342 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-scm` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:6dd12265231d31639fa6b2f669d3fceddf22c035805cd23664bb4a0a9604c7fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.4 MB (103399942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfbb27d55cf3c9a38aa9993dbcbf91331324446719634401c52fcdd0d4c6566`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:59:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 07:19:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3dcfb74a930e178fc5367196efc3a65b928b5abc4f11000c3b020e47cf7cc9`  
		Last Modified: Wed, 16 Dec 2026 03:59:15 GMT  
		Size: 15.9 MB (15909410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0ae450740a6cfd9b19bec7a6995c1c777e990fe06bd7c0a86c8fe2f06a78b15`  
		Last Modified: Wed, 16 Dec 2026 07:20:22 GMT  
		Size: 53.1 MB (53079759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ab1f9e0335b30405315db8e4e0aca0b433e84a9f97d680db4c8a9a411f2353f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5305744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e60b3793fe4cf8c80dfc91b4a01b0b02f60a552696ffd0c7960542c13c8be94`

```dockerfile
```

-	Layers:
	-	`sha256:5b4bfa9443326ac3bb070b4e818ac5fba2704b98d7a9473da8625336eb302502`  
		Last Modified: Wed, 16 Dec 2026 07:20:21 GMT  
		Size: 5.3 MB (5298450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a250e60fd96aecaeb4ffd157708d4aff7f8a32a9d7a8a7e2a402b5abd09e26d7`  
		Last Modified: Wed, 16 Dec 2026 07:20:20 GMT  
		Size: 7.3 KB (7294 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-scm` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:6ec48a5820521c93fa25c09dae1ba78c8e8fbae49d8ee9cf1c58c95204a741d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.4 MB (101442020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cd34d561d5884e078e3c2f4e2100c0e795d04b4c99941e6db668a9a8107fd61`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 11:30:50 GMT
ARG RELEASE
# Mon, 23 Nov 2026 11:30:51 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 11:30:52 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 11:32:07 GMT
ADD file:11a713a9a797cb86ad3a489100570c594d5ae65bd079a39c4262452c2738d5ad in / 
# Mon, 23 Nov 2026 11:32:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:24:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 20:14:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:450670351b749817ae0d0fc4a71f3efa133c8758ea1c400977f650e624e03b81`  
		Last Modified: Mon, 23 Nov 2026 11:43:57 GMT  
		Size: 31.1 MB (31076243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68288d0e828d0df8b973dc0d2c9224435a821c307746fa35628bb315b761fddb`  
		Last Modified: Fri, 04 Dec 2026 03:25:46 GMT  
		Size: 16.5 MB (16451415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceb5b77213a6beb7a6fad412cc80b9d9a36930e6cb3e71899a8443e5517942b2`  
		Last Modified: Fri, 04 Dec 2026 20:17:49 GMT  
		Size: 53.9 MB (53914362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a52ff775c76075b573db2c37b518ded566eb8b05f2da7eeb7492ccb08a9d158e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5250975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6a26fb350d0b19c573447d321eacf7094bebabb27fefc73b1489b132d69fd91`

```dockerfile
```

-	Layers:
	-	`sha256:5d2e60062a34eff86dcbaa77da13b2fd500986221c1897e5001412a169389b8c`  
		Last Modified: Fri, 04 Dec 2026 20:17:41 GMT  
		Size: 5.2 MB (5243681 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2724f349973cf3b9761dc65f443b9b8297248bbe6d15ecdf43a655a585b028d`  
		Last Modified: Fri, 04 Dec 2026 20:17:40 GMT  
		Size: 7.3 KB (7294 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:7cc52ac7e9706914d39bc6a5d4941bb64b2ca0f70edd232da4351f2192ef56ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.3 MB (94323170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d0f965f71d9e71d20eb9a8432db75e6957c169108b2649f6b2353045cf19c09`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:00:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 16 Dec 2026 05:25:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47040b5899fea82dbcdf2e929259d6456bcf8405a26a0fe0a7ac98e3181ef6b4`  
		Last Modified: Wed, 16 Dec 2026 04:00:16 GMT  
		Size: 14.9 MB (14880211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f70fb89857bbc926795de7ff6fd27c97db6096b0cb780406627b9abc213bf32`  
		Last Modified: Wed, 16 Dec 2026 05:25:43 GMT  
		Size: 49.5 MB (49465788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e5dda339d4c870338919698c635e8728a9f677208e8066e840606f2eae49e514
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5300190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d252b81f3601c3d00fc9bb105c3e493c912f92622348633db837ccfa5cbfb5df`

```dockerfile
```

-	Layers:
	-	`sha256:c8f7606ff3aa72d28602653c59b554449511e5d341085bfbc3f1945ae7a0293f`  
		Last Modified: Wed, 16 Dec 2026 05:25:43 GMT  
		Size: 5.3 MB (5292928 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bdfd21fc185ad47b5dc8266000849a547fc0b0fc99ad6b12a494b84e5f27f4a8`  
		Last Modified: Wed, 16 Dec 2026 05:25:42 GMT  
		Size: 7.3 KB (7262 bytes)  
		MIME: application/vnd.in-toto+json
