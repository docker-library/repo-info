## `hylang:1-python3.14-alpine3.24`

```console
$ docker pull hylang@sha256:23f548484137f60f3e9d7ed197e74f248a74949d0bf5b3fad7c0bc80febdc2c2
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

### `hylang:1-python3.14-alpine3.24` - linux; amd64

```console
$ docker pull hylang@sha256:5ff588d57799b2917ce6e431dfd29d5074b7cf80ae79c9c7b201901f5dc6d82e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.6 MB (26614497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d12d0ef12a4a73151c3a44a469c8a1875a3708b173637175a12defc34a52401`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:50:20 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:50:20 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:50:20 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:50:20 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:50:20 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Fri, 11 Dec 2026 23:58:27 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:58:27 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:58:27 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:13:41 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:13:41 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:13:41 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:13:41 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e3fd1f17adb299316f9fcd528a1acc1fd7480e43156b991a2714b5d240ea29`  
		Last Modified: Fri, 11 Dec 2026 23:58:34 GMT  
		Size: 412.0 KB (412021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fe9d89333d840b344b612f64a2ee4ff7f50c5565723c14334912c3125d07337`  
		Last Modified: Fri, 11 Dec 2026 23:58:35 GMT  
		Size: 16.5 MB (16511592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5f6abf3550ead94019e0734c66b2eb89f0b3b2b42e7ada93dd01645134afeea`  
		Last Modified: Fri, 11 Dec 2026 23:58:34 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a93871960839d2764ea42e24cb441ab519527ec7f5bc48e3a00315c9629e7238`  
		Last Modified: Sat, 12 Dec 2026 00:13:47 GMT  
		Size: 5.8 MB (5836963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:db5675127d48003473f38240585de5c7ce3387019a02a3571d9b02e46948cc0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **627.1 KB (627111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8468c0097028b1a6680f2a22116a89e5cc8fb552312913b24d153a43a8ca566`

```dockerfile
```

-	Layers:
	-	`sha256:fbde88f3866d113c6a3acd257a6c173ef923ad3e3920f0691019fe8e1a4fc0d2`  
		Last Modified: Sat, 12 Dec 2026 00:13:46 GMT  
		Size: 619.1 KB (619059 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e971608fdf72c6ab6406b00c0f998ec2eac791c6ba6a3e40dd41cf62cafde881`  
		Last Modified: Sat, 12 Dec 2026 00:13:46 GMT  
		Size: 8.1 KB (8052 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; arm variant v6

```console
$ docker pull hylang@sha256:a8c0b80b5e2a20b72544370d77243546c5788ac3cf05f35d42c0cd3df97c78f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.4 MB (25444464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66b21f1041bd7fc984155412e6289cb7c67363658dff166f10e86bb3fac1c6f0`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:56:37 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:56:37 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:56:37 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:56:37 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:56:37 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 12 Dec 2026 00:09:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:09:21 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:09:21 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:18:01 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:18:01 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:18:01 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:18:01 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9889a8295ab0eeefef4aa91e03f1095b731a547856fa4c286287aae8788e9f1`  
		Last Modified: Sat, 12 Dec 2026 00:09:26 GMT  
		Size: 413.7 KB (413733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d37a343cfe5883a114dc86ccd302402ad8342acd55fc08b34eb920212fb3a13`  
		Last Modified: Sat, 12 Dec 2026 00:09:27 GMT  
		Size: 15.6 MB (15635230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6198cbc098023150286c0df097c7688d83097defdf8d67004405af931fa2c63e`  
		Last Modified: Sat, 12 Dec 2026 00:09:26 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba3ec700507fecc44fa26291d5b4ec0cbff28d8f1d518774ee5b89daa60bfdc`  
		Last Modified: Sat, 12 Dec 2026 00:18:05 GMT  
		Size: 5.8 MB (5836852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:ddf2433e09167001cc2195a5b91ed8d7177b2ab274811eece3f11982b6d030d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 KB (7917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6ad2cfc1855e01f54b90fb98e69058c7452698d7e9586f1378c44f3c2892db0`

```dockerfile
```

-	Layers:
	-	`sha256:52089ac74f2e5c05c316f371e105edb1656475de7402014aeb22c49decf5a8fe`  
		Last Modified: Sat, 12 Dec 2026 00:18:05 GMT  
		Size: 7.9 KB (7917 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; arm variant v7

```console
$ docker pull hylang@sha256:d842d98e0cab89b8c9947f4247b6b3fc2db3ad368fade7cf30d5daaf369ceca3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.6 MB (24559914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68446c983a19a3eed681e5fa0af91f55d0e9d69d04744b73b1df20950dbd36df`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:16 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:16 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:16 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:16 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:45:16 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Fri, 11 Dec 2026 23:57:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:57:37 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:57:37 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:05:49 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:05:49 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:05:49 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:05:49 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972016d4c8003e9450d8caf2bc205aa7da780acf123eeb690fc00919e695c861`  
		Last Modified: Fri, 11 Dec 2026 23:57:44 GMT  
		Size: 412.4 KB (412407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d0586e14314aae69ebfd11cd1ced6c2cbc32248c343b75e0b80b85cea339f8e`  
		Last Modified: Fri, 11 Dec 2026 23:57:44 GMT  
		Size: 15.0 MB (15042537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb0945a5869be825eba0a9c808e49e38eefbb4871526cba77b44fb81fee59152`  
		Last Modified: Fri, 11 Dec 2026 23:57:44 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad4b74aec2d304309d41cf582335bcce99ba3cfec11e47e941fb5b9f9b59876e`  
		Last Modified: Sat, 12 Dec 2026 00:05:55 GMT  
		Size: 5.8 MB (5836988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:ffa0e3d3a3763f16829522ac76905f3e543002f4717d5fb7557b9731581bd202
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **629.6 KB (629567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2109efe1d3cd6d7eea8158d1caa8c6c275bbf0b644868889e661e914aad69900`

```dockerfile
```

-	Layers:
	-	`sha256:a0931c04dbadbe10b1706ce3a4a1dc846d60572c5a0a5be413cfd92d2f4d1aeb`  
		Last Modified: Sat, 12 Dec 2026 00:05:54 GMT  
		Size: 621.4 KB (621435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a9f1009697214d51ca3a4cf53dbebc450b2eb2210a2a256096b75ba3406c642`  
		Last Modified: Sat, 12 Dec 2026 00:05:54 GMT  
		Size: 8.1 KB (8132 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:3be342eeb5b59c0c9108199fbf126110f942343ce184c568d6fc15c3d4ffb0d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.1 MB (27141446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09c5adc9b303c21650b5b568b36444424d2e6a235eb0ebcac148a3be9f19233f`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:50:01 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:50:01 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:50:01 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:50:01 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:50:01 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Fri, 11 Dec 2026 23:59:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:59:15 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:59:15 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:14:25 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:14:25 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:14:25 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:14:25 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e335a438d5cf297cd14aa43c4b2d135d3e1e0151c2f1be6dad89675f1067f2dc`  
		Last Modified: Fri, 11 Dec 2026 23:59:22 GMT  
		Size: 415.6 KB (415572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a805ea799c6a678a263098ea5167de4703501a687816f9e39ab8efe27fd0fd5`  
		Last Modified: Fri, 11 Dec 2026 23:59:23 GMT  
		Size: 16.7 MB (16698115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a56458b64433975730afe60adaef90642c3a026fedfef159c0ef50aad2022c81`  
		Last Modified: Fri, 11 Dec 2026 23:59:22 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c43aa8da4e1996aed71c8c194f77f0cc1dd62b952b88c86d4def48533b849fee`  
		Last Modified: Sat, 12 Dec 2026 00:14:31 GMT  
		Size: 5.8 MB (5836915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:5454702f40a78b9fb004d8ee9b703f0112e2a8f94851c9a4cccb2c02469588f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **626.6 KB (626621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5959ffe770b1545dbc60c821bbae26ab59955a47a695085f47854a55f20e9c89`

```dockerfile
```

-	Layers:
	-	`sha256:943c79524eec4deebae065c8e54def2352800c6243bd57d8d5d0839005a58eff`  
		Last Modified: Sat, 12 Dec 2026 00:14:31 GMT  
		Size: 618.5 KB (618465 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:088f8bb2727e8066f7f0475d6b5fdc513acb7f9a7e37609726fb1bd2056c5d62`  
		Last Modified: Sat, 12 Dec 2026 00:14:31 GMT  
		Size: 8.2 KB (8156 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; 386

```console
$ docker pull hylang@sha256:3c8cf167abd3de13f29a9b8e2080054a73417b1373d38487aba5d770a3cc0731
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.5 MB (26475192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e80dc59add45d5123ac076ea1d3c4ff9b27d94af0462a83cdc234216462d4201`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:46:22 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:46:22 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:46:22 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:46:22 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:46:22 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Fri, 11 Dec 2026 23:54:51 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:54:51 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:54:51 GMT
CMD ["python3"]
# Fri, 11 Dec 2026 23:58:08 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 23:58:08 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 23:58:08 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 11 Dec 2026 23:58:08 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:938e4be55f44322c8f11929158b9cfd6ae7a01ffd6c02b4a222cff9c6b34f5f6`  
		Last Modified: Fri, 11 Dec 2026 23:54:58 GMT  
		Size: 412.8 KB (412813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a5a999d69eba7e3b7d0280c6ff062d6261fba28038e95816514f670a649b3e8`  
		Last Modified: Fri, 11 Dec 2026 23:54:59 GMT  
		Size: 16.5 MB (16544830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def0ef5720d82bd0012e0065151042302b0c3a54ae39db2b2a47b57aceced441`  
		Last Modified: Fri, 11 Dec 2026 23:54:58 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3f2672d8e9681d8841b4ea9a17efbdd446f3d2eb58a7c109e54b07ad1b19808`  
		Last Modified: Fri, 11 Dec 2026 23:58:13 GMT  
		Size: 5.8 MB (5836940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:c758122b072381cc6a900c6ebccc1b5f7df3e1a59fcac07c9cd4fdea5e75b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **627.1 KB (627054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e5a556fdb04cb5f5ba30e49bf3d156c949c8fe2e35076a63c2ecc3026e8242`

```dockerfile
```

-	Layers:
	-	`sha256:13d0cd8517e1f6daf5cfed582b1f1b6c4abf821132a3242257a79683523b9159`  
		Last Modified: Fri, 11 Dec 2026 23:58:13 GMT  
		Size: 619.0 KB (619034 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7b3df3302005a1e04599b2906f3bec20ae20b4fac7181535106699d06fb6d7f`  
		Last Modified: Fri, 11 Dec 2026 23:58:13 GMT  
		Size: 8.0 KB (8020 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; ppc64le

```console
$ docker pull hylang@sha256:90cbd167ba08550cfaf6c2fcfe55fa5c90ebeb290be30eeb730ec0a5275233a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.1 MB (27118395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b105179fb1dcdf8066f5d8fd802d05d06b20a4c842df004fa6bf8452187d873`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:42:38 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:42:38 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PYTHON_VERSION=3.14.11
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 12 Dec 2026 01:11:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 01:11:48 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 01:11:48 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 03:17:13 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 03:17:13 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 03:17:13 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 03:17:13 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe8178f546b22a437f64daf4d25663b45fafb0376f75e73f15b2cd059890997`  
		Last Modified: Sat, 12 Dec 2026 00:10:19 GMT  
		Size: 416.1 KB (416055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7c4f80a187fbaa5805bba130f5d44cd34cd1c151520c32d54cc4ceaa8cc160`  
		Last Modified: Sat, 12 Dec 2026 01:12:01 GMT  
		Size: 17.0 MB (17043196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12d6e3bff11585444afef6275f5e07f3d6a181947ea6d7bd50a96794592111cb`  
		Last Modified: Sat, 12 Dec 2026 01:12:00 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:079e26836946f70a1fa9155f9dafc01227f4355793c6704d1659d0f3b0ad55ab`  
		Last Modified: Sat, 12 Dec 2026 03:17:23 GMT  
		Size: 5.8 MB (5836975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:07c262d114dc59d6734ad97ba51084851e1fd1af70add4689b60349be90abb4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **626.5 KB (626538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a6681f711c50cb5c18cee4011a26fbeb3229007bad85a30237e31b9da269363`

```dockerfile
```

-	Layers:
	-	`sha256:d3d59c0c25f7775d568a673d4d0822f05486b03e2a861e1dfdd9f57e5fdc619e`  
		Last Modified: Sat, 12 Dec 2026 03:17:23 GMT  
		Size: 618.4 KB (618442 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ca98a6ef6dfce0e4a36099d8b95d47a6f0b34b580600ec7edfa9f005228d08d`  
		Last Modified: Sat, 12 Dec 2026 03:17:23 GMT  
		Size: 8.1 KB (8096 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; riscv64

```console
$ docker pull hylang@sha256:941109d0e6578b49f4a490eb399999353e2cea760e2d72f8fc3f4f07ecea1bfc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.9 MB (25925878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5e994b4e47e6629b7505e3fddd59fa2aa131a616e7393fdbc6ecae21f2fb7aa`
-	Default Command: `["hy"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sun, 13 Dec 2026 05:30:41 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sun, 13 Dec 2026 05:30:41 GMT
ENV LANG=C.UTF-8
# Sun, 13 Dec 2026 05:30:41 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Sun, 13 Dec 2026 05:30:41 GMT
ENV PYTHON_VERSION=3.14.11
# Sun, 13 Dec 2026 05:30:41 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Mon, 14 Dec 2026 22:49:43 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Mon, 14 Dec 2026 22:49:44 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Mon, 14 Dec 2026 22:49:44 GMT
CMD ["python3"]
# Tue, 15 Dec 2026 11:08:02 GMT
ENV HY_VERSION=1.3.1
# Tue, 15 Dec 2026 11:08:02 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 15 Dec 2026 11:08:02 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 15 Dec 2026 11:08:02 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e57e8b81d9b79fbacebeb278fe1fe1507e4480e01ce537bc205ee8402c9ab07c`  
		Last Modified: Mon, 14 Dec 2026 22:50:34 GMT  
		Size: 412.5 KB (412540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2c3bda0e7fa520db4710dba245e630e292e07cb4383a432bdaa161660adc6f2`  
		Last Modified: Mon, 14 Dec 2026 22:50:36 GMT  
		Size: 16.1 MB (16094939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31ddb44304c0d87374d3381ac9ff2bb2460219b8cf3d06f20d0bf2866d52be43`  
		Last Modified: Mon, 14 Dec 2026 22:50:34 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9bdc0153c3c2be37b8e49cebba0f24afbc4c762486ac3c16421a09babf9c963`  
		Last Modified: Tue, 15 Dec 2026 11:08:42 GMT  
		Size: 5.8 MB (5837541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:edc9e31cd46a1e8d60c15075e7e285437cd6def9b29e3be79aa493b95ed8eb32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **626.5 KB (626534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b91d62def811fc1147d09b99907f19bcdd84e8f38d40ad9eccd90d99c7988ca`

```dockerfile
```

-	Layers:
	-	`sha256:6c31480918ac6445a410e3dfe7d603ff99a82571be6f3aacaf84f2fc9a82fad5`  
		Last Modified: Tue, 15 Dec 2026 11:08:41 GMT  
		Size: 618.4 KB (618438 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3bcf10b3cca281cceb1cc1a5c308a13d1e9fe55407dc28e2141dd7dd1407d449`  
		Last Modified: Tue, 15 Dec 2026 11:08:41 GMT  
		Size: 8.1 KB (8096 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.24` - linux; s390x

```console
$ docker pull hylang@sha256:f010d67cb6f15a78477c5926ecc7579a65c07be6fdccfcba401d0f928ff7bc5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.5 MB (26463151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30ee743936f548ac2cd752f99cda4b7cce29a3eddff02d86fd3e3a7ec0ef4101`
-	Default Command: `["hy"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:13:23 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:13:23 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:13:23 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:13:23 GMT
ENV PYTHON_VERSION=3.14.11
# Tue, 08 Dec 2026 22:13:23 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 12 Dec 2026 00:19:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:19:03 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:19:03 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:57:55 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:57:55 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:57:55 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:57:55 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b199d7bc13db1a5824677a03e478571f89662c05cc94c921ccfdead01b32c5`  
		Last Modified: Tue, 08 Dec 2026 22:20:31 GMT  
		Size: 413.4 KB (413418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a67af8000d8b74b8256e6f4cffcedcd1f0d24effe086cf849232cb4470809362`  
		Last Modified: Sat, 12 Dec 2026 00:19:22 GMT  
		Size: 16.5 MB (16491824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:588ee05436ff2844651ba58ed6a7a8188d142d6483be53037720f8e5bad482d0`  
		Last Modified: Sat, 12 Dec 2026 00:19:22 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d6508650f0f7b4028b7d6b84ed0634b56a1c4ebbc64fff8925b692b13adcbb1`  
		Last Modified: Sat, 12 Dec 2026 00:58:06 GMT  
		Size: 5.8 MB (5836992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.24` - unknown; unknown

```console
$ docker pull hylang@sha256:b274882c79c12cfb26cf14b0a8c69bc0d0c5cd8200a78fad0434ed3d881150ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **626.5 KB (626460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d95a7deb02bc0951a0dd98a99e4462b890e2a53477979bb72de2110638c22eb`

```dockerfile
```

-	Layers:
	-	`sha256:9ce68638a4fe0e560832e937f5ab6450a78090c4b186e45bd236a28ee051ec0f`  
		Last Modified: Sat, 12 Dec 2026 00:58:06 GMT  
		Size: 618.4 KB (618408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab3be4b6525733b5430daf20c212aabaff88a0e576c16d8ed64d50facdc8f092`  
		Last Modified: Sat, 12 Dec 2026 00:58:06 GMT  
		Size: 8.1 KB (8052 bytes)  
		MIME: application/vnd.in-toto+json
