## `bash:5-alpine3.25`

```console
$ docker pull bash@sha256:02a52e20383bce4290b5745543107f01cd6a4647820c809625090f28fc2a718f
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

### `bash:5-alpine3.25` - linux; amd64

```console
$ docker pull bash@sha256:043b0a6d74d898e87d0d71b385d509d118efd291df5b549e392fb57fec94672a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6822969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:768c3907e404c74f668f30f16583f6c487778c8b77c7dfbdeded4d1510b85f0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 22:56:15 GMT
ENV _BASH_VERSION=5.3.20
# Fri, 04 Dec 2026 22:56:15 GMT
ENV _BASH_BASELINE=5.3
# Fri, 04 Dec 2026 22:56:15 GMT
ENV _BASH_LATEST_PATCH=20
# Fri, 04 Dec 2026 22:56:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 22:56:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:56:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:56:15 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8a5c2b771e0d0ec5019dcfa52952a4665bee7d8351ce3f9ebf0408fcc6b0f7a`  
		Last Modified: Fri, 04 Dec 2026 22:56:20 GMT  
		Size: 3.0 MB (2952552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98429b9146f1d51256ade2e6af52612b582cfe34ed99ea595faec70e6a32d338`  
		Last Modified: Fri, 04 Dec 2026 22:56:20 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:b493108f3bb4e9846c8e2067800429d26afc733d1595e1b0159ac6f372e1b7e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.0 KB (140041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0162b701450c4dc94a78b4193bde8b853aa87020f82d944cb62eb124ff51333`

```dockerfile
```

-	Layers:
	-	`sha256:efcf9cb4bd890e86f35b70d1e5559953cc89e795ea402e0cdbc70ffcc62f7e8e`  
		Last Modified: Fri, 04 Dec 2026 22:56:20 GMT  
		Size: 119.1 KB (119055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3443dd7c0fca487ed384d3643a178c85c462890a92efdc55c2d5a223622c603`  
		Last Modified: Fri, 04 Dec 2026 22:56:20 GMT  
		Size: 21.0 KB (20986 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; arm variant v6

```console
$ docker pull bash@sha256:fd810b23e79a4f05145ebe2b18c49efac777c3f2ec1b10baa886e05e62a166bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.5 MB (6491634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a7d7fd36b7e8b8e6505e619dab101ce0bd47ea1b2dc5c454924fa3b9df13fe6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:21:29 GMT
ENV _BASH_VERSION=5.3.20
# Fri, 04 Dec 2026 23:21:29 GMT
ENV _BASH_BASELINE=5.3
# Fri, 04 Dec 2026 23:21:29 GMT
ENV _BASH_LATEST_PATCH=20
# Fri, 04 Dec 2026 23:21:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:21:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:21:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:21:29 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:279c6fa1cdedafd427d09d210a0667ebafc75d26a3fabb9ab0b6a0d340c7dcb9`  
		Last Modified: Fri, 04 Dec 2026 23:21:33 GMT  
		Size: 2.9 MB (2913097 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb4e3ab4ad65827d0739cb2ba5893bfe098d615c5142299373565982db5daf0`  
		Last Modified: Fri, 04 Dec 2026 23:21:33 GMT  
		Size: 333.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:6899fb5383859c520b97e1581c1c5f3da308a7c93002b37d1f0fd3c270fd7b1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 KB (20883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db477f170b96eab99219e5ba0a486f53dcf2c9294afc4dfa221bf807348d7cbd`

```dockerfile
```

-	Layers:
	-	`sha256:826fd3f24b1873d65c94e20b86fbb5c9b4fa3dc618260726f8c3889ce8613083`  
		Last Modified: Fri, 04 Dec 2026 23:21:33 GMT  
		Size: 20.9 KB (20883 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; arm variant v7

```console
$ docker pull bash@sha256:9ca7659b27f0bd9e64cf73fd5ce8f19bcd9ec32cd30ccf1b0a4c4e37a459933d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6147483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f1b806d3ef9209069ca9f822f2744c761370e2bc366c4ee9544a7fa4090ddd3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:19:32 GMT
ENV _BASH_VERSION=5.3.20
# Fri, 04 Dec 2026 23:19:32 GMT
ENV _BASH_BASELINE=5.3
# Fri, 04 Dec 2026 23:19:32 GMT
ENV _BASH_LATEST_PATCH=20
# Fri, 04 Dec 2026 23:19:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Fri, 04 Dec 2026 23:19:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:19:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:19:32 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3665d9146adb7e017d2ecee7561197f8bb9e95606835cf3520c861a48a880135`  
		Last Modified: Fri, 04 Dec 2026 23:19:37 GMT  
		Size: 2.9 MB (2861632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4092dd5ff24cfafdedf42aed100437743ca4daf1fdb9706919ebbef3797fd205`  
		Last Modified: Fri, 04 Dec 2026 23:19:37 GMT  
		Size: 334.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:209d2292356dbe938b9ad77c79ea365b0494808d980523a34599446b81d86457
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.6 KB (139571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1505f1c3012a96afc2a88189fe2a78ca072607aa5eefb199873795bf0a870f6`

```dockerfile
```

-	Layers:
	-	`sha256:deb564f851bab32eb5c49c3d451e1e71093303fbe7279a48e5116bb52c1f95a6`  
		Last Modified: Fri, 04 Dec 2026 23:19:37 GMT  
		Size: 118.5 KB (118473 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88414fa8ecabb508d7f6605c3e02f01cb7ba18e917de757140bcaf7a8c2158d3`  
		Last Modified: Fri, 04 Dec 2026 23:19:37 GMT  
		Size: 21.1 KB (21098 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull bash@sha256:14573b3fa7ab41ae99f21caa999e27ad815acdba35957594f91800f2f026d7e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.2 MB (7229414 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d02ca499e8dda2f42616f2b5100c17caa85942bd5798a56f198331366d9c87dd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:51 GMT
ENV _BASH_VERSION=5.3.20
# Wed, 16 Dec 2026 02:12:51 GMT
ENV _BASH_BASELINE=5.3
# Wed, 16 Dec 2026 02:12:51 GMT
ENV _BASH_LATEST_PATCH=20
# Wed, 16 Dec 2026 02:12:51 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 02:12:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:51 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:125fc03143ea8cae99058516d8d7991d2411bcaf2e94f2c018591bc939f661e1`  
		Last Modified: Wed, 16 Dec 2026 02:12:57 GMT  
		Size: 3.0 MB (3019870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b72152ac65e4a638de0a75661589b19bb4fb698f77b836a1a7c624e4ce2bd8d`  
		Last Modified: Wed, 16 Dec 2026 02:12:57 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:90dfba8e5fe6c74639b6a2d34357b8e6058336890b71732362253e8bb7666ba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.3 KB (149311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf46be50788d184976e6e9d95c39abe0603117e53bf58d09d3bddfdeb1159dbe`

```dockerfile
```

-	Layers:
	-	`sha256:86cdfebc8b93f04ad38887e6d90290c3aab4fd4e459d9b9e5444662e4b34ab36`  
		Last Modified: Wed, 16 Dec 2026 02:12:57 GMT  
		Size: 128.2 KB (128173 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e37cdfd224b30f127925898aae1330cab7db140b72a5e5403771b6d2f6266d0f`  
		Last Modified: Wed, 16 Dec 2026 02:12:57 GMT  
		Size: 21.1 KB (21138 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; 386

```console
$ docker pull bash@sha256:743732761c5c00d6522f45ea969c32ac0a8f7cc9bbc63801707abc3f88668482
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6581586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3ec0bf86921159afc8ab9003d1f016334c8eeda15cd716f14c1edd262022737`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:14:40 GMT
ENV _BASH_VERSION=5.3.20
# Wed, 16 Dec 2026 01:14:40 GMT
ENV _BASH_BASELINE=5.3
# Wed, 16 Dec 2026 01:14:40 GMT
ENV _BASH_LATEST_PATCH=20
# Wed, 16 Dec 2026 01:14:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 01:14:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:14:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:14:40 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f6a3a5ebf4733b213918aebdeeebb8d8810f9cf70e8a549488423e4210ee58`  
		Last Modified: Wed, 16 Dec 2026 01:14:45 GMT  
		Size: 2.9 MB (2885025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72116f7f554df4c7524926d8c8d17e7003b025db2437cea9946d347c52e0afd9`  
		Last Modified: Wed, 16 Dec 2026 01:14:45 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:c3267e086ed78b8ae81f51c36f7777044bb3d90e69de45ca4273c2c01af4065f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.5 KB (149516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3e8bf84cfc46f0641152ac64f3f1decb1f194ba795f67fc588d5eee73e6d005`

```dockerfile
```

-	Layers:
	-	`sha256:d47c31dd2c086345ebabcc3b15ee24708cc6fe26412846084e3880d31fa2280a`  
		Last Modified: Wed, 16 Dec 2026 01:14:45 GMT  
		Size: 128.6 KB (128582 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1034ae3c29a88c25e34400a63f60307e50125c57cb7f743523d1247b658f7956`  
		Last Modified: Wed, 16 Dec 2026 01:14:45 GMT  
		Size: 20.9 KB (20934 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; ppc64le

```console
$ docker pull bash@sha256:6a8170fbb7f2840659b549a2d05e7cf9815717b7a81bc0daa094597ad21519ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7102334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af86ccf054bb7017ec95d80a2d4ea2c3ac454a5c76e8c2b3f0ec77701631f61e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 03:25:10 GMT
ENV _BASH_VERSION=5.3.20
# Sat, 05 Dec 2026 03:25:10 GMT
ENV _BASH_BASELINE=5.3
# Sat, 05 Dec 2026 03:25:10 GMT
ENV _BASH_LATEST_PATCH=20
# Sat, 05 Dec 2026 03:25:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Sat, 05 Dec 2026 03:25:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 03:25:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 03:25:10 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6c8ac6b2a8cbee4e534d41e5dba00ade2cecbe085033616de4d103cd0d551cc`  
		Last Modified: Sat, 05 Dec 2026 03:25:19 GMT  
		Size: 3.3 MB (3264779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78b43ab760fcfb114f32bb8671aaa17ad6f15cca906fd431a7f0a80330c0584c`  
		Last Modified: Sat, 05 Dec 2026 03:25:18 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:ca21d6dca58ae527b6a74f5115f65db9b20f42f1321b51bdce7a6d3eba553895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.5 KB (139516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26e844bb032609bc3cc42adaa5367bf1849087da82ecb8aab9c63eb193660256`

```dockerfile
```

-	Layers:
	-	`sha256:d86eaad5688235330a7d58c1f6769e36695319445010b91973b7cac466cf3787`  
		Last Modified: Sat, 05 Dec 2026 03:25:18 GMT  
		Size: 118.5 KB (118462 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d36e7acceace18b33d2b501b5a3fdcf0f37953457b709d1debbb56bc8b4cace0`  
		Last Modified: Sat, 05 Dec 2026 03:25:18 GMT  
		Size: 21.1 KB (21054 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; riscv64

```console
$ docker pull bash@sha256:a7e9c1f5e51c5bfcc7d41b66f6c5f97f4627384b0312eb24f7776f83846971af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6731348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c87235e734311c75e2f3ffbe1502bfe09f7f6f863f095b180ecae0b7c205b077`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 04:01:17 GMT
ENV _BASH_VERSION=5.3.20
# Sat, 05 Dec 2026 04:01:17 GMT
ENV _BASH_BASELINE=5.3
# Sat, 05 Dec 2026 04:01:17 GMT
ENV _BASH_LATEST_PATCH=20
# Sat, 05 Dec 2026 04:01:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Sat, 05 Dec 2026 04:01:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 04:01:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 04:01:17 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5592f726be65ee068d20438f0c1716943be3e6148e3aa0d659a825b839e016f3`  
		Last Modified: Sat, 05 Dec 2026 04:01:55 GMT  
		Size: 3.1 MB (3135023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a489056a48a3a4349656fa1694fc5de75598d719147b44ee1f855e704e4ef908`  
		Last Modified: Sat, 05 Dec 2026 04:01:54 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:89ef568e64f0e11d3a53a1794f7cdee75f31fe31e6aae0d7f3b7b7d903314040
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.5 KB (139512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c61e06fcc070f68e599590bf6a4c70c6a3db4531b2862f9ce23ace8246a555f1`

```dockerfile
```

-	Layers:
	-	`sha256:e9b0abd2223dda6b09fed3cb80e74d23c8c3df69097e2ab7ea0ff4f561a1adb8`  
		Last Modified: Sat, 05 Dec 2026 04:01:54 GMT  
		Size: 118.5 KB (118458 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05a8f667cd142dd2f43af3c71d10ce816b15056fea1dc2f032c939c5b3430e24`  
		Last Modified: Sat, 05 Dec 2026 04:01:54 GMT  
		Size: 21.1 KB (21054 bytes)  
		MIME: application/vnd.in-toto+json

### `bash:5-alpine3.25` - linux; s390x

```console
$ docker pull bash@sha256:4d4bd25ecfa72fef7b95d4d3a26292b01c38add0afd2f9a401ba169f5a0954b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6777545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50fd60fec559597ffd6e33d118388017c8ea8cb6b2716680babcb0a1d6d6a96a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:16:00 GMT
ENV _BASH_VERSION=5.3.20
# Wed, 16 Dec 2026 03:16:00 GMT
ENV _BASH_BASELINE=5.3
# Wed, 16 Dec 2026 03:16:00 GMT
ENV _BASH_LATEST_PATCH=20
# Wed, 16 Dec 2026 03:16:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bison 		coreutils 		dpkg-dev dpkg 		gcc 		libc-dev 		make 		ncurses-dev 		patch 		tar 	; 		wget -O bash.tar.gz "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz"; 	wget -O bash.tar.gz.sig "https://ftp.gnu.org/gnu/bash/bash-$_BASH_BASELINE.tar.gz.sig"; 		: "${_BASH_BASELINE_PATCH:=0}" "${_BASH_LATEST_PATCH:=0}"; 	if [ "$_BASH_LATEST_PATCH" -gt "$_BASH_BASELINE_PATCH" ]; then 		mkdir -p bash-patches; 		first="$(printf '%03d' "$(( _BASH_BASELINE_PATCH + 1 ))")"; 		last="$(printf '%03d' "$_BASH_LATEST_PATCH")"; 		majorMinor="${_BASH_VERSION%.*}"; 		for patch in $(seq -w "$first" "$last"); do 			url="https://ftp.gnu.org/gnu/bash/bash-$majorMinor-patches/bash${majorMinor//./}-$patch"; 			wget -O "bash-patches/$patch" "$url"; 			wget -O "bash-patches/$patch.sig" "$url.sig"; 		done; 	fi; 		apk add --no-cache --virtual .gpg-deps gnupg; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7C0135FB088AAF6C66C650B9BB5869F064EA74AB; 	gpg --batch --verify bash.tar.gz.sig bash.tar.gz; 	rm bash.tar.gz.sig; 	if [ -d bash-patches ]; then 		for sig in bash-patches/*.sig; do 			p="${sig%.sig}"; 			gpg --batch --verify "$sig" "$p"; 			rm "$sig"; 		done; 	fi; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 	apk del --no-network .gpg-deps; 		mkdir -p /usr/local/src/bash; 	tar 		--extract 		--file=bash.tar.gz 		--strip-components=1 		--directory=/usr/local/src/bash 	; 	rm bash.tar.gz; 		if [ -d bash-patches ]; then 		apk add --no-cache --virtual .patch-deps patch; 		for p in bash-patches/*; do 			patch 				--directory=/usr/local/src/bash 				--input="$(readlink -f "$p")" 				--strip=0 			; 			rm "$p"; 		done; 		rmdir bash-patches; 		apk del --no-network .patch-deps; 	fi; 		cd /usr/local/src/bash; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-readline 		--with-curses 		--without-bash-malloc 	|| { 		cat >&2 config.log; 		false; 	}; 	make -j "$(nproc)"; 	make install; 	cd /; 	rm -r /usr/local/src/bash; 		rm -rf 		/usr/local/share/doc/bash/*.html 		/usr/local/share/info 		/usr/local/share/locale 		/usr/local/share/man 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .bash-rundeps $runDeps; 	apk del --no-network .build-deps; 		[ "$(which bash)" = '/usr/local/bin/bash' ]; 	bash --version; 	[ "$(bash -c 'echo "${BASH_VERSION%%[^0-9.]*}"')" = "$_BASH_VERSION" ]; 	bash -c 'help' > /dev/null # buildkit
# Wed, 16 Dec 2026 03:16:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:16:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:16:00 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ac436cbabe3525dcee4b74684868ed436dcc90b42c437ec9ef71c691e4cfd79`  
		Last Modified: Wed, 16 Dec 2026 03:16:08 GMT  
		Size: 3.0 MB (3044167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5025f6d049919d0c02220e10b32c440d9ddd7cc7960a574b77c2982ab0119e4`  
		Last Modified: Wed, 16 Dec 2026 03:16:08 GMT  
		Size: 332.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `bash:5-alpine3.25` - unknown; unknown

```console
$ docker pull bash@sha256:181c7110d53529bdcad724aa4df03ac0052ee0e0a0263d4e2cc1d8c88ae754bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.0 KB (149008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8568f92e71e812a65fb5fb48876aa141f5e0a6f47dabdd2cdb74add5b4a063a4`

```dockerfile
```

-	Layers:
	-	`sha256:81ec0f70abf7f45f08b7ded0c7da710a466216c289c4a961605aa5dc605b5e36`  
		Last Modified: Wed, 16 Dec 2026 03:16:08 GMT  
		Size: 128.0 KB (128022 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39342ff1b97447d9db395567f226c120c192d267070fe54803e30111e3186522`  
		Last Modified: Wed, 16 Dec 2026 03:16:08 GMT  
		Size: 21.0 KB (20986 bytes)  
		MIME: application/vnd.in-toto+json
