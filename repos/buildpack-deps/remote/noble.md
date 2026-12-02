## `buildpack-deps:noble`

```console
$ docker pull buildpack-deps@sha256:170ecb1a2d2bfa99b2923a66d78218a26cfefd0e855a5dbb1829b59105f00ecd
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

### `buildpack-deps:noble` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:c00fb298d50fcb532cca380f15748f848d27826fafd45a28ce0d5d8ed0db3579
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273705934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8699e95b8026edf83cdd8904d5b6ff4a9ec08a807db05178cb1b1481c22524f`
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
# Wed, 02 Dec 2026 06:13:25 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:2d7f7aa6943e7b200c4f703c61de871c4908e777ba9c56c8efcd49672019c99b`  
		Last Modified: Wed, 02 Dec 2026 06:14:01 GMT  
		Size: 182.5 MB (182507792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:31b72a39c73d7d449c79075b57ae0109f7df950b966fb94635746620aab22322
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11238550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ab221c421b0f2ce96395037abac644c08ad9a1e0c14e57247f7e57a7c1525d7`

```dockerfile
```

-	Layers:
	-	`sha256:e64cee5a804122e30c01e085d6c9af543e9611771f6f570db87bde47bf7a04c8`  
		Last Modified: Wed, 02 Dec 2026 06:13:57 GMT  
		Size: 11.2 MB (11228409 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc00de5285fb909c8fa86b3951470a86901332f7ccfb1832fa198995f408a9d9`  
		Last Modified: Wed, 02 Dec 2026 06:13:56 GMT  
		Size: 10.1 KB (10141 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:bcb318fa339de53996c3cb7a78cbcfa066f4c9b03a2a7b2f78fc6e8c9350d74f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **238.2 MB (238201764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1df2336f2cf3fa0dc2384f10a1b2e89f9031904c9ae755f5a8ac8c97bb2471ed`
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
# Wed, 02 Dec 2026 06:13:40 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:d2ab15e8f2959ccf0150c4116032006a13a1630f05c21ab5c7cfb2457f3109f9`  
		Last Modified: Wed, 02 Dec 2026 06:14:09 GMT  
		Size: 147.8 MB (147787610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:639d7842d8d5963a2a7477f7d662afc7db9972a4866e8a6691b330e0a0b6769b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11037280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2eea38c45952790bfe3f1e008b44b9825b2537a464e4b720f7572bc840fee3aa`

```dockerfile
```

-	Layers:
	-	`sha256:cab9b1ad56fddfdf4bfb765150bce0cf1e178f4923e01857acb06f86f9a9c26c`  
		Last Modified: Wed, 02 Dec 2026 06:14:06 GMT  
		Size: 11.0 MB (11027075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:116c9940949f0b05dd13fdac0d94c0e3b07159b0167b66585a15911fc777a27e`  
		Last Modified: Wed, 02 Dec 2026 06:14:06 GMT  
		Size: 10.2 KB (10205 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:93f942757916a727993532798b93b46c59538f84bd04ed51796270b31b0bd3fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.4 MB (266443269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a32c77a3ea6a635ab81ad4ab243194353cbce9079a348185a287b105d438604`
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
# Wed, 02 Dec 2026 06:52:13 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:aade6e3f53e945e5dabee1790157ce8796f74d5b9ad5315eceb785d72e9b5fc7`  
		Last Modified: Wed, 02 Dec 2026 06:52:47 GMT  
		Size: 176.4 MB (176398316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ef770bd18d3f11e66447e823c0f7ea05f6e6883449b2a716737e92db80b69f1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11261086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:923963f4042ed2b22cb160e5e1905fe6ba6f1dfcb4c8022620e2b16663fb846d`

```dockerfile
```

-	Layers:
	-	`sha256:d89e7714ca610fee7381566297eb530c58c8e17db1fa7ce745a5e3dc888c360a`  
		Last Modified: Wed, 02 Dec 2026 06:52:44 GMT  
		Size: 11.3 MB (11250865 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e781bab47ba1691464c3af298416d032797c75998bb64e0ceefb4213f4b8cf1`  
		Last Modified: Wed, 02 Dec 2026 06:52:43 GMT  
		Size: 10.2 KB (10221 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:d3b5a0ff5d81ef4d19babde9ca3f887660e4bb1ef6405de875c21eb2776812d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.6 MB (292637277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1271639be6cd4775d0359bca9a69da307ebd53c3d8ed6d28641d877b48f75cc5`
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
# Wed, 02 Dec 2026 08:49:35 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:a6fb174d7fbd86374a377eb5aef7bd10898d52d5ba82dbb63683d31c34718421`  
		Last Modified: Wed, 02 Dec 2026 08:50:54 GMT  
		Size: 189.2 MB (189171357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:5f88cb8240845054cec3b90fb2259213a1d802868f644d19fb006ee54538182a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11208457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c444e5b6c8c80922b49d89b7a955c3c82c23fe77d7347649ec7deb2f1f03fd31`

```dockerfile
```

-	Layers:
	-	`sha256:d9940ba5ec069494d6d58c9e747b038f40cc723ba73dd61b13554b8767c8b024`  
		Last Modified: Wed, 02 Dec 2026 08:50:50 GMT  
		Size: 11.2 MB (11198284 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:092aff3a9cdabfe1d8c2594883d5078440e99d68e6287d206db39ad3ce559a8b`  
		Last Modified: Wed, 02 Dec 2026 08:50:50 GMT  
		Size: 10.2 KB (10173 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:421558e4243092163fe86268c95014447d5a8d3cbc0e4b6f9351facc1c301f3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **337.4 MB (337391361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68148f209dfb9c922c9f4109c2282841dafc202bab6d66cfa511694b7b0df8b4`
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
# Fri, 27 Nov 2026 01:40:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:26:48 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:f106845a2a8fb1ce4a984fa5907effb4f7cd51ca41dd39a7311251e3dedb9bcf`  
		Last Modified: Fri, 27 Nov 2026 01:43:03 GMT  
		Size: 53.9 MB (53923228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:779ce9a4d061043b3541d113e5c826b9282c116310b8f0847729adee8485e605`  
		Last Modified: Sun, 29 Nov 2026 14:38:15 GMT  
		Size: 238.1 MB (238092404 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c77090798f406929cc3c03697e97bba899a1b62f847436f540c48f6b9cca2ee9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11206851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:273cb33aadfeb8dbe1ec2419c9f57d029d20c8711335d0ae5b2e22c1f5d921c5`

```dockerfile
```

-	Layers:
	-	`sha256:b6ec7329dab8f246d992f598057e2a14db7ea250af7546fbb40b4f12ed3fc961`  
		Last Modified: Sun, 29 Nov 2026 14:37:40 GMT  
		Size: 11.2 MB (11196678 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c0b291ea3280e213c9c86d7b3196b6701ac5ec2cddf50057a47e9722fb1c218`  
		Last Modified: Sun, 29 Nov 2026 14:37:36 GMT  
		Size: 10.2 KB (10173 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:f588333c10e7a9701798aaa5f301a20d5a9b2a19555496560d8d5cef33ceed13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **254.9 MB (254850906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a21c27eabd94a46fc91a05e7f3ea94e4da68f324c7ad382223ed04fe6e7b8f86`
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
# Wed, 02 Dec 2026 06:12:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:2e1f5ddf063e5c7998bd7055f27d9ba35056c6007e2d58e9b95e078fdaf3ac65`  
		Last Modified: Wed, 02 Dec 2026 06:12:58 GMT  
		Size: 161.0 MB (161017101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:99d84daa73e52b1c8ac116cdadabeb90df1a0f2d5cf30d92f8afb1aaedbf07e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11052280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59da24a94e969096a478694d0248975569dee7024580ab6e859c4d56fc618221`

```dockerfile
```

-	Layers:
	-	`sha256:30eeb5a4b5da8bebdf8bcc27060d9985fbab1d002ed65bacb84e7707f39a459a`  
		Last Modified: Wed, 02 Dec 2026 06:12:56 GMT  
		Size: 11.0 MB (11042139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c737b086d647f1fa8e8dc1c2d51b4e7d641716fdcb89e067595bef76597163ef`  
		Last Modified: Wed, 02 Dec 2026 06:12:55 GMT  
		Size: 10.1 KB (10141 bytes)  
		MIME: application/vnd.in-toto+json
