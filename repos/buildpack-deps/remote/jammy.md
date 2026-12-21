## `buildpack-deps:jammy`

```console
$ docker pull buildpack-deps@sha256:222f1e60e65364f1cc494aedd1dee4ae0cf065d158d9f5e7aca0e72d1be82f2d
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

### `buildpack-deps:jammy` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:a8defd40245c56cd971a712b453182fa99ca60dccea23bce2029116b38dc91d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.6 MB (249573378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e96e97611d7141b31d61033f0c21f6bb85a4ec36cfae2e295d85e76f7e27164e`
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
# Wed, 16 Dec 2026 04:27:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:aa8e66a08d8880e99b1ec55ffed1f484b1db21a4f236592bb8676c89b5a46532`  
		Last Modified: Wed, 16 Dec 2026 04:28:25 GMT  
		Size: 173.1 MB (173106944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a954379cac6849575691999350641ec29007ef9e88ab42d96bc7f28cfddd293e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.0 MB (12032394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7537afc9a572e15818ff3ef27db5115dfacc0f2e3cbb8396ac488a6e8397d419`

```dockerfile
```

-	Layers:
	-	`sha256:f9da25db3a8ee261607adfa25c92de43a2fe667cb4a56dafa1d6209ba29eace1`  
		Last Modified: Wed, 16 Dec 2026 04:28:22 GMT  
		Size: 12.0 MB (12022157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b011709cbb6c31974afad6451039b392eba8a03dee89918418d61b71c85318ae`  
		Last Modified: Wed, 16 Dec 2026 04:28:21 GMT  
		Size: 10.2 KB (10237 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:54df0426cf0243d612138e40b61051a61e685f1256d46d8ac00b93fbf7b5865b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.8 MB (216810097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7954d6df3eb241d242d95e632582acc50eacdbd1ab261eb2f715b0f39d22cb9f`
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
# Wed, 16 Dec 2026 04:19:21 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:55e4c1749d0aedf5a13b5a8843f69933af007372da15733d5c8508d9100ac965`  
		Last Modified: Wed, 16 Dec 2026 04:19:49 GMT  
		Size: 140.6 MB (140561512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:477acb5dcb90a40fb2a17805ef00e502cdbbd14767abb6b124c337c35357746d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11815973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa8dd48a2467a1b64d83ef548d3ffb825f19a3f0fa2dfdc3bac0df43cadd5156`

```dockerfile
```

-	Layers:
	-	`sha256:9aba354b949a57a859a0d4b6171936a0aeed7ae45ecb2799abf93adf7deb8afc`  
		Last Modified: Wed, 16 Dec 2026 04:19:46 GMT  
		Size: 11.8 MB (11805672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3d4b3f5956713acb684dbd3f67e86a130371a8e35ea38e31c9e5ba51bf2fb9e`  
		Last Modified: Wed, 16 Dec 2026 04:19:45 GMT  
		Size: 10.3 KB (10301 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:e3684634e32afbc20e79d4da054ed51b6d259f68e7f4e2396462320ceda1bc04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.4 MB (243382851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83e173da541918373d477f98965662b3c46544807f9c9296bea20fc9fabe8833`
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
# Wed, 16 Dec 2026 04:50:20 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:f341a95e43d81d2044654f24279b081e0e6e61328705a13c76c3cef48fa5615a`  
		Last Modified: Wed, 16 Dec 2026 04:50:53 GMT  
		Size: 166.8 MB (166807632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:e1495d768b2d2f5c156f4dcb5d2b2e052c92cf7c60c6d5b048f3c8df038a210a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.0 MB (12028141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbdc03f1064fec8d6e56c897b2ddfd26c505133c17badf3e22b88dc7b31a2168`

```dockerfile
```

-	Layers:
	-	`sha256:f071d3c4f2cfa97fcc3ae6b349c13dce844024c457e2da9b7aaabc0a372ffdb3`  
		Last Modified: Wed, 16 Dec 2026 04:50:51 GMT  
		Size: 12.0 MB (12017824 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f86befb06a0b7d80e40fd0d3496687b57ab5c060c59d67bcea25ca8b90e77428`  
		Last Modified: Wed, 16 Dec 2026 04:50:50 GMT  
		Size: 10.3 KB (10317 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:73c730dedbb1c0a10d36d3e7fdfafb7474466fd32dbcf1e6ea05f1d79cd1e4b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.7 MB (272745309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72d93c8b92e6e6edc90eec05b98a4f5a0444c57cd05fa4a0b741e55c3c915ae7`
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
# Wed, 16 Dec 2026 11:32:37 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:2e8f9cf7e5662599ab2f11f477b17785d2189adc88742302e3c46194e6159d08`  
		Last Modified: Wed, 16 Dec 2026 11:33:52 GMT  
		Size: 183.5 MB (183498700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:f9b9821e7ed7285cd08a87dfdc85988b1c7252668ffc294008e1972b0c44b08b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.0 MB (11991791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78afe74ef402ede90cfc13720512d6ba4fed40459abc14468fc5ce423efc79c2`

```dockerfile
```

-	Layers:
	-	`sha256:19bf90674c6e43afb416455e26613fcf639015a5809389435ab1f997c8a8d921`  
		Last Modified: Wed, 16 Dec 2026 11:33:48 GMT  
		Size: 12.0 MB (11981522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc2725a31897fc611ae21b2ce9ee7342334e31f18b0a459aca28c29d82b598aa`  
		Last Modified: Wed, 16 Dec 2026 11:33:47 GMT  
		Size: 10.3 KB (10269 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:39a027c564deac502e173c56db8b361d9dbea110af039e5f570df10f749bf0b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.4 MB (278445331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aa9006d582eb023ef2564ec69e03664dfd7ba2f120453567c794a88a935de02`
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
# Mon, 21 Dec 2026 01:24:37 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:fa914b21ca565fd153e59d06c985ddd886eeb424690eaba43176f9a427827c37`  
		Last Modified: Mon, 21 Dec 2026 01:34:31 GMT  
		Size: 199.5 MB (199476045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:95f6c0e3b268a8a33ae34b8a8a8dc3911f345e2d4c9e2c375f92921865e5d05d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.0 MB (11965923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb997f4fb65ca1ef9139bd3056174c64296d52d783343d25b4ec4c1df32f02cf`

```dockerfile
```

-	Layers:
	-	`sha256:4512f5e0172251f207c74b15f89075b0ae0318912f05a669ee6e9f938255f4a3`  
		Last Modified: Mon, 21 Dec 2026 01:34:03 GMT  
		Size: 12.0 MB (11955654 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a71630aba7671411c704b573c740fcda47c782844535c4723ae7967f849e3d6c`  
		Last Modified: Mon, 21 Dec 2026 01:33:59 GMT  
		Size: 10.3 KB (10269 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:jammy` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:87d024a357ecf653bd068e515b4e24847fc90401da22a41876820c3df0fc4c6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.9 MB (225901080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e9e7fc9423cf56e51f70016ad909a399b83501795a33d7ecab7a10814170396`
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
# Wed, 16 Dec 2026 06:20:37 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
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
	-	`sha256:933c8d2537fe21a1de064328685d5cdceaac7f684ba3b75d90bbe2dd07954301`  
		Last Modified: Wed, 16 Dec 2026 06:21:15 GMT  
		Size: 148.8 MB (148762132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:jammy` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3333a869df0495012769d7257b1b6d89193d3c9fb1f311f32f2b5f6eb201aba7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 MB (11842035 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62bb271ab6565aa1f29c79853c399e3e39c29bc1e3f3e99d77fa05f73870bea5`

```dockerfile
```

-	Layers:
	-	`sha256:f88a93aea2140021e89d49b93092a899acf99f24cc2aeb21f15dd3e62b0dde9f`  
		Last Modified: Wed, 16 Dec 2026 06:21:13 GMT  
		Size: 11.8 MB (11831798 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06dbb33ee335fa83e584d374e0eb294818d787063804ec89568970e4290c365b`  
		Last Modified: Wed, 16 Dec 2026 06:21:12 GMT  
		Size: 10.2 KB (10237 bytes)  
		MIME: application/vnd.in-toto+json
