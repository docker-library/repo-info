## `buildpack-deps:noble-scm`

```console
$ docker pull buildpack-deps@sha256:f90faa09501dad2504f1a69fb3b124bb4efcf73d37d24fe812817004ec761c5c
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
$ docker pull buildpack-deps@sha256:340c09446966c07cc44318a4f8666e7724a20df69dc3957ae43fa14ac5aef9f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.2 MB (91198142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a6a03c9e95f021f6446b04bf7a799f1d27e66d877f0733d07b5ae34d8b8395a`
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
# Wed, 02 Dec 2026 05:28:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:656eba16b4470f293bdff4fa5c58da0e7626e70e63afae16be8c60fd9add6e21`  
		Last Modified: Wed, 02 Dec 2026 05:28:43 GMT  
		Size: 45.4 MB (45423905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:dd63c821b26f9d0c9634e6f77d10006d74df678a639f500c7f080f81ab96976c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5260547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6f269e80682aaa6c30d64ca94a14f944cd03c2c5048203da048b08dd0ec41a2`

```dockerfile
```

-	Layers:
	-	`sha256:bede634f02b838db104747fa634e1392c17959b01a22fb13e933fdda8602da8e`  
		Last Modified: Wed, 02 Dec 2026 05:28:42 GMT  
		Size: 5.3 MB (5253285 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e90f18a78b35c03183d834a39d5078c539ac1861713603653b38e2e8c7a94f0`  
		Last Modified: Wed, 02 Dec 2026 05:28:42 GMT  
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
$ docker pull buildpack-deps@sha256:1a921ab1761ac9ff050b2976bfff1782b22a13135cb36de93ce8c12888153300
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.0 MB (90044953 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fb2c2c6a9051f6ca6866e5d4d01a4c081e3d04270b0e838cc0819ac348032d2`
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
# Wed, 02 Dec 2026 05:27:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:c622e61ffb25c519018ca43388c7dbc53e1a98f50228a92030cd2320b59409d1`  
		Last Modified: Wed, 02 Dec 2026 05:28:03 GMT  
		Size: 45.4 MB (45400487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:73d43cd1690411c908015fc6a0b61a6e91013030e7f3aec597140c368a1d618a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5267818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b83e4468fe00b1b69c184cc57922a55693bb4e99ad4564ef1285eef46816a708`

```dockerfile
```

-	Layers:
	-	`sha256:f70bfdb5c8a13544676b12f4d3afb677c0e6cd55d78478e57f50338f4790c44f`  
		Last Modified: Wed, 02 Dec 2026 05:28:02 GMT  
		Size: 5.3 MB (5260477 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f13531bd1573c6fecebd13c280b51236f1206495f4d6206a8ad7f6a74ac97de`  
		Last Modified: Wed, 02 Dec 2026 05:28:02 GMT  
		Size: 7.3 KB (7341 bytes)  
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
