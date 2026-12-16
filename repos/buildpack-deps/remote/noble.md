## `buildpack-deps:noble`

```console
$ docker pull buildpack-deps@sha256:a0d10ee2f90330d0edd3cd4031828cae6c68b40b1b735b015e99481dcf91a2bb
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
$ docker pull buildpack-deps@sha256:95775b359277925d6ddb41faf9d36b86c56d7f5c1141b80bb8107be119e54c5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **271.7 MB (271707275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3449eb322b3f42446cdf2156e2aed03e9e74d8e712bf5534ff547721484ef75b`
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
# Wed, 16 Dec 2026 04:32:00 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:ba25052cd80ef3ebbef931cf4ef98c00d532100bdadead4a3bc7682bc3dcc140`  
		Last Modified: Wed, 16 Dec 2026 04:32:33 GMT  
		Size: 182.9 MB (182941199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:148aa1ccade9a5e42ef39a5be4820c7087a7af76d0d325c896d67afc78e4d013
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11456868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3417d4ae57b13c2a5ca3061ae130155859e5ad4f22b2889280e46b7be91e79d2`

```dockerfile
```

-	Layers:
	-	`sha256:41fc310ea6b93f45fd68ba538b1d284eef9a47acad39eb8aea9a18983765d52b`  
		Last Modified: Wed, 16 Dec 2026 04:32:30 GMT  
		Size: 11.4 MB (11446650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12701fdbe79e18f1e248ee8d941c684c93d33b5830629298eb1e9f29a1efa897`  
		Last Modified: Wed, 16 Dec 2026 04:32:29 GMT  
		Size: 10.2 KB (10218 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:63d689dff1aa3adbe547a47826da41fc1c8f61220706a7684c6a1018f666ead0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.8 MB (236802133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed226fba54873eec3db39203c8513024daae04ad4c209a36b7ed4d72f8f3546`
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
# Wed, 16 Dec 2026 04:23:24 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:bb2ea9df49ab4f39bb77d93b73cf532101237dabcb0311147d3c9e6bca0780cf`  
		Last Modified: Wed, 16 Dec 2026 04:23:53 GMT  
		Size: 148.2 MB (148202350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a632900cda4c016dde0d9355fb4883ef4e6bd4969a737849ebd5f917230241b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11246655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65c7dfd66410372719609db517cfe94e906efc61c5d6eaf354c831f54bbc7d27`

```dockerfile
```

-	Layers:
	-	`sha256:1ab84e60363cd4b5b447a73ca1b4f46d0c63255d359fd329302962428ecb65cb`  
		Last Modified: Wed, 16 Dec 2026 04:23:50 GMT  
		Size: 11.2 MB (11236373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e26a57edffbd4fa290f9bc7b7f430219dcb45d801efeb9d9ff7d8bf510fe29`  
		Last Modified: Wed, 16 Dec 2026 04:23:49 GMT  
		Size: 10.3 KB (10282 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:b3586f22bb92f51ade030295de2ac89593ce0ef744dfcaaeda40b1d8c8da233a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **267.0 MB (267003230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ce8a920ccc55d8849d1b494ba45900349b54834ac91a1dbce109fe97d921f75`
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
# Wed, 16 Dec 2026 04:50:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:b40b42831aa324ac5d615c4671272972c041594d816bdf7675988a4f7c65f063`  
		Last Modified: Wed, 16 Dec 2026 04:51:23 GMT  
		Size: 176.8 MB (176832986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c46891b53ef11139e5a63110fa84ba44a9a7eca63355662cb3e480c05343fe6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11477930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d02fb7a1ae4a79fe46cd50f863cee49c944a2b7526fbf8a3b5c1c76dc25a7e21`

```dockerfile
```

-	Layers:
	-	`sha256:747b1dc7488abdb82e9cd992e2e353ea13ea516aba6a46d4533f7ca354b6d267`  
		Last Modified: Wed, 16 Dec 2026 04:51:19 GMT  
		Size: 11.5 MB (11467632 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3301594e1058b417b2233cb154fd097ce0d8dab1295b388a0278e8dac5b10fcd`  
		Last Modified: Wed, 16 Dec 2026 04:51:18 GMT  
		Size: 10.3 KB (10298 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:3ff990449c0775abebf3beceab981e8ef12e3afd66d65cc4b60a582f8fab22c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **293.1 MB (293052888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b75f0b7bae8487cf1fddd26956e7180c374885f8b57af2aa98621ff9a2a63271`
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
# Wed, 16 Dec 2026 11:32:31 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:2cc2b7abf9bd0c63324e92bbd9d3035afbe9afee2033d0dc6db1cc02c11e4480`  
		Last Modified: Wed, 16 Dec 2026 11:33:52 GMT  
		Size: 189.7 MB (189652946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3831fdd81f8a911eb615e519c70324d329f51c0739afb9b66344e8f465c3316d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.4 MB (11423728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c4a01ad5620a98dbb47df2653d93dd981a5867b811414c6677dd9c532752c88`

```dockerfile
```

-	Layers:
	-	`sha256:faae1a6afc1a87d00d67586fe71cc3fe8811e31b40e91dcb51ed8556f220eaf7`  
		Last Modified: Wed, 16 Dec 2026 11:33:48 GMT  
		Size: 11.4 MB (11413478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f94e29407636b167f87d09a8a30f8b2e1d484f52a24c3deeaa235056f9dd6f7a`  
		Last Modified: Wed, 16 Dec 2026 11:33:48 GMT  
		Size: 10.2 KB (10250 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:3ff63359c8dfa6dfd846d8f9294534705bffb6393529bf17a90e97d169cf83cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **335.8 MB (335831974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e86990176f6f17c855077094530d6bc9a2c07b931574b7a4f74509b95848bed5`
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
# Sat, 05 Dec 2026 13:27:58 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:242281c40ac8f428b76347fc974cbf0671cfb0af16933a33094f3a39454e8d86`  
		Last Modified: Sat, 05 Dec 2026 13:39:50 GMT  
		Size: 234.4 MB (234389954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:012fc901a5e9080cd7b3431da18f96d7266ad0c7ee482e8a74d5ad0995264642
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a06f69198cb9671feb1356bf439607b8255a304741b9c9254a57b7bf5f072657`

```dockerfile
```

-	Layers:
	-	`sha256:e80cdc1cb678a1022c4418f3ac197d5eef4ab3b8876752a0b1ef112c46984273`  
		Last Modified: Sat, 05 Dec 2026 13:39:16 GMT  
		Size: 11.2 MB (11191521 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43f9f6385ff318077ed29cf1bdb1fc67b2a6fb03577c4b2028257d4a8ca15988`  
		Last Modified: Sat, 05 Dec 2026 13:39:12 GMT  
		Size: 10.2 KB (10250 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:noble` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:11e291c8842196574dcb00851b7903c298942f754cfd594b938ede623774a5f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **255.8 MB (255803423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8607be5731c0f191a75847d7959be7ca834bd3440378df9524fc0a70446af56`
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
# Wed, 16 Dec 2026 06:20:39 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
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
	-	`sha256:75cda7c6e9d0a3b69f86d405f026bfe2ba34706a3ca0b0cf50681e3a142d8cb6`  
		Last Modified: Wed, 16 Dec 2026 06:21:22 GMT  
		Size: 161.5 MB (161480253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:noble` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:79a5f807263baac6dbe5c98ace4ee9e211833a463feeb185f34fd7b22272855f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11262651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c6e5409c47cde77c8f323165c4ff89b1fe52abe68a82ef0428183ef64c53703`

```dockerfile
```

-	Layers:
	-	`sha256:b8d918f2ecbcf92e457480cec121e44cbbeefbbb602b72246a8c1c51a9bc89d9`  
		Last Modified: Wed, 16 Dec 2026 06:21:19 GMT  
		Size: 11.3 MB (11252433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f0cf4665bbe78569880bce4657691427dcd0ae107fe4cf8c7ea4b472e8b44ab`  
		Last Modified: Wed, 16 Dec 2026 06:21:19 GMT  
		Size: 10.2 KB (10218 bytes)  
		MIME: application/vnd.in-toto+json
