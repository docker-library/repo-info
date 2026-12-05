## `buildpack-deps:noble`

```console
$ docker pull buildpack-deps@sha256:eaa70303a8e0629987cdd86d5818dbcc04898b5277cecd5f2ac6a5c0b802d56c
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
$ docker pull buildpack-deps@sha256:e7c1127bc05aef9c25df6220f117b77e22ddc366743b872d47d91932b85223d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.9 MB (278915071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:671b33ac2e5bfe86beafdf45a320d33e9a70bd30ef2aca19beacbd0add96423a`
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
# Fri, 04 Dec 2026 21:38:52 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:742e2ee9dd37406bcf7a16c8c053e4193dbd926e6572596cb49858f2967443dd`  
		Last Modified: Fri, 04 Dec 2026 21:39:27 GMT  
		Size: 187.7 MB (187716929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:ba4eadb6742e06d839dd3df483ab91c1be73ed9bb3ee0c780091db7160ec55c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11238627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2ce74e8c6d5b48b2cfdb263b341c84f570bd46f86207908880118683aa255b4`

```dockerfile
```

-	Layers:
	-	`sha256:1c86588153287f4a0e151a4b09cb9ecc6db09d06210bb2ba51369b13365c5e43`  
		Last Modified: Fri, 04 Dec 2026 21:39:24 GMT  
		Size: 11.2 MB (11228409 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e264ee00c685c6d37eb85661cc7f950417b66cfaf6eb54cf22892b51d9eeb1e`  
		Last Modified: Fri, 04 Dec 2026 21:39:23 GMT  
		Size: 10.2 KB (10218 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:04ac2d43f7dae6643e0b7781820f4b6a3e5f943fe412e6526b99e0285c1d1d1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.4 MB (243437963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fe0a2bd3506021a3ad4d2db4faecccef4d324d4e0f74bcd9ed47d8877753c7a`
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
# Fri, 04 Dec 2026 21:37:48 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:3cfc8d619206d55551814b85a1cf8373f740d4d5325ce5e1593eb47790e742ae`  
		Last Modified: Fri, 04 Dec 2026 21:38:18 GMT  
		Size: 153.0 MB (153023809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:7c92fa0e6e5fec7803af215906b1865ea0023589d8a1980d26824cf3849fd037
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11037357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f230b0368527d7560808c957a6e381fda290389e1e5f1117889ed25e51dc1eee`

```dockerfile
```

-	Layers:
	-	`sha256:93ffd55f985851fa08404f6e80a0f5f1e7c588dc69a74159f603403e9633bb59`  
		Last Modified: Fri, 04 Dec 2026 21:38:15 GMT  
		Size: 11.0 MB (11027075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4aeca3377e19f7c8da81684313565ddc998403f616dfeb7da6c9d4f62e770d4c`  
		Last Modified: Fri, 04 Dec 2026 21:38:14 GMT  
		Size: 10.3 KB (10282 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:ae04d58a8e5517c86dc034f07f732dfb142e8952e1299be1075cff05a2683e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.6 MB (271564865 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6209d6922aa65dd02c66aa6a3b79313b6141767e5e02b08254b9c771f5a71db8`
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
# Fri, 04 Dec 2026 21:38:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:6e3cec04aee37c0f714070fc55139254f07e8c0cc24c8855fadd62ef62e04692`  
		Last Modified: Fri, 04 Dec 2026 21:38:55 GMT  
		Size: 181.5 MB (181519912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f424b01b25ab3410278065ef455247be7636fbdae2aabc4f7df3d1fbe67b455f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11261163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55dbdfa4613a7d6242fdafde7de21e0a9934f7e130f1a5fed1689aaabc144242`

```dockerfile
```

-	Layers:
	-	`sha256:edfe0796635f7699a537c9ceed8b1c6e5a35b6f64113b6dcc4e8745dbb112d32`  
		Last Modified: Fri, 04 Dec 2026 21:38:52 GMT  
		Size: 11.3 MB (11250865 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fce6ad324ae091e1206716f53e3eb4dcdd401e6aa14de69dde3b20f62f3e038`  
		Last Modified: Fri, 04 Dec 2026 21:38:51 GMT  
		Size: 10.3 KB (10298 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:33fb3647d8e8abeb6791a690314772f4a25f8941666093d746b301a491797f14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.5 MB (298538531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d9cd2f84b9d773fade53b2be52afec47da26037a255d7ca7999fe87ee6a6549`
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
# Fri, 04 Dec 2026 21:44:22 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:b652bb33d8e1a696184f37a4a505d8b990296807905b154160a39d6f20cfcc83`  
		Last Modified: Fri, 04 Dec 2026 21:45:43 GMT  
		Size: 195.1 MB (195072611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f48d485eb5e8828f1a207d0d01e05bf42ef14ce5639f33f8b6106d2c86aab99e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11208533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c523e0e1cdfaa88cdd123436b61d043473420a649a98e99303108a83160d370`

```dockerfile
```

-	Layers:
	-	`sha256:98224253a74fde1289b911a401e46210a39093e7570a7b84db670520828aaa91`  
		Last Modified: Fri, 04 Dec 2026 21:45:39 GMT  
		Size: 11.2 MB (11198284 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56b59d878b1d0c5b97d69002113d359b1a32ceae99b2aa334ac904fd7cebd8a1`  
		Last Modified: Fri, 04 Dec 2026 21:45:38 GMT  
		Size: 10.2 KB (10249 bytes)  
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
$ docker pull buildpack-deps@sha256:be384206c68392a353380cb029d95bf3447b7c40318e14a80647e1f95dd74d4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.8 MB (259814496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dba5b644c79d8c5e07d50cddaf437b8e7f203158c05926f108d48be151d45886`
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
# Fri, 04 Dec 2026 21:44:09 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:458c5d6f90afb3ffa1878124113eea0d4e1bac8fc40303807f1686bcf4a66f6b`  
		Last Modified: Fri, 04 Dec 2026 21:45:26 GMT  
		Size: 166.0 MB (165980691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2bdc38a789654375dd19b4789bd014d06ab83b3554b7cb9d29e17be6d6873e61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11052357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:631a3cf4d67d30912d867aa78ed9db363ee30f18072c74637c6f7ae72d75915d`

```dockerfile
```

-	Layers:
	-	`sha256:732e266caa02ec590d1ac8db61a288844b545a931b571ceb4174f8aa8a5834f4`  
		Last Modified: Fri, 04 Dec 2026 21:45:24 GMT  
		Size: 11.0 MB (11042139 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e61ae4f4c78aecbe338db21170ea7bcc9af2ef5612ec8b492361cdd5a23d7a98`  
		Last Modified: Fri, 04 Dec 2026 21:45:23 GMT  
		Size: 10.2 KB (10218 bytes)  
		MIME: application/vnd.in-toto+json
