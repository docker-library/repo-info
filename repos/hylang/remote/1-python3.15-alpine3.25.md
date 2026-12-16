## `hylang:1-python3.15-alpine3.25`

```console
$ docker pull hylang@sha256:c24c6e0add6bc80537a691ca65757147609b66697d7f5e89604d7db65ba44ced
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

### `hylang:1-python3.15-alpine3.25` - linux; amd64

```console
$ docker pull hylang@sha256:4ceaad1d040cf68b40de1f18643b7e2e2adca01c7c0fee03bb1f34c366851162
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.9 MB (25853956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:230b82709419307c3f2b36753afaaf20bf5ff42ab8a579bec0957f456e6ee17e`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:46:54 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:46:54 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:46:54 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:46:54 GMT
ENV PYTHON_VERSION=3.15.3
# Wed, 16 Dec 2026 02:46:54 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Wed, 16 Dec 2026 02:54:53 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:54:53 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:54:53 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 04:12:40 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 04:12:40 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 04:12:40 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 04:12:40 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1fb7724a289e0548226f25596d0b17abda5ae73021be1232f10ca57525d5f35`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 412.0 KB (412011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3d1b016811f09f6d01f5c9ced013def32d4684bfe22e26e02006448969f4c11`  
		Last Modified: Wed, 16 Dec 2026 02:55:05 GMT  
		Size: 15.7 MB (15669195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e016779c9000d784d456644705f150649b1829075227a0c326527674e744937`  
		Last Modified: Wed, 16 Dec 2026 02:55:04 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b955d76b970c268030074ff9409b0892af192a9498e436ef96e02845c88aa2b3`  
		Last Modified: Wed, 16 Dec 2026 04:12:53 GMT  
		Size: 5.9 MB (5898687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:4889c32c3a95759fa2d9e2de6ea014bbbacd1359fe732152a50ef1ccc556afb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.1 KB (658062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db11d54445d3fdc34ac5b0f431cec52607f9d23099a42783590e5304ed897887`

```dockerfile
```

-	Layers:
	-	`sha256:8bb8a297d373ea52179df9e69d1f388c229ec660537048d9f365f13209adc33b`  
		Last Modified: Wed, 16 Dec 2026 04:12:53 GMT  
		Size: 646.2 KB (646243 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4a9ec58fe2dcaf6b2dc398ad9e13939a463590207a995d59a7939ee9e8a59e6`  
		Last Modified: Wed, 16 Dec 2026 04:12:53 GMT  
		Size: 11.8 KB (11819 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; arm variant v6

```console
$ docker pull hylang@sha256:f1aff61af2c744cfa24e64cf13fb6a0ec62e4c5966919f4bb01b21bea65d580a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24917625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dde2a6a7f592c13be81f79a180d8da4be8c99526a1740c7bdb79c0ce44a30e9`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:38:49 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:38:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:38:49 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:38:49 GMT
ENV PYTHON_VERSION=3.15.3
# Wed, 16 Dec 2026 02:38:49 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Wed, 16 Dec 2026 02:51:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:51:58 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:51:58 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 03:25:01 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 03:25:01 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 03:25:01 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 03:25:01 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d100cbd43dbe290ff8701821d91625f1383093a93f27ac31972df789790b13c`  
		Last Modified: Wed, 16 Dec 2026 02:52:03 GMT  
		Size: 413.7 KB (413720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c54229a9eca1e917a620e454bceedce0cc585943e2400edbd9a3cde1196747ec`  
		Last Modified: Wed, 16 Dec 2026 02:52:04 GMT  
		Size: 15.0 MB (15025575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdbfd96c12ee30ae5f9b14c2a3fd167e18362eb7b61e8485fb823049a9c97b40`  
		Last Modified: Wed, 16 Dec 2026 02:52:03 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b4e330271dcfd1d2ac491d50c4ed53afcfdbfa6129b5b8104ecc0849b781deb`  
		Last Modified: Wed, 16 Dec 2026 03:25:06 GMT  
		Size: 5.9 MB (5898647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:44b05aba6c4fce5c9efe4f77287db600d67fdf28a61e98a9a86fb17afd8537f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 KB (11779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5b00b2f2555fa5d3ac666b052bed548ed9795690aa52665ea170fb1cf0d5213`

```dockerfile
```

-	Layers:
	-	`sha256:cd4198590e7d299df44356b4489bca8965866e98141f005f8ff97c91bbe42993`  
		Last Modified: Wed, 16 Dec 2026 03:25:05 GMT  
		Size: 11.8 KB (11779 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; arm variant v7

```console
$ docker pull hylang@sha256:e6d3755f8097612bdc80789a788327996808fdaf3db6fd939cfea2eedfc15890
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 MB (24378612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83e044edd48ab745e923b7fb585a964b0370947540618e1b360001ccc3e32933`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:44:28 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:44:28 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:44:28 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:44:28 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:44:28 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:57:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:57:17 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:57:17 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:05:31 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:05:31 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:05:31 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:05:31 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b566db816f1eacf5a5fa9af24d472a18d79949d128baa51b0c947132dc8b299d`  
		Last Modified: Fri, 11 Dec 2026 23:57:24 GMT  
		Size: 412.4 KB (412410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3d68ff2fa4182cb09cd518cb67ecd2168a36b80e23126caf85cec895509d2a`  
		Last Modified: Fri, 11 Dec 2026 23:57:24 GMT  
		Size: 14.8 MB (14781791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b9fec58bf5e3e1956723f55c86c282b30040f9412d6cd8c41dd088cc9b8bf4c`  
		Last Modified: Fri, 11 Dec 2026 23:57:24 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f97b49862cda0c9593d2df16f1299976db953c6d467015c6583aec309ff3c1e0`  
		Last Modified: Sat, 12 Dec 2026 00:05:37 GMT  
		Size: 5.9 MB (5898647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:05a3d4e99b459ce7b09bec43edd180c3358b900619fe3ad89be3cbea69d20f41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.3 KB (642321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89c9db50ffb17222cbff1a8c18dff8106cc03b1495d83e31a047d156f92e6c08`

```dockerfile
```

-	Layers:
	-	`sha256:c94d895fb6dee7d2003b4db9a4b67165f0adfd0e6172dd70300023ed119b0367`  
		Last Modified: Sat, 12 Dec 2026 00:05:36 GMT  
		Size: 630.3 KB (630326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56ebcc19547c11a1f8d8235b91f984ccf0a3d3d189d0b60bd19610d0e9ac50ff`  
		Last Modified: Sat, 12 Dec 2026 00:05:36 GMT  
		Size: 12.0 KB (11995 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:8910053ec7dbdaf4904eec80c411f465e218504fb46cae8f727d3d7e80570ae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.0 MB (26016349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f285590e4ef5601c4763b5845a030d6c76cfad7d76bdeeafb4d87e244c7db82`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:48:42 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:48:42 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:48:42 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:48:42 GMT
ENV PYTHON_VERSION=3.15.3
# Wed, 16 Dec 2026 02:48:42 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Wed, 16 Dec 2026 02:58:08 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:58:09 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:58:09 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 04:43:01 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 04:43:01 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 04:43:01 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 04:43:01 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e01a318a3d6f9e6486713e593cfaa94963eb681586164cec95b0428900990f4a`  
		Last Modified: Wed, 16 Dec 2026 02:58:21 GMT  
		Size: 415.6 KB (415568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4cfe0c7864eba71de468ca345914040891ed5e76af4d554cba59d61d0a48da3`  
		Last Modified: Wed, 16 Dec 2026 02:58:22 GMT  
		Size: 15.5 MB (15492641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e036f747d89f75fed7688a74ab41f078d8d32563a3f05d6063156a49afe16a0b`  
		Last Modified: Wed, 16 Dec 2026 02:58:21 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:507cf33c566e59b408f45805a86253b967dac1ab8c4531b609b104fdd95ccf57`  
		Last Modified: Wed, 16 Dec 2026 04:43:13 GMT  
		Size: 5.9 MB (5898678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:64d7a9dd734f2c8e37370aec4402d9e5534ae6685ccc396d9da9fad0cfaf1a96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.9 KB (657898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2149d1d1d0f7eaa4fc102580488b78dc87e243a26de44b36a5d802916a64c2f4`

```dockerfile
```

-	Layers:
	-	`sha256:ee9946b83a035002eae632124a8e4b9563b2e1ee883610dc3221ee94fe69bca8`  
		Last Modified: Wed, 16 Dec 2026 04:43:13 GMT  
		Size: 645.8 KB (645831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:deb90ff85c3db7d02f26bb071048896eea4878ef40b80549adabf48620cfdf9e`  
		Last Modified: Wed, 16 Dec 2026 04:43:13 GMT  
		Size: 12.1 KB (12067 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; 386

```console
$ docker pull hylang@sha256:ca184c55216284e0529ae2a7c64d81260ffba8a8c37ce4f4874acfcdf3c8fda7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.8 MB (25758206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2a8ab201a6481d84bea1c9366c092d2f98a3558a4b57f8ea633e60dda9740b1`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:29:39 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:29:39 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 01:29:39 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 01:29:39 GMT
ENV PYTHON_VERSION=3.15.3
# Wed, 16 Dec 2026 01:29:39 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Wed, 16 Dec 2026 01:38:51 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 01:38:51 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 01:38:51 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 02:17:01 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 02:17:01 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 02:17:01 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 02:17:01 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4e7f48310580676093de039304e18c106d4810cb566a2bf495e1f18c8bd9443`  
		Last Modified: Wed, 16 Dec 2026 01:39:03 GMT  
		Size: 412.8 KB (412839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7ab0208f6529281f0620cfeb080fe23e04cee7efd839e47ad301d5231be0d76`  
		Last Modified: Wed, 16 Dec 2026 01:39:04 GMT  
		Size: 15.8 MB (15750212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62e56f112461e12ff83ed3dbe55fb720f514cce048abb9db7c2f94464c729687`  
		Last Modified: Wed, 16 Dec 2026 01:39:03 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5713cd71d260b4aa12d7a179763b37dc5512cde04e14824bf49120e10d04cce5`  
		Last Modified: Wed, 16 Dec 2026 02:17:12 GMT  
		Size: 5.9 MB (5898677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:08f7b9609812f52c0b340cca554897957ac26270a8a81f6d4a1e3d482650ea42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.8 KB (657771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:981870ed714ebe9ba6c42e7730b8d9a1656330c78c854c298b7c1e39044abc5b`

```dockerfile
```

-	Layers:
	-	`sha256:22559172ec07a6e35dd9517f6e22b91f8ef93857a7f5e0dae76f4936d5221f5a`  
		Last Modified: Wed, 16 Dec 2026 02:17:12 GMT  
		Size: 646.0 KB (646044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8fce6a02e0e76422cb61d9b745481dfb050566f9e079ba76b968a76eef3d2e80`  
		Last Modified: Wed, 16 Dec 2026 02:17:12 GMT  
		Size: 11.7 KB (11727 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; ppc64le

```console
$ docker pull hylang@sha256:a93a555c8e2b13a60284f6c16145800025a516cfb1e0476354d7c90580c6b846
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.5 MB (26511877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f9519b19308d9bab09a8eb3b4437666bcfb2ac5fa8fa5496f8b9618a35b48df`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:42:38 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:42:38 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Sat, 12 Dec 2026 00:41:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:41:36 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:41:36 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 01:48:56 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 01:48:56 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 01:48:56 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 01:48:56 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d609f6e1f353baeb65d231d32189344a5e3196575ef02b3f044538434e8ed807`  
		Last Modified: Sat, 12 Dec 2026 00:10:26 GMT  
		Size: 416.1 KB (416052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd6f65af12687ef10d7db1f2b80c82d6572dda242df60f6ff6c71edc895ace00`  
		Last Modified: Sat, 12 Dec 2026 00:41:49 GMT  
		Size: 16.4 MB (16359621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:955fb86a1448fff99bdbb59964f7b5f8a9838cb37fb6dfe7a452e98967e8682a`  
		Last Modified: Sat, 12 Dec 2026 00:41:49 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:443910f169479bfb9cb6de43c52ee0131409617fc7dc852d42d8992001a7a573`  
		Last Modified: Sat, 12 Dec 2026 01:49:07 GMT  
		Size: 5.9 MB (5898738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:32a8f28f555dc09c372c69efc007e70be2fc3638cf4eeaae2bdcb703b05ab4aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.2 KB (642234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67e537da81cc4334ab6016dd19160c45801dcde2adf5b9934a4574bb80e60091`

```dockerfile
```

-	Layers:
	-	`sha256:46d6c56653b5b1722cf8fcaa675807ad9d07159c481eff6c377ba520f24319b3`  
		Last Modified: Sat, 12 Dec 2026 01:49:07 GMT  
		Size: 630.3 KB (630299 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d9e067ba392e64bf062f0e1d3f271e97ba8620fa62024e0a6ce7b47dfba9d01`  
		Last Modified: Sat, 12 Dec 2026 01:49:07 GMT  
		Size: 11.9 KB (11935 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; riscv64

```console
$ docker pull hylang@sha256:768353342f1e21d020425dd31e935ab639830e4d02835447559035001ca41387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.5 MB (25459755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6175446fcb1948d0de9ab5f318ef8e61beed9147bd6c995e87fc3433a169c080`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:44:50 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 07:44:50 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 07:44:50 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 07:44:50 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 07:44:50 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Mon, 14 Dec 2026 17:00:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Mon, 14 Dec 2026 17:00:22 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Mon, 14 Dec 2026 17:00:22 GMT
CMD ["python3"]
# Mon, 14 Dec 2026 19:09:43 GMT
ENV HY_VERSION=1.3.1
# Mon, 14 Dec 2026 19:09:43 GMT
ENV HYRULE_VERSION=1.1.0
# Mon, 14 Dec 2026 19:09:43 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Mon, 14 Dec 2026 19:09:43 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14d5af609548179a655318177e317eb8d1430e47aca589b045ae47297f7aa7e5`  
		Last Modified: Fri, 11 Dec 2026 08:28:24 GMT  
		Size: 412.6 KB (412574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69baf873c9c0e78c71b2101bc331fe7941758fda18863dec7990aca45bcbbb8b`  
		Last Modified: Mon, 14 Dec 2026 17:01:14 GMT  
		Size: 15.6 MB (15551768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67369b142773e758fc407ef8dc50472aa97f9a3129de5c2071f8d4dd6722ae6c`  
		Last Modified: Mon, 14 Dec 2026 17:01:11 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5451ac710daeccb1ff6f680276e63b1e1cbea3f83d54a627530852b4f20bdc1`  
		Last Modified: Mon, 14 Dec 2026 19:10:24 GMT  
		Size: 5.9 MB (5899177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:b0a9364a54466da5ced4625cfd92aa56f5d4e2b80585a0a068186308bcc52590
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.2 KB (642230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cc57348d2e465f244c1a93bacb799423a7665d4ee5075d41936ffd43c6fa81d`

```dockerfile
```

-	Layers:
	-	`sha256:ca1b1e00658a59a229056300c2796d1de9d4dccad379b44a0e3366dd82c4a1f9`  
		Last Modified: Mon, 14 Dec 2026 19:10:23 GMT  
		Size: 630.3 KB (630295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4f539c6eb8548ae4fdee1bc729ef5f72dc9c1f3ef8fd7dfa6796f424f3243c9`  
		Last Modified: Mon, 14 Dec 2026 19:10:23 GMT  
		Size: 11.9 KB (11935 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine3.25` - linux; s390x

```console
$ docker pull hylang@sha256:3db24d5c478d32aa84a04b3091582b730df688fc080a34acda2af70cdc47a394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.1 MB (26070942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8347026e29f566c01e7b2af29fd39b9f81f13a7af44617115438a20294600cc8`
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
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Sat, 12 Dec 2026 00:02:14 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:02:15 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:02:15 GMT
CMD ["python3"]
# Sat, 12 Dec 2026 00:37:41 GMT
ENV HY_VERSION=1.3.1
# Sat, 12 Dec 2026 00:37:41 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 12 Dec 2026 00:37:41 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 12 Dec 2026 00:37:41 GMT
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
	-	`sha256:ebc5cc4191a665884bc99ec23f7c3ca17b150f1af347277046d0370f947e9d56`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 16.0 MB (16029257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20dea7ba02d00644f49d56a899094348d2e0169805ad72feabe374166341dce8`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f91faa546d42835a8787e4a26bbb266b116acacc9e4f772d148cea229b1de040`  
		Last Modified: Sat, 12 Dec 2026 00:37:53 GMT  
		Size: 5.9 MB (5898573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:0f596748fcf66b79b50fa67d19294b241464d6a99b13aafa13b2ee9f4226432d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.0 KB (642012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbe0237d085f35a4bc493facb9ccb114d946401ac7e5af627003bffa2a16fef3`

```dockerfile
```

-	Layers:
	-	`sha256:e275bd206802c1fe629a212927ede8ef48c2fda0d1d93d059485ae0024d39052`  
		Last Modified: Sat, 12 Dec 2026 00:37:53 GMT  
		Size: 630.2 KB (630193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc0ca2b3b37f7c11207d1fcc164f2bcf5293a8ee15361196ddb0ba6656965416`  
		Last Modified: Sat, 12 Dec 2026 00:37:53 GMT  
		Size: 11.8 KB (11819 bytes)  
		MIME: application/vnd.in-toto+json
