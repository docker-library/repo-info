## `python:3-alpine`

```console
$ docker pull python@sha256:fa38928c7f3732e8d18a43dd4dba88c7d4531bb57fb2b5bfda6a7c5dccca7249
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

### `python:3-alpine` - linux; amd64

```console
$ docker pull python@sha256:26d2dffd352142540cf826ffdaa865d49c5288052372d2893b2d33cc34fd8d19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19885785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc33acb119b33109bc2376093e99abcbb84df5c0679558344ae2e442e01cefc2`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:08:35 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:08:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:10:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:10:59 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:10:59 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3257c640a0f21ba8b17d522a614767dadf5854919473d3b06ad3a38d7ac5d82b`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 412.0 KB (412010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518077365c4a994a21b74c9310864ea20d9db07437e9bf4bccad9b02fd0f08c3`  
		Last Modified: Tue, 08 Dec 2026 22:11:06 GMT  
		Size: 15.6 MB (15603442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46c452454f218c89ec1a8933310e5eacc0eedb955d385b4bbfd41bf81190b10d`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:20eaa792bd4a68fcfc22b952965211bcd43e21a56b82f5e302619aa59ccbc0c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.6 KB (644577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8693188ba9bfd3bc20134ab27124e5827bd2f54c38fe0406134b1a793c73f91`

```dockerfile
```

-	Layers:
	-	`sha256:b4d84f04280dbe7db8fd58cb087b4438ec833d393dd79f7d811a5f3ac5d91413`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 620.7 KB (620659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00c8b1b20bcbc9ca4cc05e7212c1a5ac87d115a31e98c6f3290e2c01fee83439`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 23.9 KB (23918 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; arm variant v6

```console
$ docker pull python@sha256:cdfb5efa13f7767511152d9ef05fa8d221a5aea0bc4c9b5218417391d523871a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 MB (19043782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d8e92b03ec4faa0df72570f1d2d4ca0d1a2507c392cba781224f1c7fcdd7595`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:12:43 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:12:43 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:15:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:15:35 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:15:35 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a7e0bc6d9d69a485c59e271822525859dba9f0d171806e19bdf35a71bb3ad17`  
		Last Modified: Tue, 08 Dec 2026 22:15:40 GMT  
		Size: 413.8 KB (413753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c65b7b5eed439d5d80c471d61d5e6adb857cb0719d8ab0bf628e225025bc07`  
		Last Modified: Tue, 08 Dec 2026 22:15:41 GMT  
		Size: 15.1 MB (15051578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c8dc197376a4e99ad0ae0ccc289443c44b1af6cea86793cc1dda856f9b0af4`  
		Last Modified: Tue, 08 Dec 2026 22:15:40 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:4597329b88a6379eccbbef41dcd7bd9bf5a3ee6ee87195d743f0f1faa1fa1f9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.8 KB (23841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a9dd5f050a9750c0e1a8e2e06fede35d9e74606b81ab21bc0b43af2c1a24c1c`

```dockerfile
```

-	Layers:
	-	`sha256:fb52602eb582ef14227d5bb2e03e574051215f103b882e55fb21e47fe5822aed`  
		Last Modified: Tue, 08 Dec 2026 22:15:40 GMT  
		Size: 23.8 KB (23841 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; arm variant v7

```console
$ docker pull python@sha256:ea7de70d38270855f0d00b0e39acc9562dcfb87fac1e4e40d16668c38e349bbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.3 MB (18294943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6334bc13efe38c1cf8aefd50fc89f83739904dcf3a14cacfb123f0fb185a7db1`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:50:01 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 01:50:01 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 01:50:01 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 01:50:01 GMT
ENV PYTHON_VERSION=3.15.2
# Tue, 08 Dec 2026 01:50:01 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Tue, 08 Dec 2026 01:52:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 01:52:57 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 01:52:57 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b1fb6cbdffecb335987704982cb8d3ad090af71816b14f73a66646c4a393c63`  
		Last Modified: Tue, 08 Dec 2026 01:53:04 GMT  
		Size: 412.4 KB (412401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d77228d07fee7ee11c74391561569e81b8365f5952b4ecc21831bd7ec93640b`  
		Last Modified: Tue, 08 Dec 2026 01:53:04 GMT  
		Size: 14.6 MB (14596776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a988297a7e3068a8cf51d170a1ed7d34e4497f6b42c377f50ca201e2688b38`  
		Last Modified: Tue, 08 Dec 2026 01:53:03 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:af92e1b4e86b2f65296002c079409dea54a0ad719eef7512ccfe6f76f3f36134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.1 KB (644141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27754baba60cec37aeaca6f2fcbf923ce5d8e051490e108478eaad3e5ae7cc5f`

```dockerfile
```

-	Layers:
	-	`sha256:418b4f9abdce8bb1f0a6697529419dac5581c0a92b9f4e1ebdd0e75fabd38d0f`  
		Last Modified: Tue, 08 Dec 2026 01:53:04 GMT  
		Size: 620.1 KB (620085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2203b07b55e4070c3fb4b9196cc37f8b1acae7fa3ac0217db0a7f1a086c57dec`  
		Last Modified: Tue, 08 Dec 2026 01:53:03 GMT  
		Size: 24.1 KB (24056 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; arm64 variant v8

```console
$ docker pull python@sha256:4162358953e30e37a58ca2ac758185abc36e3cff55874760b54accce540a5ee9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20244561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5fb037d07d904152570a48c049d8ddd15b0c2f568b67c3d9dbc1f3d2c2ce358`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:10:10 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:10:10 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:12:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:12:58 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:12:58 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cdd8bdb0445a950b644457508db7b8bec4c19140bd554052350dfba23426f5`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 415.6 KB (415583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80d9f9fb1a93898c2315ab9593472f42aa253476a90b8b1be71fa73728993b0b`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 15.6 MB (15623409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b5059c1bc6fea76f6a05b9fd21d2e20a56acb8e9dccf71c98412dcbafe7fb2`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:fbf0974cf1554fdcaac94e3d96194bc6103dd770f4d9f3e5952af3fffce9b0b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.2 KB (644212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dfd53e2ee07691813d0eac18eaab5b783c45df32b38a70bc55d1abbf0d604b0`

```dockerfile
```

-	Layers:
	-	`sha256:efcab4969ceeffd982e65705c76692348188dc80c59b3982ecb5073e6e5b69a6`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 620.1 KB (620113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c928001555550fa963ae7e835d16651d5e1f51d1373d5b1ef69af52e1430c35`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 24.1 KB (24099 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; 386

```console
$ docker pull python@sha256:3ce60752fe055254733ae418d5118638c441974d5de66de8c417c456e39de731
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.6 MB (19586188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353be898646eafebf59cc8e8f7737b8deb89c86ad169e7ae8bb76d779a89c51c`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:28:15 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 01:28:15 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 01:28:15 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 01:28:15 GMT
ENV PYTHON_VERSION=3.15.2
# Tue, 08 Dec 2026 01:28:15 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Tue, 08 Dec 2026 01:31:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 01:31:45 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 01:31:45 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87c56ec95760c097051bddbb182bd29b5e315f61e8e44edb058f6f11164f4037`  
		Last Modified: Tue, 08 Dec 2026 01:31:51 GMT  
		Size: 412.8 KB (412834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b2e0d33d83bdf12f0ed750eff5af7d53f4b29c304720f0fff1f3cbba0fc42f`  
		Last Modified: Tue, 08 Dec 2026 01:31:52 GMT  
		Size: 15.5 MB (15479147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0bdb56f8fa92ec91502b6752b677a51379fcc8265d643655b965e2625160c5`  
		Last Modified: Tue, 08 Dec 2026 01:31:51 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:ee0f6cb1f26855d89f1009957f70b9e3a9df91ac3ba6c7e1fce2609902442587
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.5 KB (644484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2edb52f08aeda7a934eeedcce96857381a27e6e88bc797111d861e6e7904e7f0`

```dockerfile
```

-	Layers:
	-	`sha256:ca71ee69f6ecdaa7f211a4c85a900c57e95d12946934b6c74a6ecd11c2a33b5f`  
		Last Modified: Tue, 08 Dec 2026 01:31:51 GMT  
		Size: 620.6 KB (620622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a72107a49188b5c1d4c9b000dc16d301c5a4084a7e9889b17a353a5102f697b`  
		Last Modified: Tue, 08 Dec 2026 01:31:51 GMT  
		Size: 23.9 KB (23862 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; ppc64le

```console
$ docker pull python@sha256:4870101a0992afb2c6374dc4ac9c37890c224b44bf8163951465bbed9e9ab063
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20562939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78678bc4b7aeb87bcb1ccaea17da06d44fc0178884a6b16ed810f8e17289a61d`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 06:04:09 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 06:04:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_VERSION=3.15.2
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Tue, 08 Dec 2026 06:09:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 06:09:29 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 06:09:29 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853d09cf70ba5d9ec3201c44d5970546813db56f5c82611e6e0bcde1bb73f564`  
		Last Modified: Tue, 08 Dec 2026 06:08:43 GMT  
		Size: 416.1 KB (416071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4564b6c340ff915e123db260742c183bd5f8568cfc0b5ddec873f583a8285e7e`  
		Last Modified: Tue, 08 Dec 2026 06:09:43 GMT  
		Size: 16.3 MB (16309403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:446c1c1bbcd35d94407aa18e7fabd90ceecffad4bd102467ffa6c3d0b91d486a`  
		Last Modified: Tue, 08 Dec 2026 06:09:42 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:a5c19a5eedcff3a20cb41b5fafec4b95b8a61d748adeffcc94c95c79ed97aae5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.1 KB (644064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8d97cec1a6efd96769bd16a8fe4b1d5857eccb249244b3a173e3878769fb767`

```dockerfile
```

-	Layers:
	-	`sha256:a0e3c485ab4bacbbc430e5f7a3ccbb6df6ab6008ab8f88f6ea3d08a1ba0aaa55`  
		Last Modified: Tue, 08 Dec 2026 06:09:43 GMT  
		Size: 620.1 KB (620074 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96367a0c8809e8e54fa1952e9353d07c0321c70df6078f36c5fd366b85d834db`  
		Last Modified: Tue, 08 Dec 2026 06:09:42 GMT  
		Size: 24.0 KB (23990 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; riscv64

```console
$ docker pull python@sha256:3c02904696951b216d5f3a2e41a58110852ccaa6cad0b4c2d3acbd8e9eb6bca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.6 MB (19552302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bad263f93516719060d34674cae58f1f1cbe8d0e7a062a82c29373fe4aeea605`
-	Default Command: `["python3"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 11 Nov 2026 23:58:04 GMT
ENV LANG=C.UTF-8
# Wed, 11 Nov 2026 23:58:04 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PYTHON_VERSION=3.15.2
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Thu, 12 Nov 2026 00:45:26 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Thu, 12 Nov 2026 00:45:26 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Thu, 12 Nov 2026 00:45:26 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e6486d8a6f6c4251efeeba10925bd3f3cbb74f4f252f18f29fc84e8d33aedba`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 412.5 KB (412493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eeb6d1b06d36568b1fb7f933877a0f76fdab7fd5177c7db9606daaa66cc999b`  
		Last Modified: Thu, 12 Nov 2026 00:46:29 GMT  
		Size: 15.6 MB (15558950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feec4d1b9a8af9cfeea4751a9edf9071e7320fe02f3cc569b9b9189521a95185`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:df033219f601c686963b1f91aee5a1f2b2a81d1c77e0089ffa45f57f8051750f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **643.3 KB (643275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d91fa94cb3eb2b7acd12311247cbfbf3234185b66345076f0caf38ae4faaa5ec`

```dockerfile
```

-	Layers:
	-	`sha256:581da8e561b774371de6dabf42c4066eaf846a67409527265247a75e4b4cafa2`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 619.3 KB (619285 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f1b5add7b53274e9f69f11637e0cd2489320aebd8a16bdf910fef28f03e3179`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 24.0 KB (23990 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine` - linux; s390x

```console
$ docker pull python@sha256:1015d270e3e7a74104120560a5f0d0f06887b14ee8932386f5c904da9e0a5adc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20159647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f31ad2a258d3bfc407e941442d4004a4d7ca92587d8a33d8d769d7c1c1fc2a7`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 02:22:20 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 02:22:20 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PYTHON_VERSION=3.15.2
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Tue, 08 Dec 2026 02:30:12 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 02:30:13 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 02:30:13 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d211fa43bbb26c30c9057c0cc7d1702703c97373bbe55e1d36e6ed3043848fc`  
		Last Modified: Tue, 08 Dec 2026 02:30:07 GMT  
		Size: 413.5 KB (413456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff99d3e83116b8fcc3c4b11ff74be35c1189aa0974c2a660d86a0cf44dd98a71`  
		Last Modified: Tue, 08 Dec 2026 02:30:35 GMT  
		Size: 16.0 MB (16016532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e65a8fdbfdce98a2a2b8eb1d4f22a0ae958a9d12ff2d6cb616d38c180d269fd`  
		Last Modified: Tue, 08 Dec 2026 02:30:34 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine` - unknown; unknown

```console
$ docker pull python@sha256:c86676442b236d61ab89656327715169792749c13c228887e895cb46b593c7e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **643.9 KB (643934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d70326268afd44bcd13d906d0ba85f0e4a00e02ff6c042651ed9817ab3d0732e`

```dockerfile
```

-	Layers:
	-	`sha256:7ef1efec9b1e063a96d3c60d8ff7606949fd37dcf0666c381bf1244a4cea83bf`  
		Last Modified: Tue, 08 Dec 2026 02:30:34 GMT  
		Size: 620.0 KB (620016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e6401ac5790a6850ad84588dfe0c493db9a657366b7c883043f1723e2b5aeb3`  
		Last Modified: Tue, 08 Dec 2026 02:30:34 GMT  
		Size: 23.9 KB (23918 bytes)  
		MIME: application/vnd.in-toto+json
