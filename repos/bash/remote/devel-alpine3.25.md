## `bash:devel-alpine3.25`

```console
$ docker pull bash@sha256:3d836d83452874f02db1618d11d1efa2d32f12341e7f9d7f223a0227d40e67af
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

### `bash:devel-alpine3.25` - linux; amd64

```console
$ docker pull bash@sha256:167ef6d36f35b1d69d61cec3f65c583642c5f2104ec7bd4ddba64ece6ede0aa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6926120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94d54536b3b08c839d50d76d6783ac1aef583486a659bb78bba8079d0fd137b5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:05:56 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:05:56 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:05:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:05:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:05:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:05:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78821aff261948cf8941f5e32a7e630a1cdd79a108a7bc6ff96298a5289315d2`  
		Last Modified: Tue, 08 Dec 2026 22:06:02 GMT  
		Size: 3.1 MB (3055704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df6daff9672f90ccc2fcab2701959160cd3384db0f66d24b867161d3f30512af`  
		Last Modified: Tue, 08 Dec 2026 22:06:01 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:1fd278ceb9adb6e1ef51396aba772e11ac3a733d5ef1e9cb9cc86e7b8b48eb9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.4 KB (134382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e3016047219dd657c4561d3fa705ef0e6358061da231683fd4daed3ad926fd0`

```dockerfile
```

-	Layers:
	-	`sha256:116a37246010fc6e551125f587fd6af92b3d4f320b3675843c19525dc9273138`  
		Last Modified: Tue, 08 Dec 2026 22:06:01 GMT  
		Size: 117.9 KB (117907 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ac3f91fc454e51cff86144e577f7281646e6cc5049bcfd04a4bc02a35074d0c`  
		Last Modified: Tue, 08 Dec 2026 22:06:01 GMT  
		Size: 16.5 KB (16475 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:4e3b84c504703e16b3f55207b4b2898de41ec6f48165c2d0e2ae7b7b3b096057
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6594536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:335549dc25ee4535e6095a42229dd84937d4f2780f847d97f487b4b439497edd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:10:58 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:10:58 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:10:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:10:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:10:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:10:58 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db319616a88b7ddf8ad518a30cef3ded64a271b85c2575f7ff8b0010b6e070de`  
		Last Modified: Tue, 08 Dec 2026 22:11:02 GMT  
		Size: 3.0 MB (3015998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a590f3a187e8edc6ad0bc46c59695f008b4e5de94e038bd151dd43037ca8e8ca`  
		Last Modified: Tue, 08 Dec 2026 22:11:02 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:350b44ae0c73e921e6529361a102412909472f656781a19178c201750e0996f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.3 KB (16341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8c2499331ee0a5fe114c100fcbf87055b1fe3f0b35a2469664507e51417456f`

```dockerfile
```

-	Layers:
	-	`sha256:e8b49b09d6015172100e79cf61aa5dbd7a619ff993b86144b3afe37108c8d35e`  
		Last Modified: Tue, 08 Dec 2026 22:11:02 GMT  
		Size: 16.3 KB (16341 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:88af3b405b33353e5aadfa4cb8195110eeab04b2206a66cb2b1d1867922ad83e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6250325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5bdfd6a383167c04b8542389f99ad9ebec892dd6220bc285e17b21214ff9acf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:15:21 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:15:21 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:15:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:15:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:15:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:15:21 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d5629814dbb4dd96980bd8be3276fa1d396d1e0d26c4a0c8a7dce98270d996e`  
		Last Modified: Tue, 08 Dec 2026 22:15:26 GMT  
		Size: 3.0 MB (2964479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88d9cfb30f9404b7156f758e65edbe10e930d538452f1acc0af3fd9e74ecd1d0`  
		Last Modified: Tue, 08 Dec 2026 22:15:26 GMT  
		Size: 329.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:e3043f453a96d02389ce72175cfdf8d44f4b6048cc60a51b91d9aeac48c1f5e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.8 KB (133849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91440b682d5b9680ddbc9be8879de4a9fb2e3139e23a31b2745c3f44e3bc9cd`

```dockerfile
```

-	Layers:
	-	`sha256:8542f5f0de8e402098aeb8ac2c80479b85d188f211e224f2baceb1c4f9c0b091`  
		Last Modified: Tue, 08 Dec 2026 22:15:26 GMT  
		Size: 117.3 KB (117293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:810cda05ddd2ab4fe510a2b2e789feb4ec70c833c740d14f122b555e8c5b5ef9`  
		Last Modified: Tue, 08 Dec 2026 22:15:26 GMT  
		Size: 16.6 KB (16556 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull bash@sha256:40e269668f3c16bad098946ec9b8999686bb0d0ffba3bfd613d2bafa08cf32c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7336466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84085cf1780c6b229e038860361aebc814b9ffcc64d23651a87799b75f6282f1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:06:57 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:06:57 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:06:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:06:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:06:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:06:57 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7ef100960fb5e5abde795fad9a4a322996aafc5d448bedc5d50b41552ee47ac`  
		Last Modified: Tue, 08 Dec 2026 22:07:02 GMT  
		Size: 3.1 MB (3130813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d979d9c4163975f4b4aed8dfe87d06037ea8868aa2df6d51dcda0209823491f4`  
		Last Modified: Tue, 08 Dec 2026 22:07:02 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:68b026ace66580e4081a540f2d060390d70fa46e3595ebec59683c420b6b72cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.9 KB (133893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f8710de97faa4e1a67c80d39cd9d2ea2351c4c222dca17a70da8b45cc756444`

```dockerfile
```

-	Layers:
	-	`sha256:4d1fce2ec5f9d8aaca41a4845069c5437b8f04b665c5b27d55343fd9e723052f`  
		Last Modified: Tue, 08 Dec 2026 22:07:02 GMT  
		Size: 117.3 KB (117313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6895f9dae5a1fe790893918a40c20aed7d4fd60b432c57d0e109cf3598da9bf7`  
		Last Modified: Tue, 08 Dec 2026 22:07:02 GMT  
		Size: 16.6 KB (16580 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; 386

```console
$ docker pull bash@sha256:ce626ebc7575212de22cd6505e89c3428b620011fdd7b45f59fe79098d73099d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6676720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db03215c296aa9ac755dc4c8558194378656ae033874176eee2f4eed2c65f0b8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:09:53 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:09:53 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:09:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:09:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:09:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:09:53 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b11eaec0d1eaa77e49a81560da82eba20cbd2418992a987d32cc643bad770bc`  
		Last Modified: Tue, 08 Dec 2026 22:09:58 GMT  
		Size: 3.0 MB (2982429 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ec3437065ed94e47a51708dd81e55c11405fb2e98cdb9f3fbf09e7f8f959d2c`  
		Last Modified: Tue, 08 Dec 2026 22:09:57 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:a5c71c6aaa25f477ddbf7a20149ffd23cd6cb2cc4ebcbfc7e4c6e9180cd29dac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.3 KB (134326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:212287290161bb2f3a2753456f41144a4d0b5e7527fd1daf2d4f288476a19d54`

```dockerfile
```

-	Layers:
	-	`sha256:e13c6bd3592743e015186099df7c2cdfa3e862b92e107d8d649c8aab8bbada77`  
		Last Modified: Tue, 08 Dec 2026 22:09:57 GMT  
		Size: 117.9 KB (117882 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1373be963950d87d6942aafb55885d54f362136ae24a87b2f080ce5bc3c52ba9`  
		Last Modified: Tue, 08 Dec 2026 22:09:58 GMT  
		Size: 16.4 KB (16444 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; ppc64le

```console
$ docker pull bash@sha256:891f46d0003b5d2dc3c01607dcc674ee0f890b7f552e78cb511f266ba3280799
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7210980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fac65ba5f10133a35710305d2781d8a1a915f71f84a5dc4264515311557355c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 03:23:37 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Sat, 05 Dec 2026 03:23:37 GMT
ENV _BASH_VERSION=devel-20261117
# Sat, 05 Dec 2026 03:23:37 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Sat, 05 Dec 2026 03:24:52 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Sat, 05 Dec 2026 03:24:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 03:24:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 03:24:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:623e0f178acea76ead492e750fa9d6705ae0b6d3bf3c4ae6b74dd648fad03926`  
		Last Modified: Sat, 05 Dec 2026 03:25:06 GMT  
		Size: 455.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b55960584941e2b7cc44dcc1b38bdb941d69e05a9b2ecc954179d7839e07c3e`  
		Last Modified: Sat, 05 Dec 2026 03:25:06 GMT  
		Size: 3.4 MB (3372972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89641abfaf1c7a82b904d63a4b905a988b53f2203f15ef55bd04978acb6a5936`  
		Last Modified: Sat, 05 Dec 2026 03:25:06 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:2736aa687434d4c20fc38b2de16a7d93a002911c75fe338351d84c05bcc85192
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.6 KB (135622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9151ce3fcb6a5965ff197ad5de43dce253607c8cdb83677079a8d4214dfff1c`

```dockerfile
```

-	Layers:
	-	`sha256:75a7c1a44161606af77a44796ba520b64817037f1bf19dc01af01b8246991280`  
		Last Modified: Sat, 05 Dec 2026 03:25:06 GMT  
		Size: 117.3 KB (117290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76ab2d83c13509f9b7e7e888bfc572c41a0dc265e3deb2e71ba83a6185f44dc9`  
		Last Modified: Sat, 05 Dec 2026 03:25:06 GMT  
		Size: 18.3 KB (18332 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; riscv64

```console
$ docker pull bash@sha256:a66b6565523cd1419e0d908ebc3f52ed67475db92a5e58b85d53c922a8573343
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6845172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0c931e487d029c2315992d9ed4423382fa777021a54e83a5279eef961a22028`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 03:39:58 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Sat, 05 Dec 2026 03:39:58 GMT
ENV _BASH_VERSION=devel-20261117
# Sat, 05 Dec 2026 03:39:58 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Sat, 05 Dec 2026 03:49:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Sat, 05 Dec 2026 03:49:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 03:49:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 03:49:19 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b003fb8f96463c98cfbc6406dedc9030265a49d3b7dc9551ab10178e91c4c222`  
		Last Modified: Sat, 05 Dec 2026 03:49:56 GMT  
		Size: 457.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2dd7d604c221572052d062480bbc675053b123e86bfdc7e8203934269b31d88`  
		Last Modified: Sat, 05 Dec 2026 03:49:56 GMT  
		Size: 3.2 MB (3248389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f59b8feace3442d9c73b6dd952ddb1e49010281b0b6a9672448cb2f620aace14`  
		Last Modified: Sat, 05 Dec 2026 03:49:56 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:ec3d028938615587e4ed36719d1ce5f0c1453ab5f3e4cbf6cd7ccc7f85318af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.6 KB (135618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c062a5580b1cc8d2b08c6cb9b622ca00fed8c685249b7654025f853a0520b095`

```dockerfile
```

-	Layers:
	-	`sha256:d385e162f6b74a27481697d55f08b13e3f0fc952e97c2e95e13a030f61202780`  
		Last Modified: Sat, 05 Dec 2026 03:49:56 GMT  
		Size: 117.3 KB (117286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e5514e60895a170d5842e7d2c29349ba30a4402cbbfac130f9f835973a6efab`  
		Last Modified: Sat, 05 Dec 2026 03:49:56 GMT  
		Size: 18.3 KB (18332 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-alpine3.25` - linux; s390x

```console
$ docker pull bash@sha256:911bbfdcf1c594b27c2a730ddb536c94851a80c29cf3de18ed31e73c089a8e95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6876964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51c5ef20ab0b2a86461d3d193b85cc1b05cca1b59a8492d412e4104b672f128e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:08:34 GMT
ENV _BASH_COMMIT=1913352729df4c7f31e1644cfc9b9f2e22c820fc
# Tue, 08 Dec 2026 22:08:34 GMT
ENV _BASH_VERSION=devel-20261204
# Tue, 08 Dec 2026 22:08:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 08 Dec 2026 22:08:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 22:08:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 22:08:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ce2094bd32b0bf082c18761c390eaaea40ded63582111702317611a52e879ee`  
		Last Modified: Tue, 08 Dec 2026 22:09:01 GMT  
		Size: 3.1 MB (3147217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2475ace96ae1a18d4c3f1bdda13996c26fceceb0f66ec7117a35786453a4023`  
		Last Modified: Tue, 08 Dec 2026 22:09:00 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:7e74e44088e066790ce19da8f97361d27c5a4f7f172ea514f1783142ef56b532
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 KB (133732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8973084e5df2ca94980db27ff131fa99f66224ac21ac484b3647cc0bd962cd0e`

```dockerfile
```

-	Layers:
	-	`sha256:ee843caa84865c8060fa8278ddf3769bd9c68cebb438544f0b87cded03d50a32`  
		Last Modified: Tue, 08 Dec 2026 22:09:00 GMT  
		Size: 117.3 KB (117256 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b70e93c51798b68a8e031f200ed6bb49335cd8760b470fd6c5c4cd4b9c8166d`  
		Last Modified: Tue, 08 Dec 2026 22:09:00 GMT  
		Size: 16.5 KB (16476 bytes)  
		MIME: application/vnd.in-toto+json
