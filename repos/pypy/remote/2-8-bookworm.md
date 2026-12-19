## `pypy:2-8-bookworm`

```console
$ docker pull pypy@sha256:2dade90c3b2df75c902cf2d660001e01a82caa02608f4837932673a113937fcc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:2-8-bookworm` - linux; amd64

```console
$ docker pull pypy@sha256:492eca6168cdda91c8dc0306695c4649433810963fce57a8bc4e9de0c5ce1ae4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.2 MB (379183602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fcf809042ba94bbcb2675ebc280e2abe562f393ad65d892409042a4da4b63d8`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:25:29 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 05:25:29 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:25:29 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 05:25:29 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 05:25:29 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55abb2a91a4b88cbfd3695edc4d0eb74534aa13938e03eff8cc3386bbdeac96`  
		Last Modified: Sat, 19 Dec 2026 04:15:42 GMT  
		Size: 212.0 MB (212049202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ace15bd6e80998919416c20dcfbc67bcffc116473f7e60f58256bea510165691`  
		Last Modified: Sat, 19 Dec 2026 05:25:56 GMT  
		Size: 30.3 MB (30294791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:39829fe5a1aee8699f9c966d8779035bf6a67496123eaac940faca8b42fce017
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16124180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85a7965f320408aea276243952add20c00b11b9d6741b9c2fac20eb227caf983`

```dockerfile
```

-	Layers:
	-	`sha256:a8895968e136b180907d758f18caa861b4652aa60a4fae99e0b12f3ced4930ca`  
		Last Modified: Sat, 19 Dec 2026 05:25:56 GMT  
		Size: 16.1 MB (16105672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30e739e44fa6bfb41df8fd8ce384909c79e71e89fa609329867b2c9c16d21c29`  
		Last Modified: Sat, 19 Dec 2026 05:25:55 GMT  
		Size: 18.5 KB (18508 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-bookworm` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:415e133e19f390645d6bc0625646a2fccf4bef190026706de6bca368ca604112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.0 MB (369017875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e088186f4520cf69eff4ecb5a7938138cc1aa4f13f8629c2e906ec12d78ef1a5`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:24:19 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 05:24:19 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:24:19 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 05:24:19 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 05:24:19 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4e6189963aa8b7bcf2d1bf704394132e0dbc968575de1dc2a14c4970fee3ae`  
		Last Modified: Sat, 19 Dec 2026 05:24:47 GMT  
		Size: 29.0 MB (29044718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:887e6fe20ff32315968f1bf54fd550893f643225821912984c423c711f2f38c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16152907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46cb96d60d4bcf88cfcca4ab337296358bec0bf3b3f18713a4dac0d2004d765c`

```dockerfile
```

-	Layers:
	-	`sha256:cba63f6e1f69ebc163625b329cc1fddbfd28eb84118a51942490521e51f98726`  
		Last Modified: Sat, 19 Dec 2026 05:24:47 GMT  
		Size: 16.1 MB (16134247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a6acd848959504c6d532f26447a25dec244b6569a883c16de8301e7e49233330`  
		Last Modified: Sat, 19 Dec 2026 05:24:46 GMT  
		Size: 18.7 KB (18660 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-bookworm` - linux; 386

```console
$ docker pull pypy@sha256:02cbbf1cdb6fd4175734d0a5a1224f164e5cec8c30f19d33a138cf6d6753db91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.7 MB (378741947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:458b0a260deb3d15107428fa677dccbaa337480ba1d91f077dd085a575415e81`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:20:19 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 05:20:19 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:20:19 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 05:20:19 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 05:20:19 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af144c414e99acfb31d1da245733f90bcf3b6673b3104fe6efe3641ce3ed6835`  
		Last Modified: Sat, 19 Dec 2026 05:20:46 GMT  
		Size: 27.3 MB (27289250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:0978f6e3af30552895d1477740e1236bad7a3a4f770c8e45672e804da205c859
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16098736 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e451c5f30bc212ef609fd6fac061d242aea333ea9668e63d80f4b3e8891f9eee`

```dockerfile
```

-	Layers:
	-	`sha256:d6d24a69e8541b04ddc7ad4f7b48949aa8872d1531098c458d37a2f138e4b22d`  
		Last Modified: Sat, 19 Dec 2026 05:20:45 GMT  
		Size: 16.1 MB (16080281 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:261048de9ba76340ba834f00071ee515a1cf0177a9ae1398441f712be3370e65`  
		Last Modified: Sat, 19 Dec 2026 05:20:44 GMT  
		Size: 18.5 KB (18455 bytes)  
		MIME: application/vnd.in-toto+json
