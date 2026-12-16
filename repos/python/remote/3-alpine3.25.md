## `python:3-alpine3.25`

```console
$ docker pull python@sha256:175553738f1ad1983687e70147f7d76a60b7ae3a9adc642666f776f84db07484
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

### `python:3-alpine3.25` - linux; amd64

```console
$ docker pull python@sha256:33739afe4a33b86553ae44e38e31b4b587186adadc77d8199a24207188f77a3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.0 MB (19950041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b125bdab5cb5a889aaea22fd1c05962c70c477fbd94d1617b558e555cbf04501`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:45:02 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:45:02 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:45:02 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:45:02 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:45:02 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:52:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:52:45 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:52:45 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54096a4afb45182b1af520ab063b8826551ea95fa923682a303c36e7847e6855`  
		Last Modified: Fri, 11 Dec 2026 23:52:52 GMT  
		Size: 412.0 KB (412014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcca60fc0daa7ee48b15c91995e72d5025708e740ed2d6cb82a1bb39b1e5359f`  
		Last Modified: Fri, 11 Dec 2026 23:52:53 GMT  
		Size: 15.7 MB (15667696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a12655f00a91280597390f2f0a02417064de3b58cc41060c909ec063e6cde48`  
		Last Modified: Fri, 11 Dec 2026 23:52:52 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:6b8937094a61770e216cef91474e20c769d73664929a06468f7f4df093b13914
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.7 KB (644682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00356be1f3b1616977bfe08933dda7c73ba0df597e5077ebdb1db7425e9523a6`

```dockerfile
```

-	Layers:
	-	`sha256:58f04b8467a2bb2d708238a3aa898c9f61140f51d40463c077ff1f548232b153`  
		Last Modified: Fri, 11 Dec 2026 23:52:52 GMT  
		Size: 620.7 KB (620659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91613f37c6ea5f64d4b73ee3662da7014b2ff45bb24ba84117df5f446c5e427b`  
		Last Modified: Fri, 11 Dec 2026 23:52:52 GMT  
		Size: 24.0 KB (24023 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; arm variant v6

```console
$ docker pull python@sha256:b103955a17fe53a3ae6c299aaffa9680fe614fb4941adda8dfa4598ca15c73a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.0 MB (19018134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a93aee6b76ed8613c6a1d031b4a1cfac3fae5d03e7b780459854b7405d48c0e`
-	Default Command: `["python3"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 23:44:26 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 23:44:26 GMT
ENV LANG=C.UTF-8
# Fri, 11 Dec 2026 23:44:26 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Fri, 11 Dec 2026 23:44:26 GMT
ENV PYTHON_VERSION=3.15.3
# Fri, 11 Dec 2026 23:44:26 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Fri, 11 Dec 2026 23:57:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 23:57:23 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 23:57:23 GMT
CMD ["python3"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7417c2fe5b1509127c9d9c12bb11fc5f12d299e84a02983326b3c18324a20544`  
		Last Modified: Fri, 11 Dec 2026 23:57:28 GMT  
		Size: 413.7 KB (413749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595a31e5e9a8a44ab33116208ce3818824d4870686077bae68441a6956032b3c`  
		Last Modified: Fri, 11 Dec 2026 23:57:29 GMT  
		Size: 15.0 MB (15025932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7ef05e66ac0590e88dccef454b98f42eb38e3500ed24e97a5e3c12a67f70863`  
		Last Modified: Fri, 11 Dec 2026 23:57:28 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:3b73bd8d0fb208d3409daf7cf83ecf6be3d6daa4c36484e6dfcc8a3ae117671e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.9 KB (23946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95be4f4a4de33a63cf9812136ed2008d3ba6c1f58fb8c06538a6b39e8624fb84`

```dockerfile
```

-	Layers:
	-	`sha256:abf49d7eb646d9739736392c682696c76991c2ca4699ccfefb4dbac92fefa94e`  
		Last Modified: Fri, 11 Dec 2026 23:57:28 GMT  
		Size: 23.9 KB (23946 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; arm variant v7

```console
$ docker pull python@sha256:30847a4fa83dd52cf2fc08fd882573760f2b920de9e09c4e35ec527bdb49eb1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.5 MB (18479965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5034b3ab4c70d4042112a822f75d3aca8d4fc0b13ae5908df11745889cc64aa`
-	Default Command: `["python3"]`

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

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:a94ac54577514ebeb4b1ccfd4478505a7640186bb3a113770e803b4fb9218c11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.2 KB (644238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dd19591f36ae87292db296c691ec934daf902b62a57731988d934fa3b3b8639`

```dockerfile
```

-	Layers:
	-	`sha256:836612c6ee4f2eb8b215a1ad4d29ee9f72e35ad43b10bcec0aea3f36289c8d8e`  
		Last Modified: Fri, 11 Dec 2026 23:57:24 GMT  
		Size: 620.1 KB (620077 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ef81a67394f780503a69daf9e106e7f23a2d74d4ed8db4f9dd8186642443998`  
		Last Modified: Fri, 11 Dec 2026 23:57:24 GMT  
		Size: 24.2 KB (24161 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull python@sha256:2972b0e6b9ba9ac29823f12e193e2cd29777f3c5d7f59491bed6d39d8f43a5f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 MB (20117671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10ff87ebb93900e5105263a852dc7d596e5b580ba74551a0e5c1a3c8d41f04ec`
-	Default Command: `["python3"]`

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

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:5c32f59ccb1810380a92884f0047ba6369fc0767506d0ebb578910b114f74cee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.7 KB (659688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1fbb52e66ce206d8be11e01e2cde9c4be6f8e138bce5baf3a06450c873f1a64`

```dockerfile
```

-	Layers:
	-	`sha256:d69cb5702aae5ecc12cf9fbeb2b4224a792506f99f0b93d82d8331e9557e4bfb`  
		Last Modified: Wed, 16 Dec 2026 02:58:21 GMT  
		Size: 635.5 KB (635483 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d313982f29b4b9203f6de58da31bf247d78fad02b6a86ff17ce8c78dcf18ad0`  
		Last Modified: Wed, 16 Dec 2026 02:58:21 GMT  
		Size: 24.2 KB (24205 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; 386

```console
$ docker pull python@sha256:16d45b013e328b5f876605c26944b242094f2b9ca2e6c30ae021dee2483507d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19859529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dee145f78b159d34cf9118fec99d0186eabcd00c8dbecb24ff0b9fdd8ea8e58`
-	Default Command: `["python3"]`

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

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:5736d7c71eebcdd9ec6b58c8d2c110ca4b05e10778e89ddd1f8a12bf1f41e07e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.8 KB (659799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7804f3c2f654d8ed86eb02b28ddabdb1bece5c33e496843279601f24c2b69db6`

```dockerfile
```

-	Layers:
	-	`sha256:47d8241d95f9575c4ea4c3987ebf25bed337c5472bc137edf9f2eb113215b6fb`  
		Last Modified: Wed, 16 Dec 2026 01:39:03 GMT  
		Size: 635.8 KB (635832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3084fc9b0b3702d430c927a40d5c973095da9e2e971a64abaf8d02c4326f9f3`  
		Last Modified: Wed, 16 Dec 2026 01:39:03 GMT  
		Size: 24.0 KB (23967 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; ppc64le

```console
$ docker pull python@sha256:367e5275a8d520a25498cb3770dd26321d51d2de78b813b73f5c9defeb0a38af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20613139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fe16be12b8e27728b0c2bac3c900e0f837e9ca7c2dceab5fa1196690b977d1f`
-	Default Command: `["python3"]`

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

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:d44bdb16b6e2050d2e8c264be7131729c3e97f9cfa02fbd4f926fe44bb04138f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.2 KB (644161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01b3cbf00ecea0c2597c998338e384fe82b11b3285a61083cee8d7996abc7af9`

```dockerfile
```

-	Layers:
	-	`sha256:96cd6d92ad3572c7707381ad22f8798d34b9a852cdd64f5ef3552fec510ebf46`  
		Last Modified: Sat, 12 Dec 2026 00:41:49 GMT  
		Size: 620.1 KB (620066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65dead55c453ed10451a09b11e9c4a7b8db4f8c82b33f99606ce9fa8e5e44672`  
		Last Modified: Sat, 12 Dec 2026 00:41:48 GMT  
		Size: 24.1 KB (24095 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; riscv64

```console
$ docker pull python@sha256:e6af4d7fe6e32fefe309d4d9c9af1651de7b0598ff82bb79eb16698e4ab7dea2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.6 MB (19560578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9c10e8d1ba52263adc087df9d499a91c086648de36e976d4770de693c6e5546`
-	Default Command: `["python3"]`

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

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:467a65e0d96765a7a3956c0b1a472138d87c12bbccb68fa51d6e16093173d150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.2 KB (644157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51ca7756928dfd03d5cc8c869e2fd38c7f2ae1c7c3ec14d46a7bf9bc5d5aeda2`

```dockerfile
```

-	Layers:
	-	`sha256:0a2fa64d3f8f9cb1c735ba8359553a4fc009dfda158d5365f1c408cf16107503`  
		Last Modified: Mon, 14 Dec 2026 17:01:11 GMT  
		Size: 620.1 KB (620062 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f76537a5b343f752d5cda999a6509bf6961dce60d718c5fb58ee584fb6b0dde6`  
		Last Modified: Mon, 14 Dec 2026 17:01:11 GMT  
		Size: 24.1 KB (24095 bytes)  
		MIME: application/vnd.in-toto+json

### `python:3-alpine3.25` - linux; s390x

```console
$ docker pull python@sha256:8705a83600ef433b66f9fea7fcf817efa6b09be1798d2e9dbf9cecd782b82b35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20172369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:469d5d187dbcb275e1db246eb07f916936c349f65827422b1082608986d1be1c`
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
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 02:22:20 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Sat, 12 Dec 2026 00:02:14 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 12 Dec 2026 00:02:15 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 12 Dec 2026 00:02:15 GMT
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
	-	`sha256:ebc5cc4191a665884bc99ec23f7c3ca17b150f1af347277046d0370f947e9d56`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 16.0 MB (16029257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20dea7ba02d00644f49d56a899094348d2e0169805ad72feabe374166341dce8`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `python:3-alpine3.25` - unknown; unknown

```console
$ docker pull python@sha256:8216a74f1fad46e955bc12b10d8936a05246ffe23470e98f857d309700d8e5cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.0 KB (644031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64ca1d86dbd68fcef1b18efc370127eadb2ead09ba5fbd8f55d07cc25a0d84bb`

```dockerfile
```

-	Layers:
	-	`sha256:4202e55b7c7a78b20d48901aa84c2a2e23df1859138336cb47fe9ddd1e48212a`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 620.0 KB (620008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e1d7cf369f6e9b256c8a86cb2641218158046aedbb537b586c6f32559d98bc0`  
		Last Modified: Sat, 12 Dec 2026 00:02:34 GMT  
		Size: 24.0 KB (24023 bytes)  
		MIME: application/vnd.in-toto+json
