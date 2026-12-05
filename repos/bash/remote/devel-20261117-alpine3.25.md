## `bash:devel-20261117-alpine3.25`

```console
$ docker pull bash@sha256:d43ddc814b074e2330cf5160ab19b8194d2aac4fe4b64ac1378fde0b30156547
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

### `bash:devel-20261117-alpine3.25` - linux; amd64

```console
$ docker pull bash@sha256:c6fcbbc28c11e8aeaebf2df912757639daaf30568f6985c856be400f0c3204da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6926514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d33e3f906f6a4ecabe59181fbf89fe31d595e309ed4c338a58e8015e1bb3f7d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 22:54:46 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 22:54:46 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 22:54:46 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 22:55:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 22:55:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:55:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:55:21 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fbc2dde01741ba8c5d9881849a6ce198a96b1c904f23686c46c66b03ab3191c`  
		Last Modified: Fri, 04 Dec 2026 22:55:26 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1060e73c85f2202a8be683dde5da5aee1e650e574dfe7032d31478d6c9ab2913`  
		Last Modified: Fri, 04 Dec 2026 22:55:26 GMT  
		Size: 3.1 MB (3055641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2216fb3f31f57ebaa38cac7a25d463acb79c6cebbccb66d48dc545c47a5d63d6`  
		Last Modified: Fri, 04 Dec 2026 22:55:26 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:ac500038a551e5ab1858b4345163f67eb8fbe84f6d52ec52f2b2edd3cd2ae6ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.2 KB (136195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1c22261b533cf5039b8469404ed9089ad881b19c566add31fe95829cb2f72c0`

```dockerfile
```

-	Layers:
	-	`sha256:54829c55448b33b00b35eebf993954021bbed57a2250443a5d4b09d47b8740df`  
		Last Modified: Fri, 04 Dec 2026 22:55:26 GMT  
		Size: 117.9 KB (117907 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7260999e879b5daf4f7a4ddb66db151164eb3b134831d23d5cd9bfa32ec6b357`  
		Last Modified: Fri, 04 Dec 2026 22:55:26 GMT  
		Size: 18.3 KB (18288 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261117-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:75a197150e5b380a405cd137f855556dea0a9861ed8b3f1ed2f3845a12d2e5d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6594630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cae60d87932c068f5ecfcd5d8e3ff5a113c1d69be4c73f61b8c465b84c423bb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:19:58 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 23:19:58 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 23:19:58 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 23:20:43 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:20:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:20:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:20:43 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1e1b50a16c7e8d5bdc08de8650065fdae01e736c0a444b288bdede0f2cfe348`  
		Last Modified: Fri, 04 Dec 2026 23:20:47 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8adce2a94c7d77b7b7d7131a48aecbc1204c4fa9a91871476aa8a8fa404fff24`  
		Last Modified: Fri, 04 Dec 2026 23:20:47 GMT  
		Size: 3.0 MB (3015637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27fd41d55d0fd6eb1e411e962eeb170ffbf6159c9e89f2ec5fc9fb04b50854e4`  
		Last Modified: Fri, 04 Dec 2026 23:20:47 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:2b87bc5a1aca4518d9be64d52e7283654a0c40356fa1f77ef0efd2b8a36e7071
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.2 KB (18153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18b367ead29e785b83f419af3ba4af20f4969a0be198d400af36fd4c99e23f5b`

```dockerfile
```

-	Layers:
	-	`sha256:67c2f4fceaa67582b9d7debd45785cd0497c366f9688fc5559d5a16ffb7d8516`  
		Last Modified: Fri, 04 Dec 2026 23:20:47 GMT  
		Size: 18.2 KB (18153 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261117-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:25f0bf16adae74ef562512d34d0d60b2eed5db893e69cbebc16bca67bffec459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6250342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98bd12c4fa4283968d5ac248027e4ce9937588f12d02953374776c48650e19cc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:18:36 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 23:18:36 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 23:18:36 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 23:19:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:19:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:19:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:19:22 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95f55523c5bb009f8727649145357f413da7be390062c6b9308a9ac1c39fbe1c`  
		Last Modified: Fri, 04 Dec 2026 23:19:27 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af647dde37beb658b1bcd6df38e5bbef429f7d1d7558eec4ccb2134a8905495`  
		Last Modified: Fri, 04 Dec 2026 23:19:27 GMT  
		Size: 3.0 MB (2964037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:948b4e61ed603d18f57d3886221c1d906c3866088de10e89bebdbfb29023a464`  
		Last Modified: Fri, 04 Dec 2026 23:19:27 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:4185d2c101d6e4eab2567a1f06bd091a04e1fedfec4dccb70791b7985d6f7900
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 KB (135661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e97899a71adcfa3c90f2f10fab9f2a302f645cf6789834e6f4864c0767eeb753`

```dockerfile
```

-	Layers:
	-	`sha256:b029e234cd7bf5533543c64b7dd86b270c8ab770989b55f23e7c97c862181180`  
		Last Modified: Fri, 04 Dec 2026 23:19:27 GMT  
		Size: 117.3 KB (117293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41fb7627a117bae64bc34150a56ae44721d7bbcc65ab2662a18aae86f85b152a`  
		Last Modified: Fri, 04 Dec 2026 23:19:27 GMT  
		Size: 18.4 KB (18368 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261117-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull bash@sha256:dfb9f9c839ddb862dbbd9652a66ee16e55c827ebe85b1b44e32bfa84e22ef51b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7337111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8ac0e58f0ce94dce0baf3655e02b4edbd08cdeca7d5124c98b3621980f3158e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:16:43 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 23:16:43 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 23:16:43 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 23:17:28 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:17:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:17:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:17:28 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f44f9830519fca430a8a900ab697226dcb1b1f8c34e7a41217da27c13bd471f`  
		Last Modified: Fri, 04 Dec 2026 23:17:33 GMT  
		Size: 457.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b2ba00e74f42a2a322e90ad91bc73d78c272eb61bc8ed405a5809a68a64645c`  
		Last Modified: Fri, 04 Dec 2026 23:17:33 GMT  
		Size: 3.1 MB (3130999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:020545972c964928b64944980a80ec6d6b8becb5da9dc2adfda80e6449301883`  
		Last Modified: Fri, 04 Dec 2026 23:17:32 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:c5398b7e3f6c84f3721ae70db1a41426fcb322f345cfe6a9b680a1e23fce0e4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 KB (135705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70d8b6b56e0a9a911279de5b1aafec3a51cd954e0c8b23aec737acced8f56bf4`

```dockerfile
```

-	Layers:
	-	`sha256:a92313c5f5e0555f75734f7d0297bdfaa0342e9f7a6194617dfe65dbb617f202`  
		Last Modified: Fri, 04 Dec 2026 23:17:33 GMT  
		Size: 117.3 KB (117313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4734df8809bf7d80cc14ada5fed42484e3428e120cb4e182da8976c50b34e497`  
		Last Modified: Fri, 04 Dec 2026 23:17:32 GMT  
		Size: 18.4 KB (18392 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261117-alpine3.25` - linux; 386

```console
$ docker pull bash@sha256:8211dc3d96985f9a8c0a1953f4ece429c41060f646cfa2fa389542cbd7026020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6677202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b5ad7cbe2e3368aa52b81ee6434962d9b8cd935575bf8a170a58ec3602441ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 22:42:06 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 22:42:06 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 22:42:06 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 22:42:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 22:42:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:42:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:42:49 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1f74fd56e71100c3c575b4aae0dcf4f1d5508b8456bfd126f7c8f0dfafa7048`  
		Last Modified: Fri, 04 Dec 2026 22:42:54 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c842c11ca2757c8b982a89f891af0be7c9ce24d664f1344c9923dce8abbac70d`  
		Last Modified: Fri, 04 Dec 2026 22:42:55 GMT  
		Size: 3.0 MB (2982457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f73ee79acc10d2b04ead83f721c4fc66c3d8e564bf2a25c9f86aa5ec0cbb5ab`  
		Last Modified: Fri, 04 Dec 2026 22:42:54 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:e242b3bb7f651e2b1e33968c26dedf945ba245403b469d9d7912bd09bad3e0c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.1 KB (136138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:333325f4ba77ac9a05b616ab84fb109e939d6bf179e488cd2282c3709ad8bb78`

```dockerfile
```

-	Layers:
	-	`sha256:8565a08f43f1ea27ce99e2049c9af2be09af792e6c0c4da52fcf5165e9a4adba`  
		Last Modified: Fri, 04 Dec 2026 22:42:55 GMT  
		Size: 117.9 KB (117882 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7418439b0a08fd5f1d39268f25b78f1287df0f4d76659275bb932aee013f7878`  
		Last Modified: Fri, 04 Dec 2026 22:42:54 GMT  
		Size: 18.3 KB (18256 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261117-alpine3.25` - linux; ppc64le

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

### `bash:devel-20261117-alpine3.25` - unknown; unknown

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

### `bash:devel-20261117-alpine3.25` - linux; riscv64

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

### `bash:devel-20261117-alpine3.25` - unknown; unknown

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

### `bash:devel-20261117-alpine3.25` - linux; s390x

```console
$ docker pull bash@sha256:23a28a53f0e43a9e16b888e91cf6982e1a96abf26694de054a0880ba32b6f881
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6876985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd44ddc0e35233d14c550cc5fc25db29014b519f44c57693ad2fef92a50415ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:39:51 GMT
ENV _BASH_COMMIT=edeabcfb383d53ed90807ac2ce84d66f42721d31
# Fri, 04 Dec 2026 23:39:51 GMT
ENV _BASH_VERSION=devel-20261117
# Fri, 04 Dec 2026 23:39:51 GMT
COPY alpine-strcpy.patch /usr/local/src/tianon-bash-patches/ # buildkit
# Fri, 04 Dec 2026 23:40:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		for p in /usr/local/src/tianon-bash-patches/*; do 		patch 			--directory=/usr/local/src/bash 			--input="$p" 			--strip=1 		; 	done; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:40:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:40:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:40:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea550be9dea7b2afd9d7bde55920e3b966e4937008b59ebe6a84d2e4a4351608`  
		Last Modified: Fri, 04 Dec 2026 23:40:48 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670871d95aa6e95271c3bfe437c8b051a9be0565da58951fe2c86a5607b699af`  
		Last Modified: Fri, 04 Dec 2026 23:40:49 GMT  
		Size: 3.1 MB (3146789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3aa24d72298a9b05733020a42a80a4bbbc95cf0c035e9b3d1601941095834929`  
		Last Modified: Fri, 04 Dec 2026 23:40:48 GMT  
		Size: 331.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261117-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:3907811507927f40956e73ca2cb23e2180f25bb0b52f6558fd3345b95b4bc9a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 KB (135543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:067ffad62ef9dcc5a7486c5738c6ceb6f6f676e3e2e803313d3ef14a3b7ea85e`

```dockerfile
```

-	Layers:
	-	`sha256:ad63167ef1659e63954dfe55dfeccf7618cebf9303396e1da33e01024e349a0f`  
		Last Modified: Fri, 04 Dec 2026 23:40:48 GMT  
		Size: 117.3 KB (117256 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb23aa1f719f0ffb1ee6c6ce1be19a7e4b105d5953a862b52f147433bcab55b9`  
		Last Modified: Fri, 04 Dec 2026 23:40:48 GMT  
		Size: 18.3 KB (18287 bytes)  
		MIME: application/vnd.in-toto+json
