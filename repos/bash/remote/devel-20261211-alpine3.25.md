## `bash:devel-20261211-alpine3.25`

```console
$ docker pull bash@sha256:8f518f3e4fb546140960c89583f0588e27abb9000b3370242df9d903bd545228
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
$ docker pull bash@sha256:8ca2192de9793050f1ea9eb35c3cb75db81b9b9b1e6dc98301d6d82f9847760d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6928350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f0d27099198f884e2f65c97c807687e919f8ba57baa0426a41c888a64669e11`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:23:21 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Tue, 15 Dec 2026 22:23:21 GMT
ENV _BASH_VERSION=devel-20261211
# Tue, 15 Dec 2026 22:23:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 15 Dec 2026 22:23:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 22:23:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:23:21 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:937bdb8d559dcc459c8d84482d4adad16dbccd0e9afa80d6f78cf303721c44c4`  
		Last Modified: Tue, 15 Dec 2026 22:23:26 GMT  
		Size: 3.1 MB (3057932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c4b0cd339a7840ad8dc4b6636c3d0298ed132e98e631ab0af666ed2ff025fc3`  
		Last Modified: Tue, 15 Dec 2026 22:23:26 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:4e995a99e6b85560d90a18e23e87b6eae4d6b2ff332ad4729b493d826867860f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.2 KB (134235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87d365fc695a6bfc69bf6fc4f06f376fd8a5aab0a2d6c6239ffb7d2ff8d52cfc`

```dockerfile
```

-	Layers:
	-	`sha256:a2de51ae6192841c7d71733155dec4f729051b6604fcddf0228d39780ad46c6e`  
		Last Modified: Tue, 15 Dec 2026 22:23:26 GMT  
		Size: 117.9 KB (117907 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e3cbf1efda661dc1526cffa33e24cf50386d45511a70e91339ce0f5aacd3d46`  
		Last Modified: Tue, 15 Dec 2026 22:23:26 GMT  
		Size: 16.3 KB (16328 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:472b7f0b0bf51d7821e86c90dce6ee5cb10fd05d98faa4387c069a86e2a1ab0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6595794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a90fc9c188ca3723ca44fdb36ed278051afa54b34b84aaa428d70cc148e478db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:23:35 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Tue, 15 Dec 2026 22:23:35 GMT
ENV _BASH_VERSION=devel-20261211
# Tue, 15 Dec 2026 22:23:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 15 Dec 2026 22:23:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 22:23:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:23:35 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cba2872114dc4f1ea389e6fa01e58de429029d4c1b12192f55246b0f2c2a564f`  
		Last Modified: Tue, 15 Dec 2026 22:23:39 GMT  
		Size: 3.0 MB (3017257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f597eb7ec3899100347ad9e73687ad4f387d91f09815f9a05fbfc211f6ed7fed`  
		Last Modified: Tue, 15 Dec 2026 22:23:39 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:6da9a7cb0093643eaf4889521360173fca6b150030cab3675e44bcc59fa39880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 KB (16192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d107463d0a38a32d138e75cb06001212cabb654b62f9eab4ba9b0639aecb8a1`

```dockerfile
```

-	Layers:
	-	`sha256:9761cda91647ba2885fb1992e6afd5e80062fb15b0984cf4dc893e486f3dd634`  
		Last Modified: Tue, 15 Dec 2026 22:23:39 GMT  
		Size: 16.2 KB (16192 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:devel-20261211-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:af4dee04f7f839dc8761858c0aa2df867be32d3de25afc61960e4873bab5d850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6251352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f2d3506554ab3c4fae2d0a1a9c08d4044d3e5079db1a83f26d14e3f1a118601`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:23:33 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Tue, 15 Dec 2026 22:23:33 GMT
ENV _BASH_VERSION=devel-20261211
# Tue, 15 Dec 2026 22:23:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 15 Dec 2026 22:23:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 22:23:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:23:33 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c223a60565ce981c0c054257d209d2470014b16f7e9225500be4c18b61518c1`  
		Last Modified: Tue, 15 Dec 2026 22:23:39 GMT  
		Size: 3.0 MB (2965501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1477ecebc16481f452dbfc21f54dd17768791b8b3f25f5c2a97e586abfa9cd01`  
		Last Modified: Tue, 15 Dec 2026 22:23:38 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:9090c373b9ae8db2622ad1b7168b390ac347e92b04550d035632586925b420af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 KB (133701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fd050e9d6a9280aefe57e188244a78d80ad9432ae8d16f2f84baae2750746f1`

```dockerfile
```

-	Layers:
	-	`sha256:34d2838a69d00986982aa1cf55e27467e4bad759653582d5de1cec189d393bac`  
		Last Modified: Tue, 15 Dec 2026 22:23:38 GMT  
		Size: 117.3 KB (117293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4885f46addd4262de2acd30e058150287411b6ff08c43a59d07e7364ce0dbb0c`  
		Last Modified: Tue, 15 Dec 2026 22:23:38 GMT  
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
$ docker pull bash@sha256:5bde8511bf9949a5cb7085a3b8dd9c806b6559e9e3d14edee07df148ca5f5587
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7212675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45b690e96c3b57ca6f4a51a7473fd24b3b5540331a73619c6c3b8ea1aa4c0d51`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:51 GMT
ENV _BASH_COMMIT=2fa8a809d29bbef275a5fc9a6fccd6bcf575b50e
# Tue, 15 Dec 2026 22:22:51 GMT
ENV _BASH_VERSION=devel-20261211
# Tue, 15 Dec 2026 22:22:51 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -T2 -O bash.tar.gz "https://git.savannah.gnu.org/cgit/bash.git/snapshot/bash-$_BASH_COMMIT.tar.gz" || 		wget -O bash.tar.gz "https://github.com/tianon/mirror-bash/archive/$_BASH_COMMIT.tar.gz"; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	bash -c 'help' > /dev/null # buildkit
# Tue, 15 Dec 2026 22:22:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 22:22:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0537be76fa3b923d38b0dadf9b5732aa80c8b2bc9d2b173ae8e4a698bf1f62b`  
		Last Modified: Tue, 15 Dec 2026 22:23:02 GMT  
		Size: 3.4 MB (3375121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80d3147f2666f6e6cb6690c87448c4444cb5aceb0149fcd0f08093d9cd9df9af`  
		Last Modified: Tue, 15 Dec 2026 22:23:01 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:devel-20261211-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:023ea20c532ff081484eb08563003e460bb6d4670fec78c9b0b1c643cca17493
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.7 KB (133662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddb1f55f3c53a581337c602c13ce853056ed1f1ed2bf221092ad97b3671e7a84`

```dockerfile
```

-	Layers:
	-	`sha256:3d8a9788f9b10594a8e381aa91bb7331e3579e4e237eb7fa03d24123a5c48889`  
		Last Modified: Tue, 15 Dec 2026 22:23:02 GMT  
		Size: 117.3 KB (117290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d31b053034b9ce0cebcd1cf7e174d98d0f232969d7b64af469b7ff7bcf5ba97c`  
		Last Modified: Tue, 15 Dec 2026 22:23:01 GMT  
		Size: 16.4 KB (16372 bytes)  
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
