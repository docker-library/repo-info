## `buildpack-deps:unstable`

```console
$ docker pull buildpack-deps@sha256:703866f62e631f3ba1a37c995cc6d908361933826015df289f240dac1a372833
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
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

### `buildpack-deps:unstable` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:a0c3a5238f272ab3ffddd8a1f17abc5558a192961c33dbf1be5ec63ad0defa91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.1 MB (378073166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae9dbd382a9cec32120ce695eea05a85bf3b0bce2b08a041ee394e08d118a921`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:40:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2deca5030d2601c7144ba7609f40fa0c7332b838e7648392903edbf4beb293bd`  
		Last Modified: Sat, 19 Dec 2026 02:40:55 GMT  
		Size: 28.6 MB (28637715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15a0a387f2db902ed30009853a2a36f894fb880f41f517b9c1f424f0dd23c1d5`  
		Last Modified: Sat, 19 Dec 2026 03:26:35 GMT  
		Size: 80.3 MB (80345647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0754529041ade6429fc57450536342d8cd9cf116e99a90c82e871c59a1191b2`  
		Last Modified: Sat, 19 Dec 2026 04:16:01 GMT  
		Size: 216.0 MB (216049592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:2b82ea7826b605226715ee981095b83db46f47213751a26629786d628d2c4a94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17249505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fccf5f34c7259077311a36d332603fe4ce97e123353b63c2b820dd7ac147f73`

```dockerfile
```

-	Layers:
	-	`sha256:29eb4dd8a4b2a61713592d6bdea3076fd54e703cba050a4cf06bb697c70e4316`  
		Last Modified: Sat, 19 Dec 2026 04:15:57 GMT  
		Size: 17.2 MB (17239291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:36b0b6487b132b72813d0f689ddee73295959f561ad336057f5ad75d1c9989c2`  
		Last Modified: Sat, 19 Dec 2026 04:15:56 GMT  
		Size: 10.2 KB (10214 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:54e54de5c9ea59f151eae320754d921699893422cb825f3eff00d8a186596e94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **311.6 MB (311568450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f9274a8939ecefb67636be245ed216769cf5dbe24e5ea00ec76918520597ddb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 03:19:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:14:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:642d476496107101bda6442502806f1c2144664d095e239a31b1b004dae83a87`  
		Last Modified: Sat, 19 Dec 2026 01:15:18 GMT  
		Size: 48.8 MB (48810108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3028dd6a8bae14733bfea0e74e6a6ec02aff80e778af770ab5c57289a5f7ccd`  
		Last Modified: Sat, 19 Dec 2026 03:19:27 GMT  
		Size: 25.7 MB (25705954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b537caf9522948044f8c830a52a8afc90009e21a13e3cb10c05ae011cef09c`  
		Last Modified: Sat, 19 Dec 2026 04:46:51 GMT  
		Size: 73.6 MB (73607625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3573e6bd46e2dd7cb8004bfec344166e7fa03dc2f5c4ba74c07c27bfbd10bd25`  
		Last Modified: Sat, 19 Dec 2026 05:15:13 GMT  
		Size: 163.4 MB (163444763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:9c77f1c1678315cf6f9d9da9de8caca321e35455697064f49853166c68994882
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17023814 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c178b2c33a4051b22a09334880a3350f243497285a63b73698cd22ebc7a601c`

```dockerfile
```

-	Layers:
	-	`sha256:4cde94f8a9dc44a50ca2f48b94f7ce3e791d40179ad0fab64c7e045a402ebd4a`  
		Last Modified: Sat, 19 Dec 2026 05:15:10 GMT  
		Size: 17.0 MB (17013536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:042ea8ea6de3394eb9014065f7a5aa5fc8afe63291b9f0844cd96ae9788129c8`  
		Last Modified: Sat, 19 Dec 2026 05:15:09 GMT  
		Size: 10.3 KB (10278 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:2843ed5c391b8093549c91d1849b8328dc93df33e765c4378e87dea0e78cc5b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **358.9 MB (358920308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98dbc3abdf492c3bacf155910a569401c09a86cb73f393661bc037ccb1840f9b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:28 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28bee6430b37e70440eff24679b840772591978206b7879369c303d651722fd1`  
		Last Modified: Sat, 19 Dec 2026 02:45:08 GMT  
		Size: 27.4 MB (27409444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05a467da793d1879ba3171ae788e818a5a2e45a02d98b90bab608a9fc2662b59`  
		Last Modified: Sat, 19 Dec 2026 03:36:34 GMT  
		Size: 78.7 MB (78682570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efea78f260d18cf00c59056b2ea7a5b00f58ecbdafc25726836f5f86738054f1`  
		Last Modified: Sat, 19 Dec 2026 04:18:10 GMT  
		Size: 200.7 MB (200719999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:3be123e2e9f81be9a4684971b42438eb8410f990a80cbb89ad6b875bac0bedfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17353133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e53f5aa0bc4156be1422609e91289cfc7d137654f2ce3f8d478ed329d7734cb`

```dockerfile
```

-	Layers:
	-	`sha256:36e9a1699565cb6b50c15c424f5c4e702914064d7f43d855e380b5828cbb1c4a`  
		Last Modified: Sat, 19 Dec 2026 04:18:06 GMT  
		Size: 17.3 MB (17342839 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddc805b2ee6f8fc111bc7da99d8bf5f4650c7512caed5b5fd3489decdca9e11c`  
		Last Modified: Sat, 19 Dec 2026 04:18:05 GMT  
		Size: 10.3 KB (10294 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; 386

```console
$ docker pull buildpack-deps@sha256:be4c622341fde76a52acc71575847f421bd0d46b36da71adf6ee273d989c2ec0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **380.9 MB (380916909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:518c062a11dffc88599fc3c81ddacc0f3bb74bbdc0bbc23ba09c47e9aa054961`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:43:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:30 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36baa0d5ee5d458d769e9226bdaaa12cfa53412be98a74dfe9b11c6bd3337fb9`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 29.7 MB (29749441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8226329067efca2b10c3f7e1d5f175efe62066a021bf31b8b3d4c609960a51`  
		Last Modified: Sat, 19 Dec 2026 03:22:57 GMT  
		Size: 82.3 MB (82294614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a46ae566e89bdff01068d3b23145fce26fc02baa19582471f24646bce8261512`  
		Last Modified: Sat, 19 Dec 2026 04:16:14 GMT  
		Size: 214.7 MB (214712525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b6c692088441202d930b18749c86d53b93760d468821af8c209c28941d4bca80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17211679 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6626b0eddd34ea7a9e3321954fa084b8d299c5993e53ee373ff7afbb681e6f0f`

```dockerfile
```

-	Layers:
	-	`sha256:072acc7b413f59ecbebfe11b3aed0097a7e87bc4ea0018971bb255a4402888ae`  
		Last Modified: Sat, 19 Dec 2026 04:16:11 GMT  
		Size: 17.2 MB (17201487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b212900fb98f137d5df120dab535d5be9eef846738f9aaacf5df23b33e249e57`  
		Last Modified: Sat, 19 Dec 2026 04:16:10 GMT  
		Size: 10.2 KB (10192 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:80b4498bba895eebc7b435fe9fcd76a1687660ee63e72a0df2aebb7627911c2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.9 MB (378946827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab90fb3f669766c93ed0c6ed47aa6d2c911e8aaa328ab1ff281868d640567a7b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 04:47:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:49:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:07 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:1b60dd4ffbf02490e5caf77d9dd532d481414a1ba7cda55c5fe232a8d7e918ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:52 GMT  
		Size: 57.7 MB (57698426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bbc4d8a5d16e321de032d225efba320496a4a4a672b168e45fa38fcc04b1c37`  
		Last Modified: Sat, 19 Dec 2026 04:48:14 GMT  
		Size: 30.5 MB (30534188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5d5d3ea53b9cd975287d4460fb05bffc4474978319d105042f71087f1ceff3f`  
		Last Modified: Sat, 19 Dec 2026 11:50:28 GMT  
		Size: 86.2 MB (86171585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ca783c38b95dca4b9e91c360fdddd307357d289a7408dd86d93d78e765efff0`  
		Last Modified: Sat, 19 Dec 2026 14:53:37 GMT  
		Size: 204.5 MB (204542628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:1d6227a58ed7512d0399c1da6c7ced4771f086e692f47e676f9e16cbef858de0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17250628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:492ed41785a8d5f123bf357fc43129bb12699da44acfa78c0e7b9845bc9d361f`

```dockerfile
```

-	Layers:
	-	`sha256:887d4795f526fec6c63d03cffb63086214312831a264ff4371b938e5aa19ab61`  
		Last Modified: Sat, 19 Dec 2026 14:53:33 GMT  
		Size: 17.2 MB (17240382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:668ae146cb30b1ea55a9b10ae926eb20957e0e31ba0af69fd0200930b90db428`  
		Last Modified: Sat, 19 Dec 2026 14:53:32 GMT  
		Size: 10.2 KB (10246 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:23a286d215e938881c5172c50250557a4e45dc4972c4ab109761cf5450ce99f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **526.4 MB (526432641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc80c943456a694c2aafe99f73775a1c718390b125dd369d6ccfe33772bc5b0e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'sid' '@1795392000'
# Fri, 27 Nov 2026 01:27:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 13:58:40 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:24:42 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a678bb71c66f6195cc7b0918da06d9de5b82cfe46a857c9e08763de761fea92e`  
		Last Modified: Tue, 24 Nov 2026 03:44:44 GMT  
		Size: 48.2 MB (48208497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3f1f957c8249f4d998e91d08b8f7f8e714cb454bb40187b0f6cc2a7a516e7d`  
		Last Modified: Fri, 27 Nov 2026 01:29:11 GMT  
		Size: 27.6 MB (27574164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fabef8421e9c9153c8471f42b874c81a81fea87f63583cc47d69e67122d1ac2`  
		Last Modified: Sun, 29 Nov 2026 14:02:44 GMT  
		Size: 79.7 MB (79718092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5953ad79aef0faf367f3be2198ee3ce62bc61812b87fd73c4cb70e1ef9aeb80a`  
		Last Modified: Sat, 05 Dec 2026 12:43:50 GMT  
		Size: 370.9 MB (370931888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:5e522bf86d8873d81bb28de7ae6252c3dd773fff0def97324eca56e4769bf23b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17023508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f87c7aa3e2c2ca81b4b263af55f470fd5b62110508604d7e9bd1baeac7910a41`

```dockerfile
```

-	Layers:
	-	`sha256:311ae3cecd574e5a7f1ee04fcaac558eb2cacb9d33e786f23a0489b1d4cf29fe`  
		Last Modified: Sat, 05 Dec 2026 12:42:55 GMT  
		Size: 17.0 MB (17013262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7def2d55005ce555a9f23d4c05427169e0c2493149183f8f504a6bf9b80cbe9f`  
		Last Modified: Sat, 05 Dec 2026 12:42:50 GMT  
		Size: 10.2 KB (10246 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:unstable` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:67ad460dee49555d9570e722fe6c28b253c33bff9ec95edcd136a4e9bba5a321
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **343.3 MB (343275296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b077c215244f28fe884df6a2aa4d74194aa581ef369c19692e451f085cf9056b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 03:21:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:23:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:54 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:691f32aa7306594d93ec2d5a7839ab2ffea01f06a825a78e3631e47188540d1d`  
		Last Modified: Sat, 19 Dec 2026 01:15:34 GMT  
		Size: 52.0 MB (51994365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a22297b483ed0a1fd2103c107b54ad6b23bb96282e1e2ee518be0f5174ae1806`  
		Last Modified: Sat, 19 Dec 2026 03:22:16 GMT  
		Size: 27.8 MB (27808120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c709e71e01900aab73e3c5c7e8af2b3179d6d930da14bc785517a6e5f5490fe`  
		Last Modified: Sat, 19 Dec 2026 04:24:27 GMT  
		Size: 79.9 MB (79883637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58c91d7fc92fa428214436d2e72d0637a6898465bf4bfec011f1816d42576ff9`  
		Last Modified: Sat, 19 Dec 2026 05:12:42 GMT  
		Size: 183.6 MB (183589174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:unstable` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b124cfb31babae35737aebe4f51b396cd6d687d5b6c39c817c466936ad1f4dc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17047022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eab7872fd7e25a6e64c5048061ea648d13ee10947e35e0c38146d49b0253186b`

```dockerfile
```

-	Layers:
	-	`sha256:12b9341759d46b6356f43d30362d38ea716b23d5128d3f54daddb745841715af`  
		Last Modified: Sat, 19 Dec 2026 05:12:39 GMT  
		Size: 17.0 MB (17036808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88825226bfa31407972c98066aed10df4f4e88971fb8460795a0a4532a1d33f0`  
		Last Modified: Sat, 19 Dec 2026 05:12:39 GMT  
		Size: 10.2 KB (10214 bytes)  
		MIME: application/vnd.in-toto+json
