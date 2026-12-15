## `python:3-alpine3.24`

```console
$ docker pull python@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1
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

### `python:3-alpine3.24` - linux; amd64

```console
$ docker pull python@sha256:4b2126021179b460189967d4de2c3ad6eb1e2b8f9aee81a0743e4186a3edf1ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22575289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfcf58e837c9e435d27402e00ef5c5e593a85f8f804a847adbce14fb094db84f`
-	Default Command: `["python3"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:09 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:09 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:09 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:45:09 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:53:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:53:23 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:53:23 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c74bd04b16f0bcd7be892cac0897b6c3e773e73f77d78d65895c12a3b8000a25`  
		Last Modified: Fri, 11 Dec 2026 23:53:30 GMT  
		Size: 412.0 KB (412025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44d1d7b129baf3e15347d6d43c31105e491e7e3b1514c364b28a154b9553554`  
		Last Modified: Fri, 11 Dec 2026 23:53:31 GMT  
		Size: 18.3 MB (18309344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:028e930a2dda662164eafc06f69cf0f721b28624d032f7ddb71fa026a1301216`  
		Last Modified: Fri, 11 Dec 2026 23:53:30 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:afd582f0ad2b1ff53d3670f027c692a82b3aca493d01d2eedb598614607ca3a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.5 KB (641463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5b442dfd5a5b5c2258ab7538527df509f98adaadbce8180654226bd9f982efc`

```dockerfile
```

-	Layers:
	-	`sha256:adf7913a4ef21033707d56acae4bc04d7322aca7b1766f1566603d601575f609`  
		Last Modified: Fri, 11 Dec 2026 23:53:31 GMT  
		Size: 618.7 KB (618660 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63e90dce9657fb416802739f1353e498f59c6966ff17f023aa2cdb5bc3891369`  
		Last Modified: Fri, 11 Dec 2026 23:53:30 GMT  
		Size: 22.8 KB (22803 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; arm variant v6

```console
$ docker pull python@sha256:bc052fa55f0c198e088df772cf54d5880f032033abfb01b12065299a74377b95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21254683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81f85acb6d02b91c3fa2371ddc45e490755aaf7c69298c4e300d94cf29e10f6c`
-	Default Command: `["python3"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:12 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:12 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:58:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:58:06 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:58:06 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88edc55fd8c880e6bf650fe4313026d1de3f497c72cdf000be1542e09c262f20`  
		Last Modified: Fri, 11 Dec 2026 23:58:12 GMT  
		Size: 413.8 KB (413756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9efc0555b6ed34c7c86732922f240c7ce0d46e2c87350a134f728ba84cb43955`  
		Last Modified: Fri, 11 Dec 2026 23:58:12 GMT  
		Size: 17.3 MB (17282280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7cf96487d6684b80300492f490b11d14344e0dcc164ade3074d653d6b6dfb50`  
		Last Modified: Fri, 11 Dec 2026 23:58:12 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:16696c2e0a6d00081f3cad33620b659a4cfa9512d16a8901789428e03b34b102
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.7 KB (22694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75ba9c286a1e2790aea95c5769339642aede1fff7532f7bfe9fd3c0ad62fa708`

```dockerfile
```

-	Layers:
	-	`sha256:3eb841617c61662f50bea07100dbf438053f82b83dc3ca11426e006766bcdbbf`  
		Last Modified: Fri, 11 Dec 2026 23:58:12 GMT  
		Size: 22.7 KB (22694 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; arm variant v7

```console
$ docker pull python@sha256:27e26d1beb614ae701f34d0a86bdd1727a7813cf0b23543bbc444ea3b1fbe265
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20562098 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d3757ff32f5c6772497b3cd82072fde691e65bdf4c9dc3ba661790d68ed1f82`
-	Default Command: `["python3"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:12 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:12 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:45:12 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:57:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:57:45 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:57:45 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:027399d90a03b155aa3ab7e3e98dde8f2f5e1fb5576774138fe2e8e4b4c3645e`  
		Last Modified: Fri, 11 Dec 2026 23:57:52 GMT  
		Size: 412.4 KB (412436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8de222633b7efed5d8b7620f81de4c7d669832a8463e0c180c92458c29d05629`  
		Last Modified: Fri, 11 Dec 2026 23:57:53 GMT  
		Size: 16.9 MB (16881680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:884da9c7baac735438d3816dde20e4c17acd81aa7f4558ff4f8254ec31dc9ee6`  
		Last Modified: Fri, 11 Dec 2026 23:57:52 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:310f6088fa1abf4b27b7584f2145b39fa1a0ac4ea47566eadb7f1a064dd1eb03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.0 KB (640955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c97af98bd3f17570a39b2195bb206fcfcb2579c8d1fca2820d0e9aaf33a28fc4`

```dockerfile
```

-	Layers:
	-	`sha256:c1ed638b5e3158b9a98addb1ec78e1bfc7e5cc38fef427f9f3ce7392ff1b4f26`  
		Last Modified: Fri, 11 Dec 2026 23:57:52 GMT  
		Size: 618.0 KB (618046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:27e1debd92bcc0ea716ce4179b7842a888ab54646378863b5f8001930cf89f91`  
		Last Modified: Fri, 11 Dec 2026 23:57:52 GMT  
		Size: 22.9 KB (22909 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull python@sha256:4b1f8bab24f74709b08a5f010541cd75aabf0282bdd97776dd04156ead4cf97d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.0 MB (23033737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f30caad2dead6924a7f7fcc517b0c39fa0f9c6327dcd6f869eb706cd5b1f736`
-	Default Command: `["python3"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:44:56 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:44:56 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:44:56 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:44:56 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:44:56 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:54:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:54:45 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:54:45 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3403d85c94c83b56e9aa383b534bf080c392dbba951ff4d703db01d8b687e37`  
		Last Modified: Fri, 11 Dec 2026 23:54:52 GMT  
		Size: 415.6 KB (415579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80a16fc422d4dccbe6d4f6fce16da2a56eb55dba9180fa7a829684923413bcb3`  
		Last Modified: Fri, 11 Dec 2026 23:54:52 GMT  
		Size: 18.4 MB (18427316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f268c29eb68b91803d3af183180efa83f441434e2831896ed7fcb4b484e29053`  
		Last Modified: Fri, 11 Dec 2026 23:54:52 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:ee43e42daf825a5fd28809fef6318f2619fa61714c489d4d743d3414a0546959
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.0 KB (641003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70166d33800495c1a3ed3603c3bced4a7667dad0ed02fbdf08a091b45903d8af`

```dockerfile
```

-	Layers:
	-	`sha256:a94fdad735f47eb0ce15b3fd7dd3b0510d7da41140157a640dbef3785f36037b`  
		Last Modified: Fri, 11 Dec 2026 23:54:52 GMT  
		Size: 618.1 KB (618066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9af88438a024fa2475b11c4b7224beafaac900d400201c06b6c765bcbe960c03`  
		Last Modified: Fri, 11 Dec 2026 23:54:52 GMT  
		Size: 22.9 KB (22937 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; 386

```console
$ docker pull python@sha256:ae612accf1d06cad589248e0e16584933f29cbdee928b950c8742540c394cd53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.3 MB (22284749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b950f64ba6052baa173bd17e6b85b6d3b605374aee9eccc5f14fa3d5c3e1fef1`
-	Default Command: `["python3"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:03 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:03 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:03 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:03 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:45:03 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:53:09 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:53:09 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:53:09 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3240d4e93d2f6804ca5d8158cb994d54ce7dcfcb46d0111d6521c8438488cd3b`  
		Last Modified: Fri, 11 Dec 2026 23:53:16 GMT  
		Size: 412.8 KB (412809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50cd834e5d17a66a1128545b184c7cf64b30e267f92b385419cbce81a0e6c2e1`  
		Last Modified: Fri, 11 Dec 2026 23:53:16 GMT  
		Size: 18.2 MB (18191332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3215dd0a85ef665b2d17557e2c7279751446df71dc0c57549697952e169e5779`  
		Last Modified: Fri, 11 Dec 2026 23:53:16 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:3dff8263554bdcb056c42c4ba2c039451694e75993946dac7d140fee0004e58c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.4 KB (641402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd2430bfd7ee427298c2395533177acbfa812d204f515028cc901e3cd0d15885`

```dockerfile
```

-	Layers:
	-	`sha256:ce6de2f2ac400d5958f87765495907e62065d1bcff1fc1461c00e07c8b421451`  
		Last Modified: Fri, 11 Dec 2026 23:53:16 GMT  
		Size: 618.6 KB (618635 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c82896f494aa9cdc9af3cb53617b5e61b49f92f687bc6c340ffa9b0c78dd9fdd`  
		Last Modified: Fri, 11 Dec 2026 23:53:16 GMT  
		Size: 22.8 KB (22767 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; ppc64le

```console
$ docker pull python@sha256:034bb9663b1db7a546079b5b7b6774dd6b9a645e85616f198ec9d5fab5a41e8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.1 MB (23112344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcd535d25d42fcf85be4a7b91a7f7c93b8d4f455f9b24f143c7a5946270b73fd`
-	Default Command: `["python3"]`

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
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:42:38 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Sat, 12 Dec 2026 00:41:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:41:56 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:41:56 GMT
CMD ["python3"]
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
	-	`sha256:b46511d5e0ad82920e9802c30f8c970a08f8066746f1dff46cb792afa1b65eba`  
		Last Modified: Sat, 12 Dec 2026 00:42:11 GMT  
		Size: 18.9 MB (18874120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f630dfb1851343505b62bccc06f1e81ea65e53e6ef3555fe7664a773be142148`  
		Last Modified: Sat, 12 Dec 2026 00:42:10 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:698ebecc83f6208efcec3dbd73faecd85a94465d3d83bfd792ac3c0ac83ffff6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.9 KB (640894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6c6371684f8d14c36fad204caecbb720326793c69f9636d18576b39b012e949`

```dockerfile
```

-	Layers:
	-	`sha256:f59a9f0d3d35dcf1927fe8c5a760853bc2618bfc3b2a86b2962b9d20f087641d`  
		Last Modified: Sat, 12 Dec 2026 00:42:10 GMT  
		Size: 618.0 KB (618043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b322bac57251bd578e767e45f48c7f191a0846d04e234e848b81869bb1fc4e0b`  
		Last Modified: Sat, 12 Dec 2026 00:42:10 GMT  
		Size: 22.9 KB (22851 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; riscv64

```console
$ docker pull python@sha256:bc7f153a317750a21d8a3fb4dfd6a726b80d1e7679d6bb36edeb89c089a67494
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.8 MB (21842487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971c186ec418b8ee00e51c7312c3df2250b6c2b7c5693adfe64fb7099e7d1bfd`
-	Default Command: `["python3"]`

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
ENV PYTHON_VERSION=3.15.3
# Sun, 13 Dec 2026 05:30:41 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 15 Dec 2026 14:19:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 15 Dec 2026 14:19:21 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 15 Dec 2026 14:19:21 GMT
CMD ["python3"]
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
	-	`sha256:d78943cd5cb52a6d2055e7f7cb59deb4635173c6b8d35727163d87bae99bdfc9`  
		Last Modified: Tue, 15 Dec 2026 14:20:16 GMT  
		Size: 17.8 MB (17849087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:677a68f39c5f3c04e40cff93adc1623d023fdb739975183aee66e084c1e5e237`  
		Last Modified: Tue, 15 Dec 2026 14:20:14 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:103dfec14876859422e6ece8fed6d790238cd406f3344af1ec16943ca61868b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.9 KB (640890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0483b11c9c652c7d21bc8d15354c6353e1c099230a9def18644e477191052cd3`

```dockerfile
```

-	Layers:
	-	`sha256:f65c1ded170f66b0ae5dae1bd0b0d6ae42ed6104a6105859d45b62aa98036f23`  
		Last Modified: Tue, 15 Dec 2026 14:20:13 GMT  
		Size: 618.0 KB (618039 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea25b6eef370c3001c0f72a9ebe9d4310ca2b922d46cc480729945b2bed357c6`  
		Last Modified: Tue, 15 Dec 2026 14:20:13 GMT  
		Size: 22.9 KB (22851 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.24` - linux; s390x

```console
$ docker pull python@sha256:860e80ed0e0c191cbd14f1a8975bf47a89690f662511e292fee607e0a26aa6b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22571792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fed4e9f12efc1ecaa2a32b6124a47172601ebe0ca61c9d8dd55d7eccace6cdee`
-	Default Command: `["python3"]`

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
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:13:23 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Sat, 12 Dec 2026 00:01:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:01:55 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:01:55 GMT
CMD ["python3"]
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
	-	`sha256:531d2a90f802eb22c290d406953efbfc49469596852c6d912cfe0c9d6026d515`  
		Last Modified: Sat, 12 Dec 2026 00:02:20 GMT  
		Size: 18.4 MB (18437455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17f6bd12e14c6a88c857005d3ec97ed96813872afe7a0ab49c51ca12e38c8cda`  
		Last Modified: Sat, 12 Dec 2026 00:02:18 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.24` - unknown; unknown

```console
$ docker pull python@sha256:cfab012ba7a96057831c27005a43f28672bdba11a949cfd20c478ab9bf417ac2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.8 KB (640812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6e67ea124a7b6fe73e5717b4bfe34b115ccd35f1edf7d663b3d6f8c3259f6bf`

```dockerfile
```

-	Layers:
	-	`sha256:1b5cc499dc554e8870b34fca640602c1cb43ce97379d6df4beb721de48bbc8a6`  
		Last Modified: Sat, 12 Dec 2026 00:02:19 GMT  
		Size: 618.0 KB (618009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3a6564cc0db0476ef06d09412bab94642ade35df10cb0e0a5e8b7703dbde7c2`  
		Last Modified: Sat, 12 Dec 2026 00:02:18 GMT  
		Size: 22.8 KB (22803 bytes)  
		MIME: application/vnd.in-toto+json
