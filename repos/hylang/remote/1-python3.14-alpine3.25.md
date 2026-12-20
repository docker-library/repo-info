## `hylang:1-python3.14-alpine3.25`

```console
$ docker pull hylang@sha256:3a700586f574b2393f450d2db69a735089a53a56875afad7bd8a00a46d7cc294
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

### `hylang:1-python3.14-alpine3.25` - linux; amd64

```console
$ docker pull hylang@sha256:477a4ef76bf4bbd9d3d6f77300b228d09b888c4c1ec98fb9d5d9313f2f8a1f04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (23991137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0f6060fae3387dc84239f6fc8de534dcf5f793df85d70451e2b4c690efc9050`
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
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 02:46:54 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 02:54:09 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:54:09 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:54:09 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 04:12:46 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 04:12:46 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 04:12:46 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 04:12:46 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:329d1f8322bd8d2e80af9b3b4fab5eb9e77afe7fe87aeeebd84e1658d842f603`  
		Last Modified: Wed, 16 Dec 2026 02:54:20 GMT  
		Size: 412.0 KB (412027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f07887f7c136c4c87967d551b15c1f1b87b1479e4947228d6872059411742da`  
		Last Modified: Wed, 16 Dec 2026 02:54:20 GMT  
		Size: 13.9 MB (13868093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4592102327bed204ded95be25178b319d8c39e22dddbec12e976ea1ed53e034`  
		Last Modified: Wed, 16 Dec 2026 02:54:19 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83b4c5e767c944c336176631546bbad05e78b9bd1fac993594f294451e5aab88`  
		Last Modified: Wed, 16 Dec 2026 04:12:58 GMT  
		Size: 5.8 MB (5836952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:3a1bce7bc2f67db70c3e9227fc99fbac70fb22bb7df1e012a6b0d2aaf93966e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.6 KB (644636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be9e22e982156fd69c652544a4204bd0a9196baf755d6922dd3a41855a3dc1bb`

```dockerfile
```

-	Layers:
	-	`sha256:034963c001e9f9a1af8097f84cc2b8d26ed1cf24d9e49eb966faa83187936a6d`  
		Last Modified: Wed, 16 Dec 2026 04:12:58 GMT  
		Size: 635.3 KB (635282 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16ea2392d7f2a33a9c5dcf710e4e012f92c4809556f2e153aa8a8e40c7c5c36e`  
		Last Modified: Wed, 16 Dec 2026 04:12:58 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; arm variant v6

```console
$ docker pull hylang@sha256:83b67ba2d87fa931866de67daca0942b28b61a78ea5b0f34bd22b924a0a66f2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.2 MB (23209698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d56035b0f9af7af2d07003d7fd2510f7fa08c14e57374b8ca9c253a9bf46b861`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:39:00 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:39:00 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:39:00 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:39:00 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 02:39:00 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 02:51:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:51:23 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:51:23 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 03:25:26 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 03:25:26 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 03:25:26 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 03:25:26 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53bc0fd7193cc49110e11c587319aa14687bea16c22c29a9eca4b27d52413be9`  
		Last Modified: Wed, 16 Dec 2026 02:51:28 GMT  
		Size: 413.7 KB (413741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1917f3328b6a4656e67971a11716e44f10845342ea3febad607220235c990cc`  
		Last Modified: Wed, 16 Dec 2026 02:51:28 GMT  
		Size: 13.4 MB (13379291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c23eae29f98fc02660b889cd5f5f4de7c73a3b32107e94228f8e37648ef4206`  
		Last Modified: Wed, 16 Dec 2026 02:51:28 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612fc2d07ccbf6ffb6596fd59c86e6d62f4afdff1bb47bcedad1d802e117d837`  
		Last Modified: Wed, 16 Dec 2026 03:25:30 GMT  
		Size: 5.8 MB (5836981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:7bcc287065bd2b6b328bc5b6b22314ff1b5c1c817028032b10fde0c1a6af49eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f86841614533d046b2cabcc795d5f6121691ed9fd906b19aa3f41395ff09439`

```dockerfile
```

-	Layers:
	-	`sha256:fc1bc9f0c8e4bf1f4aa8e8bd93b4a59443b53a872b19b5416a3ab32d0a239721`  
		Last Modified: Wed, 16 Dec 2026 03:25:30 GMT  
		Size: 9.3 KB (9253 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; arm variant v7

```console
$ docker pull hylang@sha256:ffda3ba95679dfce500aa6128ba49142381e712b0837bfbebca922c2497f66d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.5 MB (22472283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb6b43b7bb21fad5c5e564b58a8a363a361018504b5635955a22bf14baf0fbc5`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:49:16 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:49:16 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:49:16 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:49:16 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 02:49:16 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 03:01:12 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 03:01:12 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 03:01:12 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 03:38:06 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 03:38:06 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 03:38:06 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 03:38:06 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee51adb4becdc5425700dfc0ceeb7d4eccba3ddff9b5e78f74ed69dba9b9228f`  
		Last Modified: Wed, 16 Dec 2026 03:01:23 GMT  
		Size: 412.4 KB (412403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd150f198ce9a04ec7798f188f49a32ebc56d36ae9e15666b3cc7e633cd28a9`  
		Last Modified: Wed, 16 Dec 2026 03:01:24 GMT  
		Size: 12.9 MB (12936018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca71217827cdbf00fd958862c2fae48104e28a34907948c8895190425db0af1`  
		Last Modified: Wed, 16 Dec 2026 03:01:24 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0199b803139b29fc7b8e69c0b88546a06dbc0a81cfd856daa7f6a1f6483a4b60`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 5.8 MB (5837087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:1c5c16cd4cc4b7d4b774600d0b45336892a58d13b229bfd00bf554553024cd82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.4 KB (647361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db264d043f53dc632a989e9cda4e6e92028762fd3e1e448df4be9826c60fcefe`

```dockerfile
```

-	Layers:
	-	`sha256:a7fc27937574174400f667dd535263b4ea5a14d17810e312b8804c92784ebea1`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 637.9 KB (637893 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff4abb29d5267247d09d2402dc0ee1fddba860e0ce9e751dda1372978a7e09c9`  
		Last Modified: Wed, 16 Dec 2026 03:38:18 GMT  
		Size: 9.5 KB (9468 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:892b2c9ee853d3b2c82a9eebba30fa22928e92f86d3ca286fe595cbe6bd5d1d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.2 MB (24226596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:774ff524989b13a4c95b18b6457e609d88beb0c40e3f2fb57395a95844ef46f5`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:53:35 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:53:35 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:53:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:53:35 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 02:53:35 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 03:02:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 03:02:32 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 03:02:32 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 04:43:07 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 04:43:07 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 04:43:07 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 04:43:07 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0530059da67d9f07d342e7dfafa3c32a7504f8f3ed68d17a84be6ebfb2e724f3`  
		Last Modified: Wed, 16 Dec 2026 03:02:44 GMT  
		Size: 415.6 KB (415580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80b80074b8aa67cd1e242a4874e95f4ca2e52a569825ee2be5eeb6e3981774a`  
		Last Modified: Wed, 16 Dec 2026 03:02:45 GMT  
		Size: 13.8 MB (13764577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8af6d92394775bcf7a1f9ae9287c1f7eddeec67f9e946e0161151281fc018db3`  
		Last Modified: Wed, 16 Dec 2026 03:02:44 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac245d40aeae83676b1b0a5c3c0f3f60538132022f39d30f2f79f339693cef2e`  
		Last Modified: Wed, 16 Dec 2026 04:43:19 GMT  
		Size: 5.8 MB (5836980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:7184f25bb6e64a3af3ae0e949b56096a6ebf2cbc458f99d782d1a5e737be80b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.3 KB (644278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f18534f04574d2253c7c355574654a160287c017a20fe7a3e0fc02adf53f62`

```dockerfile
```

-	Layers:
	-	`sha256:265f1170ea3cf54173464f3a51fbf964fed3336f511b3bc52192723c759e7c19`  
		Last Modified: Wed, 16 Dec 2026 04:43:19 GMT  
		Size: 634.8 KB (634771 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3d44513db6f081b9fe3be05e2059bcd9ebcc9144720babe3944d216ece798e8`  
		Last Modified: Wed, 16 Dec 2026 04:43:19 GMT  
		Size: 9.5 KB (9507 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; 386

```console
$ docker pull hylang@sha256:2311c00bcf33b5d580656fcd9d6ab393beaff244a40313aae3238b48ec75914d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.0 MB (24046527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd0299260dcf00d0a63b2e397cb9b2c0614fc3b992e9faaad9dd0086ad2f6931`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:29:43 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:29:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 01:29:43 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 01:29:43 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 01:29:43 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 01:38:08 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 01:38:08 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 01:38:08 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 02:16:48 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 02:16:48 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 02:16:48 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 02:16:48 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4eb760e55d0d927d07e3ab137ba444622c0a79e5ccf410cd9bff5f0e6e09731c`  
		Last Modified: Wed, 16 Dec 2026 01:38:19 GMT  
		Size: 412.8 KB (412801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d918c1acbe1d115270edd246e29f8be7717bbff6180b7b3ce75e643eb28a42`  
		Last Modified: Wed, 16 Dec 2026 01:38:20 GMT  
		Size: 14.1 MB (14100329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:865a7cb2da3767752fea0898426d37f3d43e627529aa47e75700bc7aed97222b`  
		Last Modified: Wed, 16 Dec 2026 01:38:20 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c23d6f601dd03addaec2c345f4b93234ce88120651281a0389420565c7f301b`  
		Last Modified: Wed, 16 Dec 2026 02:16:59 GMT  
		Size: 5.8 MB (5836919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:3e09455c101bd6b6b8111f703b09af3b012cf68c501450ef722fa005978ca1c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.4 KB (644434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4885160c0a7c41c4dd07a066b72400dd62a64a8bf17b9157e8ca531b0257c165`

```dockerfile
```

-	Layers:
	-	`sha256:70d409569e5ba27751367760756b7c59e6d24b0a45aa247bef52bfb01f1709f9`  
		Last Modified: Wed, 16 Dec 2026 02:16:59 GMT  
		Size: 635.1 KB (635132 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b04e866f526718561975a68898a218274c03c2aa988aa62a3faf98005663673b`  
		Last Modified: Wed, 16 Dec 2026 02:16:58 GMT  
		Size: 9.3 KB (9302 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; ppc64le

```console
$ docker pull hylang@sha256:70a8b31d1e2c7182290ac2d6aa4f470664de03b323a5128966242feb22242c27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.6 MB (24620889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d14c0111e23a893a03dd2dd16422fbbda3672c61cff6152d1f3741fdd8c016a`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 05:07:52 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:07:52 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 05:07:52 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 05:07:52 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 05:07:52 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 05:59:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 05:59:14 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 05:59:14 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 11:12:02 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 11:12:02 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 11:12:02 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 11:12:02 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8d61f54602f7d26c275a69d10a9c09e17ca23a34774e0dadd864ea7ecb3fac5`  
		Last Modified: Wed, 16 Dec 2026 05:32:12 GMT  
		Size: 416.1 KB (416080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd20d30f43aa01b5eafe2f21ae304301bceb7aa657ad19e1dbc75a75a53a8ab7`  
		Last Modified: Wed, 16 Dec 2026 05:59:36 GMT  
		Size: 14.5 MB (14528976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56cd2c4b836c3854b85f25ebbfff03b7a025802dd6f6746a38db6f846d507cc4`  
		Last Modified: Wed, 16 Dec 2026 05:59:36 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e9a66efa6386333f807e1127d079fbfd8727f5a965c64e44a3ae0353f063297`  
		Last Modified: Wed, 16 Dec 2026 11:12:24 GMT  
		Size: 5.8 MB (5837003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:56e8fc018d5869b124bda426c8e6f746eedba0df91dadde4f8f94e567d1b231d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.1 KB (644148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:621d95a8da2a8d2b3cf03333af93ff3b5c4ff16f0afbc9f697f43b09f598c857`

```dockerfile
```

-	Layers:
	-	`sha256:ae4850c9888b49f1663463a9daed3122a775490ec974f6bf70ab5026ab987f3f`  
		Last Modified: Wed, 16 Dec 2026 11:12:24 GMT  
		Size: 634.7 KB (634724 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6eac8d963050c33e2254e2af4bf2963cf524cc761def83bdd7622a88a9b195d9`  
		Last Modified: Wed, 16 Dec 2026 11:12:24 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; riscv64

```console
$ docker pull hylang@sha256:0b12e44d03e989597fa7d9d28e425c3a1b5226d486bdb0d6373455b6564719c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.6 MB (23644284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d7f2e5f0b65490b0e5754fef85a33e6f43f2740e54c2aaec77ab996d1c215fc`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:06:10 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 17 Dec 2026 19:06:10 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 19:06:10 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Thu, 17 Dec 2026 19:06:10 GMT
ENV PYTHON_VERSION=3.14.11
# Thu, 17 Dec 2026 19:06:10 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Fri, 18 Dec 2026 00:53:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 18 Dec 2026 00:53:03 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 18 Dec 2026 00:53:03 GMT
CMD ["python3"]
# Sun, 20 Dec 2026 10:57:30 GMT
ENV HY_VERSION=1.3.1
# Sun, 20 Dec 2026 10:57:30 GMT
ENV HYRULE_VERSION=1.1.0
# Sun, 20 Dec 2026 10:57:30 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sun, 20 Dec 2026 10:57:30 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034a312495900f9b534f76ec79131a5cc8e3a363519adcc2b79010b67a165797`  
		Last Modified: Thu, 17 Dec 2026 21:01:03 GMT  
		Size: 412.6 KB (412552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2547b9f26267030b6d2b5e2b348cbd160a69a7936258faef9b2d46f46933a4ea`  
		Last Modified: Fri, 18 Dec 2026 00:55:13 GMT  
		Size: 13.8 MB (13794703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e88d1dee12a8620038041fcfab0c42de228141ea2c78cffd7038b7b5171a1f2`  
		Last Modified: Fri, 18 Dec 2026 00:55:11 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d48b0505a98da9a24c4655ea31aee7badc25071a42a36128b5053117fe7a10d`  
		Last Modified: Sun, 20 Dec 2026 10:59:36 GMT  
		Size: 5.8 MB (5837528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:abca4576c6618bf8cb2b0ee15d142522286a2115fde64c2cb490d9d348d536de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.1 KB (644144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d48fd20e9e40619ff0b49532908506551ac9ec413cabb0a2d6edd35efad94eb`

```dockerfile
```

-	Layers:
	-	`sha256:7929b764819c20ad529eb01a22f52519473ea079faf3b70e8a722b74381dbe43`  
		Last Modified: Sun, 20 Dec 2026 10:59:35 GMT  
		Size: 634.7 KB (634720 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecac60d7069c62c4ecccf3487fcfecab497515c0c1ef74dee78d524ababfa693`  
		Last Modified: Sun, 20 Dec 2026 10:59:35 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-alpine3.25` - linux; s390x

```console
$ docker pull hylang@sha256:1a06856f91cfe4744da8297e11bc8cdfd17e84dadd2d00c9ea676eedddc77e9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.1 MB (24064614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddfde1335accc8cb28173f393af00d64ac190ac2da57622b4e8472f22115b63b`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:20:09 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:20:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 04:20:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 04:20:09 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 16 Dec 2026 04:20:09 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 16 Dec 2026 04:45:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 04:45:34 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 04:45:34 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 06:11:49 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 06:11:49 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 06:11:49 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 06:11:49 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f71fa53204e0619210a2651a16cc84887e9ebfa631e533debcd2ba14ba534701`  
		Last Modified: Wed, 16 Dec 2026 04:33:10 GMT  
		Size: 413.5 KB (413452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31847241783f0e244d5ecec469a8678bbc98dcab5532a93ec27451c87a6a9a33`  
		Last Modified: Wed, 16 Dec 2026 04:45:52 GMT  
		Size: 14.1 MB (14080975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d07cc903f60a93ff70d22069cc8ac04460cb993abad362e525cf3c8925a03942`  
		Last Modified: Wed, 16 Dec 2026 04:45:52 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b62882af4b0992e61d6c248245081a340c68e27358313a8ff2c885ca402cb65c`  
		Last Modified: Wed, 16 Dec 2026 06:12:09 GMT  
		Size: 5.8 MB (5836893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:440df07bbf1cb30b4fac5bbb4e4d41903a38b12b8d2b9a52ac22de885922eded
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **644.0 KB (643952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f555bdb42b9e0b542b4d676a809c04a2ebe030b3142db6c6b88c5970299222be`

```dockerfile
```

-	Layers:
	-	`sha256:93a76889bf342a730a51e1ad2d4d390aa531c84638c71d3824611baf5685dbb5`  
		Last Modified: Wed, 16 Dec 2026 06:12:08 GMT  
		Size: 634.6 KB (634596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5fafae9154c9bc016514284127bea60ad51252cdca1b4377be6d78b266e93de`  
		Last Modified: Wed, 16 Dec 2026 06:12:08 GMT  
		Size: 9.4 KB (9356 bytes)  
		MIME: application/vnd.in-toto+json
