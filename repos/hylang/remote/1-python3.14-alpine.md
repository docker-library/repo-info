## `hylang:1-python3.14-alpine`

```console
$ docker pull hylang@sha256:da0326248b0924e7e21eb895a0b1a82d12355a1e67065beb5c22fb05a7cf9574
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

### `hylang:1-python3.14-alpine` - linux; amd64

```console
$ docker pull hylang@sha256:bd8a5e946be50517105c909e4baad2c73771973625b7ab7db9f30686f297b732
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.9 MB (23896439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9797de373438400b26f52f2b1fc9700dd9808a675f2b2aac4224363be1869fa4`
-	Default Command: `["hy"]`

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
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:13:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:13:29 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:13:29 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:27:05 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:27:05 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:27:05 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:27:05 GMT
CMD ["hy"]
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
	-	`sha256:d70c7fe023f5e4b69a49a2d8f31c45ce9bee060df1a5e9e9384a56a3522800ae`  
		Last Modified: Tue, 08 Dec 2026 22:13:35 GMT  
		Size: 13.8 MB (13777216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:425d06b0437f81d11b7835821973965d3c249530eed7b9fd53e7e568cbbedd2c`  
		Last Modified: Tue, 08 Dec 2026 22:13:35 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f30b3e197fe9a61c3b40dafac3d176a0e1792d3256863a04ab94e7ae749283b0`  
		Last Modified: Tue, 08 Dec 2026 22:27:11 GMT  
		Size: 5.8 MB (5836882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:78389f0184b33714d7cf4b30e22a0d4e56d7e953f57fca028cc4e1dcd0802e65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **630.5 KB (630498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7d760e456708b7f592195a507dc2077ededdcf0263c6914adaa1799414abb7b`

```dockerfile
```

-	Layers:
	-	`sha256:e0b3a647b67882080c4974fa80f385690bcc1c29487b6f9a0045a5f0062f46f3`  
		Last Modified: Tue, 08 Dec 2026 22:27:11 GMT  
		Size: 621.1 KB (621142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86372565fcb6402a435c6960837ada872fb901f56c99f6d2a7b376a58248e8dd`  
		Last Modified: Tue, 08 Dec 2026 22:27:11 GMT  
		Size: 9.4 KB (9356 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; arm variant v6

```console
$ docker pull hylang@sha256:2e21601e3a2355202bcba0c64bef92622826937ce1d4ee0b307ab88ec8cde1e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.2 MB (23220465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2e3c2460d05bcebbd18736b30319d9ddae40a07c5d0e76e9fc6891da656323d`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:13:51 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:13:51 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:13:51 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:13:51 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:13:51 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:16:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:16:42 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:16:42 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:11:12 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:11:12 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:11:12 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:11:12 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:298e173b3c285763865f9a20e725e55a81b16507e95f1fb02db604c9e3cadc22`  
		Last Modified: Tue, 08 Dec 2026 22:16:47 GMT  
		Size: 413.7 KB (413748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3507015d3cda566ecbd284862739cd25adf70b4713758070db1dc32a6bf5bb6`  
		Last Modified: Tue, 08 Dec 2026 22:16:48 GMT  
		Size: 13.4 MB (13391266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336b369d5447a5d4dfa199f99f29cd04b7322b73dfb9232c3feccb54b57c6b90`  
		Last Modified: Tue, 08 Dec 2026 22:16:48 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76320ad3b6631e2aabc5c158df1356482eed96ef5e04a5d5865d0149339d333d`  
		Last Modified: Tue, 08 Dec 2026 23:11:16 GMT  
		Size: 5.8 MB (5836999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:a51cf2b2953c24d1f2083839f21aac52a39c9db5d96fe620ba720d0fc6517f8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fdb7924c401874a253c04a006c3c7c06344a8737f40ea697c50ef6f35840806`

```dockerfile
```

-	Layers:
	-	`sha256:4e28b5a3a40c7057873e69141bcad905da8d43b5f596e96b4ef64f41c6bb8d79`  
		Last Modified: Tue, 08 Dec 2026 23:11:16 GMT  
		Size: 9.3 KB (9253 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; arm variant v7

```console
$ docker pull hylang@sha256:afd2b8cfd54ab07831fa83d7472382fcc640e32682eeb52c7b61ac27f2fbee62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.5 MB (22516468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ec5d096d6fed6bc4df226d5c10f93627b17aabeedc2f312c8bd97693c59d25c`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:22:50 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:22:50 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:22:50 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:22:50 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:22:50 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:25:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:25:36 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:25:36 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:12:52 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:12:52 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:12:52 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:12:52 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45890d593e175433e4d9d93e33a243a3073d9beaf8be6571129d6ba676af5189`  
		Last Modified: Tue, 08 Dec 2026 22:25:42 GMT  
		Size: 412.4 KB (412402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf5457f8c708e30d1d485053b5d316182a3d0b5aa6e7f9e2eed1206d3ddd60e9`  
		Last Modified: Tue, 08 Dec 2026 22:25:43 GMT  
		Size: 13.0 MB (12981313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8926876aa8f59b3ed00a3f5c4811652a59472cc4459f94cc290ec44e72f4449`  
		Last Modified: Tue, 08 Dec 2026 22:25:42 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8231920deab26147287fd7b7f73fa7464eb4bf87a9f71870f9a66a12ceb10271`  
		Last Modified: Tue, 08 Dec 2026 23:12:58 GMT  
		Size: 5.8 MB (5836988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:d5afb427248421f514e5d9dc250a7721c2f5f12fcddb9a2c8eb3d05ae0d474d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **633.0 KB (633018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44b94912a73d51fd8093227887c7c80c9d7e806a4dbc15965deafa9f65a1ca41`

```dockerfile
```

-	Layers:
	-	`sha256:85fefaddb9e5f935f7aa3b5da1355114a721efc4dc40e2a5d5310b49c867ded3`  
		Last Modified: Tue, 08 Dec 2026 23:12:58 GMT  
		Size: 623.5 KB (623550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7172fe43b0461441220523c796b44bdfa99b3d1ac03b2864271373a971d50ce0`  
		Last Modified: Tue, 08 Dec 2026 23:12:58 GMT  
		Size: 9.5 KB (9468 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:111c163844d4ea7868ec74c47b3dc444067456370089d921e454332af8fc66ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.3 MB (24322499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c29d4342493dd2917a8f127499831c66edc8c25ce933eadb157219a18b6f7f9d`
-	Default Command: `["hy"]`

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
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:15:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:15:56 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:15:56 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:31:35 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:31:35 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:31:35 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:31:35 GMT
CMD ["hy"]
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
	-	`sha256:c1d418523a40824e9dd04df87aa55d247fb37a98b7ce501ea931ae029873b286`  
		Last Modified: Tue, 08 Dec 2026 22:16:03 GMT  
		Size: 13.9 MB (13864372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6712d02050d793b11658f1e5f0cdda67bfa00bec46acd86400b0c37f4280cb3e`  
		Last Modified: Tue, 08 Dec 2026 22:16:03 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d883a9841e2c1684300eb5f6aef303ad8d603a6ac08b159e79431c4f2b224c7f`  
		Last Modified: Tue, 08 Dec 2026 22:31:40 GMT  
		Size: 5.8 MB (5836975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:544bb858bd17368fcbb4f9e177481d307b44352b4924695a19fea9e41d8599fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **630.1 KB (630104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4aeee2cc1cb7ffbe1f07d409ffbf04e17957e6aa7d055eed8c89cdc320615f38`

```dockerfile
```

-	Layers:
	-	`sha256:6b87fc1a033f8041f0304e9fa3df1bc5946969e2b27f4d83b48c9b467c4f0d40`  
		Last Modified: Tue, 08 Dec 2026 22:31:40 GMT  
		Size: 620.6 KB (620596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cca65748cc4119486915f6ecfc5138b51697f51e5e7d662a73da0941b7bccda2`  
		Last Modified: Tue, 08 Dec 2026 22:31:40 GMT  
		Size: 9.5 KB (9508 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; 386

```console
$ docker pull hylang@sha256:92f4bdbf8fec57c1a4186768eac174abebd93c8eed6a553b2a2b3bc292aba399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23982856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d244daaac0268009f46cc4780190a11b2840e3d61f40bc05107a7cdebd2d78c0`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:13:13 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:13:13 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:19:25 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:19:25 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:19:25 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:12:18 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:12:18 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:12:18 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:12:18 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e85b3e5025376c5b4e5bbe3af67444e82010d1593904410ef3360c4d0d0b2fc`  
		Last Modified: Tue, 08 Dec 2026 22:16:24 GMT  
		Size: 412.8 KB (412838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:056d8600796f9c6200295fcd9ccf237e466c92be2ee7780f1a7dd59474b16ed8`  
		Last Modified: Tue, 08 Dec 2026 22:19:32 GMT  
		Size: 14.0 MB (14038876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd2240ba5b9b4249a5322751b5cdc8f32aecab80f37b5754b1d05b6cb02bcd01`  
		Last Modified: Tue, 08 Dec 2026 22:19:31 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48e5479bdfb26f67d6b6888ca03ebe4537ab635f2c7f8a4b806ecedbe7da9b60`  
		Last Modified: Tue, 08 Dec 2026 23:12:24 GMT  
		Size: 5.8 MB (5836939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:2b64f77ffd34e0464a61968e8c44282a34fee669a92eb03ad4bd3c8080d7566a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **630.4 KB (630401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d342e333b6ffa6d09c4d1cea8ba63d57e3722633c9c4c322e8c57275f376035a`

```dockerfile
```

-	Layers:
	-	`sha256:6fc98ef52b1fdb79e6e65ea9a0b6ec608217c6d6bdb21dd2d13758aeb08384bb`  
		Last Modified: Tue, 08 Dec 2026 23:12:24 GMT  
		Size: 621.1 KB (621097 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3eb4e932a31de76ef1ba3333071dbd4b9c0dd4f448f425a2a10c553e812e2d86`  
		Last Modified: Tue, 08 Dec 2026 23:12:24 GMT  
		Size: 9.3 KB (9304 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; ppc64le

```console
$ docker pull hylang@sha256:668347168c7a539be12df835eefff3ace2b505cc5ef1b4bb1b4ed6f2d0312cbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.7 MB (24743154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2931304f6aec67699289fa4cf46ae0cd5a63738a8ead4d2c2af8a74b099fcb0`
-	Default Command: `["hy"]`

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
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 09 Dec 2026 01:33:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 09 Dec 2026 01:33:43 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 09 Dec 2026 01:33:43 GMT
CMD ["python3"]
# Wed, 09 Dec 2026 02:32:47 GMT
ENV HY_VERSION=1.3.1
# Wed, 09 Dec 2026 02:32:47 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 09 Dec 2026 02:32:47 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 09 Dec 2026 02:32:47 GMT
CMD ["hy"]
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
	-	`sha256:c17fe53fb24a5a003125fc69c38b264a2d0c1aac13dbf5e617c6e55bfe3526ba`  
		Last Modified: Wed, 09 Dec 2026 01:33:57 GMT  
		Size: 14.7 MB (14652454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d5c8e1878b55d5a1fcf3f97ac7a5b78ce81c69c5eafcd9a62a8ce38b9860731`  
		Last Modified: Wed, 09 Dec 2026 01:33:56 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce75ffd99cf8417f6cb27bd9f747047400b9fdb13c4f1e1053039bf0a3566a20`  
		Last Modified: Wed, 09 Dec 2026 02:32:59 GMT  
		Size: 5.8 MB (5837163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:3ed1dc599685c2bd3684add560b767f2b9abfa6f9f0f6bcb323ef97748a07ae3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **630.0 KB (629973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:394266fb16017db39cb0e362fed39352ae08d18ab041d1866210d062a078530c`

```dockerfile
```

-	Layers:
	-	`sha256:e3d792114a4cb7843f0c7d94343935246a3434f6cac6394a4bd6644ffdc55dab`  
		Last Modified: Wed, 09 Dec 2026 02:32:59 GMT  
		Size: 620.5 KB (620549 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e3a8f0263d53a4c2a1cb399ec5247ff1736aea8746ebe73a7db8446d93ae56f`  
		Last Modified: Wed, 09 Dec 2026 02:32:59 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; riscv64

```console
$ docker pull hylang@sha256:3c14f055cc0c7d88925d5d7a988183f8f7162fe389e2de13236fba4ba0b8fea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.4 MB (23440734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45e9a2fbf145e3dedf5360d61b1ebfc118ab0638d3b3231c644166161917357b`
-	Default Command: `["hy"]`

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
ENV PYTHON_VERSION=3.14.10
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PYTHON_SHA256=de414a57119abef52784d8993e341d53aed635fc2b05c2607d9f98a2c5b72032
# Thu, 12 Nov 2026 02:23:12 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Thu, 12 Nov 2026 02:23:13 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Thu, 12 Nov 2026 02:23:13 GMT
CMD ["python3"]
# Tue, 17 Nov 2026 20:29:30 GMT
ENV HY_VERSION=1.3.1
# Tue, 17 Nov 2026 20:29:30 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 17 Nov 2026 20:29:30 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 17 Nov 2026 20:29:30 GMT
CMD ["hy"]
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
	-	`sha256:1a5c563648029a14cfff19b815a3567d569f67ac7ed077afd97e93b6a8cf3ce3`  
		Last Modified: Thu, 12 Nov 2026 02:24:11 GMT  
		Size: 13.8 MB (13766141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8afacc0bf8d531057c0fca4a0e57c511164eceec860f5a144137c803ace14ea7`  
		Last Modified: Thu, 12 Nov 2026 02:24:09 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05e974c9cd992c414c7ec526b19ee0127a27990ec4f8ce9b2f9776382db1f00a`  
		Last Modified: Tue, 17 Nov 2026 20:30:11 GMT  
		Size: 5.7 MB (5681238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:a2020fc0dd2948c169f4ff647100660b9c1c57dce7673ff68e46daba3c355f74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **629.2 KB (629190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:104e5e296354312527aabc8209c7bbaf7894447bea44e573a26fae0cf793b9ee`

```dockerfile
```

-	Layers:
	-	`sha256:71b7c5e6589ac4eabfa089c5bc8a8c8c98e62b3699ff7ed7934b0746f9af6c8c`  
		Last Modified: Tue, 17 Nov 2026 20:30:10 GMT  
		Size: 619.8 KB (619768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5065fb1e1475a88fcb13658f763c3518872022b66798647940ffce0e918555ed`  
		Last Modified: Tue, 17 Nov 2026 20:30:10 GMT  
		Size: 9.4 KB (9422 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine` - linux; s390x

```console
$ docker pull hylang@sha256:90a9a36e48549312bb17c568c73009b1e230cbf80b7757a701a08615035c5015
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24231229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d42f15f4b24915f12619555a8d041d4565525c707d7c7e6b26f94b0aec5572e3`
-	Default Command: `["hy"]`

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
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Tue, 08 Dec 2026 22:31:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:31:04 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:31:04 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:10:14 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:10:14 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:10:14 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:10:14 GMT
CMD ["hy"]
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
	-	`sha256:f0be8ac74b368f96b18ac63051255d62e486ec62d3a61732566d61d8eaa19227`  
		Last Modified: Tue, 08 Dec 2026 22:31:28 GMT  
		Size: 14.3 MB (14251182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f326aa9427cb406ac538ea93540d5c37a2532edecf3f387f5e81976ebccedf0d`  
		Last Modified: Tue, 08 Dec 2026 22:31:27 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42ffee504adc2eee2eaa3acf4eb47a97dd62a1a9cba17b4f612b04f336fde745`  
		Last Modified: Tue, 08 Dec 2026 23:10:26 GMT  
		Size: 5.8 MB (5836933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:ec55dc2caca5b0a0ead18dfbd0cc2b2a8eed74581214a7dbf6442cad75203d9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **629.8 KB (629847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bd1941fb37105d9a8c4b638dd4afe08d3daf88901cfaba1138fc044bb00bf4b`

```dockerfile
```

-	Layers:
	-	`sha256:df502489d54c3362db1e3f8071dd49385c375e1a149e1dbe7a0db0a6d7917329`  
		Last Modified: Tue, 08 Dec 2026 23:10:26 GMT  
		Size: 620.5 KB (620491 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea212c646936ad05622ab82933cd52963f72217fddafe3fa99dc5c37a0a4aeab`  
		Last Modified: Tue, 08 Dec 2026 23:10:26 GMT  
		Size: 9.4 KB (9356 bytes)  
		MIME: application/vnd.in-toto+json
