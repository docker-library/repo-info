## `bash:devel-20261211-alpine3.25`

```console
$ docker pull bash@sha256:729538b4868bfe4d19115c6f997495c25ca015a43761eb0c3f73fac271ea8d16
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

### `bash:devel-20261211-alpine3.25` - linux; amd64

```console
$ docker pull bash@sha256:b8166a826084e69129167f185c06db6d6a262bba15554f63edab9ab1d9f0ba9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6932088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12b3ba503f0f345803df2fd30a5c2ecc5429820b464457cccff43e429c67a7af`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:37 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 02:12:37 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 02:12:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:12:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:37 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe73c89cda89af60c916e3007bff6f3f4a3c4f8f4caf64d8b6854702913092eb`  
		Last Modified: Wed, 16 Dec 2026 02:12:42 GMT  
		Size: 3.1 MB (3057938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4cad1d6b7052743ed5515244b1c9faa6b52adaeff129a42bbc47cac62f56ed2`  
		Last Modified: Wed, 16 Dec 2026 02:12:42 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:edcf711a506dd46f2d58bd13b49888289d051b4cb4d5a1f371af4e8d15694ccf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.9 KB (143876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca86624cd32f2b4e48acca3574d91efce6d840892675995a5ccbc767298a61de`

```dockerfile
```

-	Layers:
	-	`sha256:5cebe1ad18f438259a4028c8c14a1459da04400e05683ea7df45dfdbdbb0daef`  
		Last Modified: Wed, 16 Dec 2026 02:12:42 GMT  
		Size: 127.5 KB (127548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4d8c11b6225da8a36b547dff65d3d6774601fa3988c1cf8ec721bb6a9f38154`  
		Last Modified: Wed, 16 Dec 2026 02:12:42 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:6d4c42272a7c7c2073f34b26f1eec32eba3b9e0906cd4179138229fbf155eac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6597024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa7d6f8b995a4af8f30932e306b99c591dce952ee20d330cfc1b287f8a497ca3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:29 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 02:12:29 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 02:12:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:12:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:29 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e6ded590a6043e69832efe8053e4426cbd6ace0c63dad1dc187ce5a1764f4d5`  
		Last Modified: Wed, 16 Dec 2026 02:12:33 GMT  
		Size: 3.0 MB (3017259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8772a34188ce787419b0e9fa16cd6faadccd6d271457d00282814be87d130cfa`  
		Last Modified: Wed, 16 Dec 2026 02:12:33 GMT  
		Size: 330.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:7e173139e0404160312db0dc5fe892ffe5b565ce2dcb7143ba82f9e24cc9b793
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 KB (16193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:121e4101bede11fff3fa27c17d2a8f578e99f50522bfcb6e7c1d1e79427060be`

```dockerfile
```

-	Layers:
	-	`sha256:76bb55a34934b5e60b4cac5a77368b6de53ea277ffae809cd82b57d91f556b7f`  
		Last Modified: Wed, 16 Dec 2026 02:12:33 GMT  
		Size: 16.2 KB (16193 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:a7849955622badca3bcc986ccb79cb6c191907b06a7e416b044270f14a74fffa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6252375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4d0472739117f35b4a2521884097744d47ea915267541744292b0ac79852463`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:03 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 02:12:03 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 02:12:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:12:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:03 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60cead5e2d4124d04dc80c89fd240e541ee2f1c2bb5fef1a39600254dc2231bc`  
		Last Modified: Wed, 16 Dec 2026 02:12:09 GMT  
		Size: 3.0 MB (2965514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e550d52721710a0d186a36945904914407cb4b906e09bf158e70d6c2c002177`  
		Last Modified: Wed, 16 Dec 2026 02:12:09 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:27f1e91f07baa7a3bc69ec761487b5de7971d1cbae15bcf0cc9d700da46801e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.3 KB (143319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:466fbe2a567b2986a00d1bf7df806bb9a2de2b9ec569bdc4ebf47dbe2226f8a9`

```dockerfile
```

-	Layers:
	-	`sha256:baf93ccc2d5cb232d4c5a9ce8001693f90a10f33f528b5bbf3d5e71c715093b2`  
		Last Modified: Wed, 16 Dec 2026 02:12:09 GMT  
		Size: 126.9 KB (126911 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:401d980bee1f22da4cbf596384de3a7fd2171f1e60274657dcc64a8f0d92b30d`  
		Last Modified: Wed, 16 Dec 2026 02:12:09 GMT  
		Size: 16.4 KB (16408 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull bash@sha256:aaeafe4bda21bb4119586a2026d89117f1cc4d8dd15fff88b218b37b9f34ffd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7342024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc03979b8cdf97934b851c2474d2d7b2ae4553b75e5e40172c09280b268d6683`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:36 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 02:12:36 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 02:12:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:12:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5578cf9956039c3e3923996f2d02ed9eef4d81fd9dcf71c3ab2f4d2ee884f23f`  
		Last Modified: Wed, 16 Dec 2026 02:12:43 GMT  
		Size: 3.1 MB (3132474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2073131bdefc5590c7838e7a7dff462e91933545d5453cf0ff7154c64e03f4a0`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:422fa846ff6f7e506ad4843f3acfdbb90575f481a6ffd771a60feda60bdc9121
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.4 KB (143409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35597832b2e52fe7e5f1608fc40eee716fd591451eca80adb02015261a25b4bb`

```dockerfile
```

-	Layers:
	-	`sha256:ef50f6c7a00bf6e1a80100964ae2dc3e600a26c721f035d625716b4389cdb00d`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 127.0 KB (126977 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f16e0dff1a07a5c55bb691ffe576d2f72087af8ff4836bc105a4582b1a0c8868`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 16.4 KB (16432 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; 386

```console
$ docker pull bash@sha256:de039e524d4e96833ed5862eed1237f522c4615ae8125960b7e4b30707006725
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6679907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fef37edd0e75e99253ec2506c8d2fb387740b25ba55c23a57d684af0b4bb9b33`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:14:22 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 01:14:22 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 01:14:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 01:14:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:14:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:14:22 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd09990b9e067ba910986cd33f6ad6e30d0cda3d74fbf0055e3def83321c24a9`  
		Last Modified: Wed, 16 Dec 2026 01:14:26 GMT  
		Size: 3.0 MB (2983342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f141e5f3ab5b5c16f1000185057c5818980918088b6666e868fc4e1705807be9`  
		Last Modified: Wed, 16 Dec 2026 01:14:26 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:2ece0837c56184319ee3c45d14744d6a673fb04be62a3c27b56b98e18c5c3edf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 KB (143750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d51716f61af79a3b30708c2ec911804e8cd3eba293e387038c050af2ad083e3`

```dockerfile
```

-	Layers:
	-	`sha256:b270c1a0a4e21b18a6fbac58888b463888b2cfbf9cef293af0be4e32841051e2`  
		Last Modified: Wed, 16 Dec 2026 01:14:26 GMT  
		Size: 127.5 KB (127454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8793f62b82409c135636dfc39368e30a7cac60cb9eb833a1d292e730f1aa2fe`  
		Last Modified: Wed, 16 Dec 2026 01:14:26 GMT  
		Size: 16.3 KB (16296 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; ppc64le

```console
$ docker pull bash@sha256:01a222c28c9e636cb31dfff6f85c393d8eb6935aa63238e3c2f5e54ed79faf71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7214052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:426abd85405c33d80fc94d857971340e3ab43e99b0efb8ccdfeed96ef2f7f853`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:46 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 02:11:46 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 02:11:46 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:11:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:11:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:11:47 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaaa690b8f09bb89b51ded878b7db969ad114af5b90fc1cb4f0e9691729078f1`  
		Last Modified: Wed, 16 Dec 2026 02:12:01 GMT  
		Size: 3.4 MB (3375134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab4a36622fa9d00b28be70b8daa846ec34e08f61af9e4b35a886080b8f4488fa`  
		Last Modified: Wed, 16 Dec 2026 02:12:01 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:b1e9896e62773824a924df34dbede8007e443b6e99c656997b8a460abb67a26e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.3 KB (143325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc6cf384041453e86b1b82ae866f08326362738c09ad609505fc5209ef6886e9`

```dockerfile
```

-	Layers:
	-	`sha256:3fdae00d575acb128c8dc74f0a2bc5dc95cfdf86851320a140d137e7ad00a99f`  
		Last Modified: Wed, 16 Dec 2026 02:12:01 GMT  
		Size: 127.0 KB (126954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7c4abd2ff17baabc727a5965890d48b393f2096110cd39626ccb8c7a2d5f5553`  
		Last Modified: Wed, 16 Dec 2026 02:12:01 GMT  
		Size: 16.4 KB (16371 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; riscv64

```console
$ docker pull bash@sha256:f74d5a7e94323b6b377e291025670bdff3c78160b2a75e97259ea659d270ae06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6846828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97c918c5f9f186f0c3b7f51cb1b68aed7bc01bd5248147374ccb90ca93328bf7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:31:33 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Tue, 15 Dec 2026 22:31:33 GMT
ENV _BASH_VERSION=devel-20261211
# Tue, 15 Dec 2026 22:31:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 15 Dec 2026 22:31:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 22:31:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:31:33 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a7666d3175ad714a725fc373e09fe1ac48cb603811f748b01894b6c79050ae`  
		Last Modified: Tue, 15 Dec 2026 22:32:00 GMT  
		Size: 3.3 MB (3250502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdf22d5bae687de0c12a5fdbfac51fd06814511bf839cc4b2a8e287e22ae6aae`  
		Last Modified: Tue, 15 Dec 2026 22:32:00 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:4d23bd6e853857139b6c97c02facbc47a2b8caaf4cdca800f4a8a8a1fc107c97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 KB (133658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a621fb308b557f7a2844909b4f4913b5e607648ee75626f58170061729f01cc3`

```dockerfile
```

-	Layers:
	-	`sha256:81b3fe889897ce397da73025180f705e2b95a2e4544463bea3f8a60c8d78b73a`  
		Last Modified: Tue, 15 Dec 2026 22:31:59 GMT  
		Size: 117.3 KB (117286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62003fbcd291bb92f1b7dc3154845ea2fe3694a6852a7658363ff066be59631b`  
		Last Modified: Tue, 15 Dec 2026 22:31:59 GMT  
		Size: 16.4 KB (16372 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; s390x

```console
$ docker pull bash@sha256:cbbc1bce106f5726a119637a421eda8658bf058c072017652c4ca439459a23f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6882197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1fb202a68e75eb4007a9332a4738f6c7f214318ffc0d2fdd956f2f3343ce87b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:16:00 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Wed, 16 Dec 2026 03:16:00 GMT
ENV _BASH_VERSION=devel-20261211
# Wed, 16 Dec 2026 03:16:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 03:16:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:16:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:16:01 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99590ff7590bfe3aaa4bd6e7d4573168e1287998f6db3a48138d841648ea050`  
		Last Modified: Wed, 16 Dec 2026 03:16:09 GMT  
		Size: 3.1 MB (3148821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f816d280e928487a1aea5739adcfa2ae87b2aa1af4bffa047c1e0eebcb582999`  
		Last Modified: Wed, 16 Dec 2026 03:16:09 GMT  
		Size: 330.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:0d5d39a895a7133eacdd1fd429cd0c89189bd1023fac431ddfc14fa079fe9806
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.2 KB (143202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8671fda986ab38262d1e01fc5195ca9bfb38cc164651d4cebacd24c615c0f15a`

```dockerfile
```

-	Layers:
	-	`sha256:9366acd2b5569fca84502b328ad801cbdd1161d051ff5021d2d18bc7f649adc5`  
		Last Modified: Wed, 16 Dec 2026 03:16:08 GMT  
		Size: 126.9 KB (126874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:687a9ebfc93948bcaef86472fca6b65939b0164ba1e8f6242d984da9c376cc94`  
		Last Modified: Wed, 16 Dec 2026 03:16:09 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json
