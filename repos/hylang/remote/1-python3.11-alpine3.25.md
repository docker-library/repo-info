## `hylang:1-python3.11-alpine3.25`

```console
$ docker pull hylang@sha256:1a23ecca583215fe940157faf75a4e97e6cfeea75edcab39025e4b30dc14bee4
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

### `hylang:1-python3.11-alpine3.25` - linux; amd64

```console
$ docker pull hylang@sha256:bd38a36e807ae11c45be7a5918fcf6140eebee3471fcbe130a752c24deb9d11f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27412878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80a5edc2cb13edb271509dfb03cb70916c9541cc3e33febf1f2433dca42d66c0`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:47:20 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:47:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Wed, 16 Dec 2026 02:47:20 GMT
ENV PYTHON_VERSION=3.11.18
# Wed, 16 Dec 2026 02:47:20 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Wed, 16 Dec 2026 02:52:14 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:52:14 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:52:14 GMT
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
	-	`sha256:19a91ef7d953f50d684fd65e18387fc02825e4448fd7f672c509fed09e9c1bf0`  
		Last Modified: Wed, 16 Dec 2026 02:52:28 GMT  
		Size: 412.0 KB (412019 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf0c19016e9845a08cfb3074025e86e2cf81172411e68b8f05a28b555c7cb051`  
		Last Modified: Wed, 16 Dec 2026 02:52:28 GMT  
		Size: 16.2 MB (16172054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17a379cb28c73530a4c0fad41cf2d78079df76938d611bf5d21790798a971f95`  
		Last Modified: Wed, 16 Dec 2026 02:52:28 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58085a728c7d8ba148ed48754f174615e7dd7c369baea99537b84b7682379ce0`  
		Last Modified: Wed, 16 Dec 2026 04:13:00 GMT  
		Size: 7.0 MB (6954739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:0d19a21454d70076b699c5c0a3371af398bab730933131736e0e65efe6f4bbb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **709.1 KB (709090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aabafc6910c6f7a14c900186ea1d188c9902cec1255fa7e637fd04aa7e70f4ce`

```dockerfile
```

-	Layers:
	-	`sha256:c93306996c463427df517fd79b476fee2eb7dffb9554e7d8ee644c7e930eebc9`  
		Last Modified: Wed, 16 Dec 2026 04:13:00 GMT  
		Size: 699.7 KB (699683 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b21f0b98e299e2c57e87f0b6b6d5d2a1762029e169a20fb9d3e75f4a19754121`  
		Last Modified: Wed, 16 Dec 2026 04:12:59 GMT  
		Size: 9.4 KB (9407 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; arm variant v6

```console
$ docker pull hylang@sha256:57921ed4fbcb94b80ba88bac9d1dc26526a365efd31145f453f92ef6a340e056
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.7 MB (26676639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2930bc51fbf885bf8c936562c3ab3c35dcd88475020baef1fd4e62af51fdd9ec`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:40:09 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:40:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:40:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:40:09 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Wed, 16 Dec 2026 02:40:09 GMT
ENV PYTHON_VERSION=3.11.18
# Wed, 16 Dec 2026 02:40:09 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Wed, 16 Dec 2026 02:47:12 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 02:47:12 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 02:47:12 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 03:26:42 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 03:26:42 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 03:26:42 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 03:26:42 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c42c52bd1a081bd5f13dcc6475029b6862383b1d37b7f20e047f96aaa4a284`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 413.8 KB (413754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc25e5f06bee84dbcb63086edeedde343f8b0fb543e651973acbfc9bf4dc3b44`  
		Last Modified: Wed, 16 Dec 2026 02:47:18 GMT  
		Size: 15.7 MB (15728439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8ad7aec65f32bf1d0953dadef170864b3f12f15dd00decf3b554202969b262a`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66abb1021ee4c48da118151088ac4002c0064d53287b388354623d15b243dad3`  
		Last Modified: Wed, 16 Dec 2026 03:26:47 GMT  
		Size: 7.0 MB (6954762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:9522907b7645b1b01da1fc411f0d0b4d08aec4fb900848297fc08802df4b1744
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 KB (9304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1f1dceec695261a1ac333c3359e6eefeeb220b222304b57abd17263eb5a2874`

```dockerfile
```

-	Layers:
	-	`sha256:687cb1b670461a9fdc572f189b7ccb791528dc059f99438f27cd9411687ee2f6`  
		Last Modified: Wed, 16 Dec 2026 03:26:46 GMT  
		Size: 9.3 KB (9304 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; arm variant v7

```console
$ docker pull hylang@sha256:664e1b8052b98656c33924979fae3bac9c14639fde83e99d885dec8a3c9f4e34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.0 MB (25957750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7392cca0a4c7ec2d18cdcc544ddd756c1adc33b78009b6e686a9c950a4b64105`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:50:32 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 01:50:32 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 01:50:32 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 01:50:32 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Tue, 08 Dec 2026 01:50:32 GMT
ENV PYTHON_VERSION=3.11.18
# Tue, 08 Dec 2026 01:50:32 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Tue, 08 Dec 2026 01:57:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 01:57:50 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 01:57:50 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 21:43:45 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 21:43:45 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 21:43:45 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 21:43:45 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba228add5a337ab00d3df7916e59c21c0f0b9fb857c710bb5d772225b353c93`  
		Last Modified: Tue, 08 Dec 2026 01:57:56 GMT  
		Size: 412.4 KB (412400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9f3083ce9a53460534027a2a60683a5d2967841d75c1b33a071e025ef45ec8`  
		Last Modified: Tue, 08 Dec 2026 01:57:57 GMT  
		Size: 15.3 MB (15305104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e30ceaef099d5eabd8de90147aa056be1c974306348aee0d6238d26e26ed305`  
		Last Modified: Tue, 08 Dec 2026 01:57:56 GMT  
		Size: 256.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c45fa2810992b53cf64189f94960aa1d43d31a2cf31e72a88690b9be786d9b4b`  
		Last Modified: Tue, 08 Dec 2026 21:43:51 GMT  
		Size: 7.0 MB (6954473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:a8fd6f69bf3540653d741b0059e2bf5afb352061546107b8c2b2215b58f26b1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.6 KB (695574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e36254adc6a591eea071701ce9a4136cdb6e1d2e30177eb849fb657c521234b`

```dockerfile
```

-	Layers:
	-	`sha256:c7e0e993b1bd90ab694299ff2714381aabc4b703889e8583fca10d54130f7560`  
		Last Modified: Tue, 08 Dec 2026 21:43:51 GMT  
		Size: 686.1 KB (686055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:763504e30bbd152df4c1f6d3851d1de37b4ae16450085a0026f5e14b0c393670`  
		Last Modified: Tue, 08 Dec 2026 21:43:51 GMT  
		Size: 9.5 KB (9519 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:8963dcb3a466bfdd51e6c4f8aae8d210d303c24918d3181dfe2d96b2ba131d5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.9 MB (27921239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bced4791ae0191a42c8da19e267eedee3dee91f0645987ed9152e4e6f4d9e39`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:56:40 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:56:40 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 02:56:40 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 02:56:40 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Wed, 16 Dec 2026 02:56:40 GMT
ENV PYTHON_VERSION=3.11.18
# Wed, 16 Dec 2026 02:56:40 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Wed, 16 Dec 2026 03:03:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 03:03:39 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 03:03:39 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 04:43:20 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 04:43:20 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 04:43:20 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 04:43:20 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5f9230ce0a22796294f74d654b293c3922317f10b03ce010f2c8926b1d4a9be`  
		Last Modified: Wed, 16 Dec 2026 03:03:55 GMT  
		Size: 415.6 KB (415584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a189794d15a3939edd73be804728f0ca466b238cf4307005b971ed5f80d4010e`  
		Last Modified: Wed, 16 Dec 2026 03:03:55 GMT  
		Size: 16.3 MB (16341476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f7dc182f1610041bf8214cb28e2cf0dc0494897e6989cabcb4e29c43a399659`  
		Last Modified: Wed, 16 Dec 2026 03:03:55 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ad0071fb225dca069794f668a507b646f1481a20ac691901becc749aaa19e30`  
		Last Modified: Wed, 16 Dec 2026 04:43:36 GMT  
		Size: 7.0 MB (6954719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:8121678f675c07e3ba566332fdea956d33eb0f8fa4d1bde7cbe936d01c1d65d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.7 KB (708740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a10689387d0745a850d55328b2c5eea975649e4acd0866f051b19269d0a22dab`

```dockerfile
```

-	Layers:
	-	`sha256:b2cc3c9f39f37e7079c02bd204edbcfdd39027637cfd460531605a68051f27f2`  
		Last Modified: Wed, 16 Dec 2026 04:43:35 GMT  
		Size: 699.2 KB (699181 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1aa630eb05aeb0665def3e7e68b4605c37b72e95d8776750294f675a3c813ff7`  
		Last Modified: Wed, 16 Dec 2026 04:43:35 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; 386

```console
$ docker pull hylang@sha256:2a89b6413a8203b9583e1517d0bc6a7ac5e8a8c47043170c722e966fa2930503
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27441264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb41ae889f40eac1dc4452ab4817753878edb98fe466e8b648c7356f2df3c468`
-	Default Command: `["hy"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:31:00 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:31:00 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 01:31:00 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 16 Dec 2026 01:31:00 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Wed, 16 Dec 2026 01:31:00 GMT
ENV PYTHON_VERSION=3.11.18
# Wed, 16 Dec 2026 01:31:00 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Wed, 16 Dec 2026 01:36:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Wed, 16 Dec 2026 01:36:36 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 16 Dec 2026 01:36:36 GMT
CMD ["python3"]
# Wed, 16 Dec 2026 02:17:15 GMT
ENV HY_VERSION=1.3.1
# Wed, 16 Dec 2026 02:17:15 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 16 Dec 2026 02:17:15 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 16 Dec 2026 02:17:15 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac93f795f440932849f865ed2c371f773fe5e15fb275e6285bd4551279735e1`  
		Last Modified: Wed, 16 Dec 2026 01:36:50 GMT  
		Size: 412.8 KB (412822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45b354b2bcc161740729d5fd6165095e0b5009813d87a80a73edb3475a5900e3`  
		Last Modified: Wed, 16 Dec 2026 01:36:50 GMT  
		Size: 16.4 MB (16377309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea38e3ce3d416b07a4d953dcdf230d4e09d56828c4e7dff68368b769c227497`  
		Last Modified: Wed, 16 Dec 2026 01:36:50 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbdb7423e972583b5587b4e4643f1ca031351ef1cb764b6b9754ba8e2bfbeaf7`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 7.0 MB (6954655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:9196e96806d52da9bd1fc74cf2cbc331ee73d2101376f2b66eeae59d714f8e98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **708.9 KB (708861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be47e0f60d66bc8410266b7e815b359bc8563a4a257e271fd9db942bf4173310`

```dockerfile
```

-	Layers:
	-	`sha256:96eadecf09a95aae17f9df98ddfb03a4bf42ad3d247b3b6c511788359c8d561e`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 699.5 KB (699506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa0df641e150d4476666ebd107f997ad099350c26dd1fd451db8e4c76009416d`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 9.4 KB (9355 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; ppc64le

```console
$ docker pull hylang@sha256:5989c37c8752b851d066060c2f68e69e9e22bac138ff25c44220fb9e0e08682e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.2 MB (28182266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78a1f26c9a025395801fcd3ce979cf042d6e4a41ea94101541077bf45ca308e5`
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
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_VERSION=3.11.18
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Tue, 08 Dec 2026 06:35:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 06:35:32 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 06:35:32 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 21:44:16 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 21:44:16 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 21:44:16 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 21:44:16 GMT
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
	-	`sha256:7523bbefc9ab2c3cc3c63333d02b263e51343d2a30f0402e98fcc0dbb46c6de7`  
		Last Modified: Tue, 08 Dec 2026 06:35:46 GMT  
		Size: 17.0 MB (16974027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf5eb504382129f43b0f2f69591103ea3900e0684864efc13aa60a8484bef4d`  
		Last Modified: Tue, 08 Dec 2026 06:35:45 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:489e95e0418dc20e467ba835fbcdcf9476536b71330056e08964f2177bd9d7d8`  
		Last Modified: Tue, 08 Dec 2026 21:44:33 GMT  
		Size: 7.0 MB (6954703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:e86368664766f238c119581ef6eaacb8c469941a089bcd4f3f725b92f140ad35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **692.5 KB (692529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f427d928038703843e3c59d183c1e9eb212da0d434f2f0e0072476f462d212f`

```dockerfile
```

-	Layers:
	-	`sha256:cd7702454c98ace51b49cedfa06ef51367b9a1edefed91bf6f0c96eaa6dd4e6d`  
		Last Modified: Tue, 08 Dec 2026 21:44:33 GMT  
		Size: 683.1 KB (683054 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86e44900b273bf5db61eeffc59e997162ba8e2945048b892c5537ae0bfdd0026`  
		Last Modified: Tue, 08 Dec 2026 21:44:33 GMT  
		Size: 9.5 KB (9475 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; riscv64

```console
$ docker pull hylang@sha256:2f22200008f358aef88b557a1adb98f6cdaaacd4d9ee8b98e18b77564d68ad2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.0 MB (27015430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0280adb8637213aa6e31e995ea3949a0cb60b04e8b92c44438f3392634684da7`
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
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Fri, 11 Dec 2026 07:44:50 GMT
ENV PYTHON_VERSION=3.11.18
# Fri, 11 Dec 2026 07:44:50 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Fri, 11 Dec 2026 19:25:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Fri, 11 Dec 2026 19:25:37 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 11 Dec 2026 19:25:37 GMT
CMD ["python3"]
# Sun, 13 Dec 2026 12:06:42 GMT
ENV HY_VERSION=1.3.1
# Sun, 13 Dec 2026 12:06:42 GMT
ENV HYRULE_VERSION=1.1.0
# Sun, 13 Dec 2026 12:06:42 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sun, 13 Dec 2026 12:06:42 GMT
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
	-	`sha256:29fe83cca9e4c464bc2e6bb195e6430e77b77ff27f7109d2209dbf27c05d8b98`  
		Last Modified: Fri, 11 Dec 2026 19:26:31 GMT  
		Size: 16.1 MB (16051243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b64554576da4d46dbba4b3901e555e54b83919767badc2d71988d5ca5ac89ec`  
		Last Modified: Fri, 11 Dec 2026 19:26:28 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6390fa5117e499f369216bb3b2f035b0cd5fc6e1b0e08c05e88da362210c0875`  
		Last Modified: Sun, 13 Dec 2026 12:07:29 GMT  
		Size: 7.0 MB (6955375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:a45cb93bbdc89a35a4ef0f9da57b0f9c61d829be1d4b782ae480ad29326d8a61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **692.5 KB (692525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc8c8aa4709a7cda7c9850ccab93aebf6f1ecba77502b3380587a66b11a7b29e`

```dockerfile
```

-	Layers:
	-	`sha256:b6303365153fd78d9935b7a5d7408fd65c713eda14a1838a4e2eb80003aba861`  
		Last Modified: Sun, 13 Dec 2026 12:07:29 GMT  
		Size: 683.0 KB (683050 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:441ad085e24a8e3c8e8220bcef7b2295538cb29467c4b796546c041e49394164`  
		Last Modified: Sun, 13 Dec 2026 12:07:28 GMT  
		Size: 9.5 KB (9475 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.11-alpine3.25` - linux; s390x

```console
$ docker pull hylang@sha256:3a3c48d11cb1a2e01a77b8b9dfe99d5389ccfdbaa38610545c957f874aee817a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.7 MB (27701769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce20b35623d554c237131ef58013272a46e8f1645ad8a0d13d6700d7eae9f19d`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 02:23:35 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 02:23:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 02:23:35 GMT
ENV GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PYTHON_VERSION=3.11.18
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PYTHON_SHA256=9120e0a653868f6e3698d36cdd99e5a58903ec9469e448f21d98f7b16d8fa290
# Tue, 08 Dec 2026 02:39:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	wget -O python.tar.xz.asc "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz.asc"; 	GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPG_KEY"; 	gpg --batch --verify python.tar.xz.asc python.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" python.tar.xz.asc; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 		pip3 install 		--disable-pip-version-check 		--no-cache-dir 		--no-compile 		'setuptools==79.0.1' 		'wheel==0.46.3' 	; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 02:39:57 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 02:39:57 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 21:42:51 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 21:42:51 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 21:42:51 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 21:42:51 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70c179d1144ab4b07aba1166eb200ea221c508ac733bbc4ea593c59f07b1c2a`  
		Last Modified: Tue, 08 Dec 2026 02:30:29 GMT  
		Size: 413.4 KB (413449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb300e5a76f18492a03fb65b6bb41f80b42c7bace5b9828025c69fe4c8315627`  
		Last Modified: Tue, 08 Dec 2026 02:40:24 GMT  
		Size: 16.6 MB (16604163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de483964e55c46020a61b4dd8a942d4c48a08d5976500bdde89e694d9ab09157`  
		Last Modified: Tue, 08 Dec 2026 02:40:23 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aca94a85bb5bd4da8d2f1d0b127a660e9e242f470cf1b888e06fb175882705bd`  
		Last Modified: Tue, 08 Dec 2026 21:43:03 GMT  
		Size: 7.0 MB (6954498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.11-alpine3.25` - unknown; unknown

```console
$ docker pull hylang@sha256:92fbe254874a08f0c5634ee4214680f0ccddcf69894bfb3ba98bbc89e0361ae9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **692.4 KB (692403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:171e435e8bdad408ee6cd9abfa67bf35bcea28b741e8a96755cbe7dd6f53fb61`

```dockerfile
```

-	Layers:
	-	`sha256:430ea7221cf5fed3ddb7d449ab99263b8f679b7c37f814b54b9bc924b923958e`  
		Last Modified: Tue, 08 Dec 2026 21:43:02 GMT  
		Size: 683.0 KB (682996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3642044dfd66d2082a9de80eb7d9aba449c044a9e7ce88185bfd1a64ed20789f`  
		Last Modified: Tue, 08 Dec 2026 21:43:02 GMT  
		Size: 9.4 KB (9407 bytes)  
		MIME: application/vnd.in-toto+json
