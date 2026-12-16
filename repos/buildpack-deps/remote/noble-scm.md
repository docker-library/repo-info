## `buildpack-deps:noble-scm`

```console
$ docker pull buildpack-deps@sha256:b94676f698cb4551f63f726420816426954eb084a6c8984c1aeb2d79139c8b3e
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
$ docker pull buildpack-deps@sha256:640cab6ab0f3a5a378ea7728e0bccb3b1cc70dffb0646d7bd685c9a203357b92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.4 MB (90414154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a566a10045dd5692b1ac0a538a01d866e5ce0d9a415981bd0c3df75470f4d87`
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
# Wed, 02 Dec 2026 05:13:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:023e9e911afd210cd63e8c5cb23b20667f8491048f188acb617fdcdcc9e3a4c4`  
		Last Modified: Wed, 02 Dec 2026 05:13:22 GMT  
		Size: 49.0 MB (48960652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f007796fa728ff5a6ddc2563ab3ea3a23c0fad9d1ef174c342b8a633943ee8f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5261909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76445535cf5b9536c09361875d61dcfb306bcdc805859a4e7461f973f5a7d29e`

```dockerfile
```

-	Layers:
	-	`sha256:6a968a8d53d8faf8d15343789e887a8024788a563c7beaa82ff43f468372d6a3`  
		Last Modified: Wed, 02 Dec 2026 05:13:21 GMT  
		Size: 5.3 MB (5254583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:369a05ab09d0e98803bd157e322fe2c82794f3316631a37b7d45e71d86ab495e`  
		Last Modified: Wed, 02 Dec 2026 05:13:20 GMT  
		Size: 7.3 KB (7326 bytes)  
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
$ docker pull buildpack-deps@sha256:c093cf9a5fdac271c4eec096eeee3165b25b1e41c71103b7389772308f14f736
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.5 MB (103465920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fec8c049cdc5c315e2f0336ad6032f3bbf9331a1ff0cfa39f25560e5c77792c8`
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
# Wed, 02 Dec 2026 06:36:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:9f57d2ea182466a32ccd528d9c8ea82bea4fee5f372e7d5c5af75cc64ac0249c`  
		Last Modified: Wed, 02 Dec 2026 06:37:08 GMT  
		Size: 50.5 MB (50458599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:68dd5aea5e6c6327c6f12a7ff39c05b2a5ceb7c4ea2b7af778f767b301494c29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5268432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f017f043e3838464051bdc75e8c35891f94ccaaa699656c3267a9c756ccfcb4`

```dockerfile
```

-	Layers:
	-	`sha256:e6ac24fb8dade0f58a777bfbe3ec2f9627ce2b069f473e1c150bce25cc826344`  
		Last Modified: Wed, 02 Dec 2026 06:37:07 GMT  
		Size: 5.3 MB (5261139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5fee65471b6b0f9d4969bae0a43831c2a3ff2fcce12ba69e743170c55466cf68`  
		Last Modified: Wed, 02 Dec 2026 06:37:07 GMT  
		Size: 7.3 KB (7293 bytes)  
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
$ docker pull buildpack-deps@sha256:b13d1faf177351eaf70a76e5461aefb7c259c380f9cd7f177e98ccf366258207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.8 MB (93833805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e02405e7f1547d25dd52cdd9b55b62a3a5823bff95dd5453ce20756bcfb6b2b`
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
# Wed, 02 Dec 2026 05:26:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:922bd02717147c476de1e47f69114963e4ebc16c05d51cef5ccd5d6d5cee79e0`  
		Last Modified: Wed, 02 Dec 2026 05:27:15 GMT  
		Size: 46.9 MB (46888489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:9513b5e6df2d8399372fa6257a03a98db5131cb476523c132753f835ea96548d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5262879 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:707a688d25a90f690a2c0fd00bf7b3b30797d1276680a5fe96bef02e3b18f38f`

```dockerfile
```

-	Layers:
	-	`sha256:d2b1a73ba1cb7e154664a74c5e014da0622d32405e51865c204a6306220d520e`  
		Last Modified: Wed, 02 Dec 2026 05:27:14 GMT  
		Size: 5.3 MB (5255617 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eea3c20ea38670a2944ff223756538a08d93bea6994b23ac68f7810c36425788`  
		Last Modified: Wed, 02 Dec 2026 05:27:14 GMT  
		Size: 7.3 KB (7262 bytes)  
		MIME: application/vnd.in-toto+json
