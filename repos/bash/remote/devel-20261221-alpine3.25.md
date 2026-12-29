## `bash:devel-20261221-alpine3.25`

```console
$ docker pull bash@sha256:a9913467c969931ee634a56fbee7afce7024a04d311c1b49bcd5678f3bcec1be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `bash:devel-20261221-alpine3.25` - linux; amd64

```console
$ docker pull bash@sha256:620f4102c36ce8b10566e1599577a268a7a6a773eea192ac5df0af128740d1e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6932759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b325895128480cb38ba72388ac69e7aefb324b12ce4181f3e16b506a54120d1f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:40:04 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:40:04 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:40:04 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:40:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:40:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:40:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b437a1611c3cd16a7cb85141f5d53715ee65e52283816d814ed45812ccc33e9`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 3.1 MB (3058612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e82541c9054db68e695b9ed8452343de2b110f0318998b20fa0d77f8f4cfe366`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 330.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:e6b216d051f71812a92995b14855de1931723050e6e20ae93fe5364a78aa6e0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.9 KB (143932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d552091813a8e2f4f5bdda7584bfad3e7cd4c338ff8d90fcc6aa197d087daea5`

```dockerfile
```

-	Layers:
	-	`sha256:4cd3a43b236ca099fd40121cbbbde1d04ec1bdda8fe124a44e13a01993a8affd`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 127.5 KB (127548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4aee95de8dc28136fe98ed4839eeb04068274a03a6c4ce029d7ff45296939bad`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 16.4 KB (16384 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:ced51446b3b9be66e79c2231c307b96f027e3882dcac0a52019b5e15baa01878
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6597226 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:280f29e865caace700689257c3efacc7c305e482b2cbd9babbda10d6199d8f8d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:40:19 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:40:19 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:40:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:40:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:40:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:40:19 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37099f925ee67a0cdce7b6e22d062d14b3ea32401ea17d1780ed648109376841`  
		Last Modified: Mon, 28 Dec 2026 21:40:23 GMT  
		Size: 3.0 MB (3017458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68f55b9b5da6de494bd3149a61495c20468e97c9bacac9c357323563a6d857d9`  
		Last Modified: Mon, 28 Dec 2026 21:40:23 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:28adaf08360fd41e0b484a3afd69e383a4b2a3e36cb08e0a12fed477756ae6ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 KB (16249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bc8114bf8eacf9addb816f899dc0d9c861136abffe5432a21f429505b900c1f`

```dockerfile
```

-	Layers:
	-	`sha256:f6bb86b33e79b98cf0e105e3a487e0e955f349e3f8f0d5cfc732c3c90253f382`  
		Last Modified: Mon, 28 Dec 2026 21:40:23 GMT  
		Size: 16.2 KB (16249 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:cec88d8a9648db75522a2a6bcf0ef14f9a08c4e168674234186aaf9d6c3f3c7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6252386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cef6bf72e529d8230b3a19f2e2fc13f1498c83ec9c252d25e627db09b2f1e2a8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:40:24 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:40:24 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:40:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:40:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:40:24 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8891a4c16a324f98b4f3af72df805950e77dcc417cc7a72bcffa50b2bc6e45d`  
		Last Modified: Mon, 28 Dec 2026 21:40:29 GMT  
		Size: 3.0 MB (2965523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2493ab62943bc43b85893e3a15d72ec2846382ccd4eceda0b4e43bcd6a1464d0`  
		Last Modified: Mon, 28 Dec 2026 21:40:29 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:de4c9fdd5c770fc6fe35ead8e2d0de6de4150e4522a77ce8b13e29b6e207a753
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.4 KB (143375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d5aa6095ba913681a5903fb40327ae61f5381272c9d293cb9f5a0d81e2fec54`

```dockerfile
```

-	Layers:
	-	`sha256:9eed7de3617c0425ac12f717d4288c568a59c06c6db4c006df6cc5856d92b63b`  
		Last Modified: Mon, 28 Dec 2026 21:40:29 GMT  
		Size: 126.9 KB (126911 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13618a970c69ec0966f22a4e481e5eaf50e5a00996f2e2b9c7d365ef45e6f28e`  
		Last Modified: Mon, 28 Dec 2026 21:40:29 GMT  
		Size: 16.5 KB (16464 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull bash@sha256:98a04b67e644f4ba0ff3e23a75cec73f037edf7f569c41e9afff08a8310dcdd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7342405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:293d6aedb21008a7da6ecfcd5f5518eab416d398da02b483c8372800892bb0bf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:40:13 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:40:13 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:40:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:40:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:40:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:40:13 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c755500f8eede6f44c6110360df11662b2d354ba30364d963b36db02d3330e8e`  
		Last Modified: Mon, 28 Dec 2026 21:40:18 GMT  
		Size: 3.1 MB (3132862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91d83a12a74d2067e8efd0f73671cf3a927718bf20f72f42e81620cec5da13c`  
		Last Modified: Mon, 28 Dec 2026 21:40:18 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:eb569d3e0437d0bfc9d1edd3fcf7bc17d59aae550a933b8a68ae1bf721314cf1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.5 KB (143465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cb654d8a4fa99de6a7d8a04a095e9818316b97c3efdcb184e031d8721857345`

```dockerfile
```

-	Layers:
	-	`sha256:3822aa411cbc3a6b33c0cdd4f8f0ae716d41c173e7c3cd6ba363ab2e95ebf422`  
		Last Modified: Mon, 28 Dec 2026 21:40:18 GMT  
		Size: 127.0 KB (126977 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e4e4a6753fd7df3d3fd5fd65aa53bb3c7ff86f523893562c580d86f70ba35da`  
		Last Modified: Mon, 28 Dec 2026 21:40:18 GMT  
		Size: 16.5 KB (16488 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; 386

```console
$ docker pull bash@sha256:f37556ffc85ec2fce8f00975a77a80733eda19074985df8d94a09383263e78e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6680384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53d5386dbd27c74ccf7a73344cc11392e5ed9cb8a72e68695a7b89ef0ec6fd81`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:40:05 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:40:05 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:40:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:40:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:40:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:40:05 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb3cf4526342ede3af7639a7fa5279d1b129a9017ca759b2f628e8179b56af1`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 3.0 MB (2983824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d36943f30d7868557ef593b61f9b214110cf72232a59ad36cf171462406d5e1f`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:349d27531a2e175e3b7bba9911b7a122e6cbeddf10911ceaaedfad51ce5497ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 KB (143806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d9d51262bfc74cc2e615745653af1489a598718e29bf4fe7fb1dc720e80ae8d`

```dockerfile
```

-	Layers:
	-	`sha256:e7a83677c36e987ddeb0433097202435900a1e70a901d13bff64ccaefbd05211`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 127.5 KB (127454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10ac3498031732993ecb6781b8778b63655ebd943c5443318927aceeb45b0336`  
		Last Modified: Mon, 28 Dec 2026 21:40:10 GMT  
		Size: 16.4 KB (16352 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; ppc64le

```console
$ docker pull bash@sha256:9197ab6d7bdc878ae0bc88f765beaa0b5ce5c3daf90be25a5ddbcb0d22a8cd12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7214251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bac19a000970ff1ab4ce015e4f9e1021e4f77037f37a28cdba013c78231f7f4e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:39:27 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:39:27 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:39:27 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:39:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:39:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:39:27 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92ffe30854e4e552abf663cf116a32dd1d3dd1583570163f34aa0ab3b939cd20`  
		Last Modified: Mon, 28 Dec 2026 21:39:37 GMT  
		Size: 3.4 MB (3375333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebe74006ed95add1bf34d3b681e5900e6795093c06d089d27fca99bd24fbc34`  
		Last Modified: Mon, 28 Dec 2026 21:39:37 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:15ffc06af64e0663e52da67d792aee1afeb9210fad98535a8c188711b9ee9082
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.4 KB (143382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fde52856ea58c72ad248d925ae4022dc413286eb8f182b4b24e7ee2b2253c7d`

```dockerfile
```

-	Layers:
	-	`sha256:b5780d6c286fc052e33f7e9868ff17f26b9814a20531c26114d4fe74dce45262`  
		Last Modified: Mon, 28 Dec 2026 21:39:37 GMT  
		Size: 127.0 KB (126954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0592a82bdf89333a4e7d1c1f2abdb70a4c8a1cd364a635aea1a6e5341bbb411`  
		Last Modified: Mon, 28 Dec 2026 21:39:37 GMT  
		Size: 16.4 KB (16428 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; riscv64

```console
$ docker pull bash@sha256:64c8accbb6fdc3856ecbd8ac435b369ceed5a60ea5f6187d093b19244713aad0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6850607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:967414963742ac1f98ec183e1b2d0efb4c8766b765dd4a01620ae19d40e7b231`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:20:03 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 22:20:03 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 22:20:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 22:20:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:20:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:20:03 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26caef6eb4b5b480d9bfabf0dafe66b39f5b9ce1cb5f13370440c56aa7453968`  
		Last Modified: Mon, 28 Dec 2026 22:20:31 GMT  
		Size: 3.3 MB (3251014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b101b79cda904985aec1d078075c593ea4847038c41eb87819d8a6c586dfda7`  
		Last Modified: Mon, 28 Dec 2026 22:20:31 GMT  
		Size: 341.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:d3356b71c94c8a99cabd2b9506ab6680c3db0a2c76942b3e71191d1053220091
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.4 KB (143378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255268fdb59edbe76dc1aca9f822f80bd2ffa5dd73035a92fa42e74557a59730`

```dockerfile
```

-	Layers:
	-	`sha256:4d4fe30c29662b15742aafedfa9a0f4dea29e08806e0fb8fd8d59e161499add2`  
		Last Modified: Mon, 28 Dec 2026 22:20:31 GMT  
		Size: 127.0 KB (126950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3534c50850f463d8972c285cf4fbb53dc4a7e0565416a305e5c98dd395eb425`  
		Last Modified: Mon, 28 Dec 2026 22:20:31 GMT  
		Size: 16.4 KB (16428 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261221-alpine3.25` - linux; s390x

```console
$ docker pull bash@sha256:43b1bcd22a0fae57be7e9562777d99429020c1a9214017384b182aa8ce404c98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6883057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dd0feef58c2d94f282149b4601652c248be3c8bdf517e750a70787139725691`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:39:04 GMT
ENV _BASH_COMMIT=fbf370326daee095c7564cd4dca5150e0fb4b08c
# Mon, 28 Dec 2026 21:39:04 GMT
ENV _BASH_VERSION=devel-20261221
# Mon, 28 Dec 2026 21:39:04 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Mon, 28 Dec 2026 21:39:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:39:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:39:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc160f70f54abc103fa3ffe1e0bf8b4e6c972f239c1cb09f9bba0d924871311`  
		Last Modified: Mon, 28 Dec 2026 21:39:13 GMT  
		Size: 3.1 MB (3149679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b27fdb6299488f16c4a5bc4c93931acd1fbbed2f0ca75247699ba8ad90f49b1`  
		Last Modified: Mon, 28 Dec 2026 21:39:12 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261221-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:a6a821491f6a10b4b11e03f58736c14912f24dc373c6f41cc703684474dc0921
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.3 KB (143258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62389047764fe7809bfa2e9a8b5421866ef9e291cbf6a53c0cca4fec4918deae`

```dockerfile
```

-	Layers:
	-	`sha256:598a2a1bc7d5f212bd57245dab73fbe8c46fb5f888f64391a4ec1de1fc05ce54`  
		Last Modified: Mon, 28 Dec 2026 21:39:12 GMT  
		Size: 126.9 KB (126874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52f6a811a28e6b7cfabb5acc69bda64dff0cec8b62b3c26354033fa2a6c68693`  
		Last Modified: Mon, 28 Dec 2026 21:39:12 GMT  
		Size: 16.4 KB (16384 bytes)  
		MIME: application/vnd.in-toto+json
