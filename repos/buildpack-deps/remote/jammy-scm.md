## `buildpack-deps:jammy-scm`

```console
$ docker pull buildpack-deps@sha256:4aac812b52162fbc8aad7c2ec9b4f07931667204122a538e0f122c6e893f1cbb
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
$ docker pull buildpack-deps@sha256:bc6f986fd02357d6f457db188d995de18bd3d0c3d0461c1a8fba037d3c94908b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.2 MB (76248585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62428028c2ba4ac4994056e8bb11b55d52649b0feca0e9140bf186122bf437b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:00 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:00 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:00 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:03 GMT
ADD file:c3e76d47cdf0731070aabd70977b22b95be278a49017c519065084612e8c4d41 in / 
# Mon, 14 Dec 2026 20:15:04 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:36:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:29:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1c713bb9af5e0b2b43d4a5e7f3d1ce38fa8088b249dee3a52de9fb19818a61e4`  
		Last Modified: Mon, 14 Dec 2026 21:35:45 GMT  
		Size: 27.0 MB (26984503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bd641fcecfdb77e63b3f4697509945802df417ba6ddc8c0f9b0f2c059989f8f`  
		Last Modified: Wed, 16 Dec 2026 02:36:30 GMT  
		Size: 7.0 MB (6950317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa786b1317a777e4206af9e37bf986a13d1e37195ec8d0cc78c3e4a2297bd2b0`  
		Last Modified: Wed, 16 Dec 2026 03:29:27 GMT  
		Size: 42.3 MB (42313765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3b289f6acc869b810949899b014cf455d64ad0ddc214239eb8a6469ad3fced8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5839293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36ba58624e0a01a2e56b2ba5012b79bf2f25ca839bf8db1fc44ce59434b6aaea`

```dockerfile
```

-	Layers:
	-	`sha256:38fbc8b60407f8b789b150f1b6f9a1110b6c6a0d4c7fa89a4b772e008b6fd74a`  
		Last Modified: Wed, 16 Dec 2026 03:29:26 GMT  
		Size: 5.8 MB (5831949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6724de618cfd4ab57d7fb374eb7f77c4bd017fdc2779b6e8b5d062a4d0fd91f`  
		Last Modified: Wed, 16 Dec 2026 03:29:25 GMT  
		Size: 7.3 KB (7344 bytes)  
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
$ docker pull buildpack-deps@sha256:4485ab8cb1ce96a3eb3b0b7c298a45ddd2074698a311ad0a4c9b9094f5847d09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.2 MB (89246609 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fcf7c8f1a6744a4f734ec9a00dc81ddb384d315f8c38183141232e52eb6d72c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:58:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 07:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:486ddfe0d351f2fa4ae4d8cbf37a7938cb1a3ca27860177f01ab1e4fb1884d32`  
		Last Modified: Wed, 16 Dec 2026 03:58:48 GMT  
		Size: 8.1 MB (8124333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9a9a4e7273c9211bdf38e25fde919cd93de22c70e4516776b803ae9a915ba12`  
		Last Modified: Wed, 16 Dec 2026 07:19:55 GMT  
		Size: 46.3 MB (46291283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:81b595766c39f67430a44d072f17b50bc17096c9cd14a3ea8036493b191a8cb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5845826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef527a1ed38ec1a2924c83dcd1e734b8d65915e70e6f34d8874a2c7cb02f9cd1`

```dockerfile
```

-	Layers:
	-	`sha256:5e6c6e4eb11f0cb52a76b2b1902addc06405c35f988b77222d55575b3cd34933`  
		Last Modified: Wed, 16 Dec 2026 07:19:54 GMT  
		Size: 5.8 MB (5838513 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8b2a3fa31fa8d59fff725d5d0d720864bc92cdddbe4048e409cfa6db610ba84`  
		Last Modified: Wed, 16 Dec 2026 07:19:54 GMT  
		Size: 7.3 KB (7313 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:a9fb8cf3ccb5b2903ebc5bc835fb4d5621deb62f0ae483a95190bb91568c5062
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.0 MB (78969286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b27e17c4fb5c38afd0a67ada0bc44f0704e58f8b58547bba06aa211a02ea68a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:25:44 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:25:44 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:25:45 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 21:26:22 GMT
ADD file:9df05b520497eab31aa04e9efbcb1a9706ece27d7914d3ac3b8dd9c5504e8b13 in / 
# Mon, 14 Dec 2026 21:26:25 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 18:54:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 20 Dec 2026 08:41:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:efc888c63f6f5375be71e5281173e84a8141a358df54135e85482b249b4718c7`  
		Last Modified: Mon, 14 Dec 2026 21:35:58 GMT  
		Size: 27.4 MB (27425117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c85bc25dee5e90c928209c11810d4727e11f92fc31a0f819cc8899c26f0ba635`  
		Last Modified: Thu, 17 Dec 2026 18:55:41 GMT  
		Size: 7.1 MB (7060026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8658eff9aa05ae74795bc37c8c9d44504baabb56ed0c5aeb671c0615bba102ab`  
		Last Modified: Sun, 20 Dec 2026 08:44:46 GMT  
		Size: 44.5 MB (44484143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:dadab4dbdd3cf9549963b258af63c737f747cc50bdea1b4aee1da39dafa1800f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b211927b1f928437a37c740c7a8cbd5a7903018c19078b31e91b78eb355e107`

```dockerfile
```

-	Layers:
	-	`sha256:7cec1ee0e84a3c21b3be42667d7971745a2572fd54692d7a673fa980735b4142`  
		Last Modified: Sun, 20 Dec 2026 08:44:40 GMT  
		Size: 5.8 MB (5821755 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1810c85e3ca1cfddf3e415a945fffc51287d8d05a30bc611579606548b9466ab`  
		Last Modified: Sun, 20 Dec 2026 08:44:39 GMT  
		Size: 7.3 KB (7313 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy-scm` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:28f251858c8d0464667d33093a2e5a3c51f2d87f1712fc565d3d161e9d21a0b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.1 MB (77138948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dba5f464de4cb6addb337f17ebcf1c9bda4885022af9ce709884f54c63f0e18`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:59:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		wget 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:25:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3315e9ad3d872b18ed03620f088eccb1dffeef31b23711ea721988ad048b52b3`  
		Last Modified: Wed, 16 Dec 2026 04:00:12 GMT  
		Size: 7.0 MB (6961425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e21a51cdc734d27349dd28da873b2d35e6ea7f47bc025d2aa83d1677f43062cc`  
		Last Modified: Wed, 16 Dec 2026 05:25:25 GMT  
		Size: 41.8 MB (41830040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy-scm` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:64d01a9b8468a13424ae5eb073fb709506d19a75275aef0c56bcbef9bb5c5462
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5838869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccbb7def096d76717802408f96c868146c3b276e01efd58c3ed25f589f321931`

```dockerfile
```

-	Layers:
	-	`sha256:c55879d1eed29c571b03abcffb2181d75b1c181463419909c2f3805e915edd35`  
		Last Modified: Wed, 16 Dec 2026 05:25:24 GMT  
		Size: 5.8 MB (5831588 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae1a9f329c5fb0f98479298568ba8eaf67f7f012fe93b91d96d0d94ec26fdf8`  
		Last Modified: Wed, 16 Dec 2026 05:25:24 GMT  
		Size: 7.3 KB (7281 bytes)  
		MIME: application/vnd.in-toto+json
