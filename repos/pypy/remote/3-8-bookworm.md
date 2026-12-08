## `pypy:3-8-bookworm`

```console
$ docker pull pypy@sha256:76b0c7182cda077574f26cbfcc853059d1b74a86c0c6a59809515e5717b68e88
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:3-8-bookworm` - linux; amd64

```console
$ docker pull pypy@sha256:b62e15fbe6abf3b0fb59cf78c71d810b3e833f892572c9bc0c4b32165e0423fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **382.8 MB (382814846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6136348ff7cff5b0dd66c5b15719f1b9fa1bc8dc01e52798f187794ae6a0f600`
-	Default Command: `["pypy3"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:34:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:51:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tcl 		tk 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:51:40 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:51:40 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:51:40 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:51:40 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:51:40 GMT
CMD ["pypy3"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1d5603818e4025d8c8e4b5578914535e7e3466d860768e69f957f49fc5fac8`  
		Last Modified: Tue, 24 Nov 2026 05:21:02 GMT  
		Size: 64.4 MB (64432507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61803e51d3791410bd61857ddb7d0bd21a7322b7b464814be2f2ed86f45f6a8b`  
		Last Modified: Fri, 04 Dec 2026 21:34:42 GMT  
		Size: 212.3 MB (212328702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f7dfbf1c15f492ee923b8291e7b664bd4d7e44e323fa2c0d6f3f5a4e5bb1e7`  
		Last Modified: Tue, 08 Dec 2026 19:52:01 GMT  
		Size: 3.0 MB (3000382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d16e2d4fbdcf94371355b1fbefe761742400984062692d3fe9beb1753d2b60a`  
		Last Modified: Tue, 08 Dec 2026 19:52:02 GMT  
		Size: 30.7 MB (30653623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:3-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:e7500b4452809cc18e69f0b225a33ba3e1ba2928f8d1943e7b3a5e93e9885256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16214532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3aadabe7d9390e1a106095960d0ab3883180b4b9cb4cda0d0dc4cb0dd7836bc`

```dockerfile
```

-	Layers:
	-	`sha256:74878e35935469f9331ab417eecc5c577752872c9c8304855c8c6d79e04f2f90`  
		Last Modified: Tue, 08 Dec 2026 19:52:02 GMT  
		Size: 16.2 MB (16191735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7965e27bf964efd039dec46476636f9a5b0bf39419f87ee25d06e379808ef8ac`  
		Last Modified: Tue, 08 Dec 2026 19:52:01 GMT  
		Size: 22.8 KB (22797 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:3-8-bookworm` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:ddda2d0fc614b5377cceee6d165a296cdba6717736051691b6025b9d2033064e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **372.1 MB (372142321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6a3126f4c0b97f990bed2be6b2c47383645172c8bad72101b4410cf4c2c1425`
-	Default Command: `["pypy3"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:34:02 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:52:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tcl 		tk 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:52:57 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:52:57 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:52:57 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:52:57 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:52:57 GMT
CMD ["pypy3"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d528de4b5383d96c1d03b858675d089f6dffcb1103cda3766265f17482fda`  
		Last Modified: Tue, 24 Nov 2026 05:32:20 GMT  
		Size: 64.5 MB (64528539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c03d9aa9a1905fb45e7b36acefb5491f277937a31ccb4b4dc0ee0a5e546f835`  
		Last Modified: Fri, 04 Dec 2026 21:34:43 GMT  
		Size: 203.8 MB (203837295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c04a0123344f4d3c555468ed6f6a64b1d670587504d591eff854fa738c422704`  
		Last Modified: Tue, 08 Dec 2026 19:53:20 GMT  
		Size: 3.0 MB (2990045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f98c81d4298b32290120e1ba3a81f29383ff4997df37c11ecf1ee169535b9a`  
		Last Modified: Tue, 08 Dec 2026 19:53:21 GMT  
		Size: 28.9 MB (28933802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:3-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:ee6e090f0a939f0a6d71a01f97ba1129f4ba76bdcad1f2fa6b9cb58b6b9ab702
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16243302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d06e601940731dedb878a7fc5a26fdb62fb414190cc14b79c3af712929a752e`

```dockerfile
```

-	Layers:
	-	`sha256:150a4f4102fb336576f8f9f56ad32daaac39b7dee0e4ef6a6edde3668d116604`  
		Last Modified: Tue, 08 Dec 2026 19:53:21 GMT  
		Size: 16.2 MB (16220326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5cdd20e7d6e36657bed2bd6e20d22d78666a46ab6f0dba329ed6ef5511da2f22`  
		Last Modified: Tue, 08 Dec 2026 19:53:20 GMT  
		Size: 23.0 KB (22976 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:3-8-bookworm` - linux; 386

```console
$ docker pull pypy@sha256:499fe0b1cb68760f523dd658063be07cbaf77d8b51a809b5b7b5a732d5a66028
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **382.2 MB (382223304 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ef8958a997e9b20b0d8862bb856c94024aa90cf2fe6fb08eabf65a8f9b0f03e`
-	Default Command: `["pypy3"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 21:33:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:53:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tcl 		tk 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:54:05 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:54:05 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:54:05 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:54:05 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:54:05 GMT
CMD ["pypy3"]
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88783f32aad09b5608dad8e3ae3a279d819927fdfd70306f643bde0f0d4fee0c`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 24.7 MB (24703788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dab45eed6abc8d2bffa7ecbd77476aa63bebb9085d90a9465823b63c72419c`  
		Last Modified: Tue, 24 Nov 2026 05:24:37 GMT  
		Size: 66.3 MB (66278926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1384d9ba21fe0cf33e68298d94f3f7161ecb9ae1207a96de8a44f3ff29c20891`  
		Last Modified: Fri, 04 Dec 2026 21:33:42 GMT  
		Size: 211.2 MB (211235658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:234bc416e5a3d7a63a7465c5105d49ed93679edd26a69ae054737445757cd919`  
		Last Modified: Tue, 08 Dec 2026 19:54:28 GMT  
		Size: 3.1 MB (3143466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf5a85a1a55eff41176550924c58fc77c132168d74cec7c62252185640f9484`  
		Last Modified: Tue, 08 Dec 2026 19:54:29 GMT  
		Size: 27.3 MB (27345934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:3-8-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:7c320ef0c54cfbffd03b438ff608d19b642c865ad7573439c228743c499a2b99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.2 MB (16192659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2f4418b7929b4e243f5446689edf4956b9decc5852f911b022ea71c1bc1aaaf`

```dockerfile
```

-	Layers:
	-	`sha256:4f277293cdf74765165d6b8089c4afb58f7e03d362f8b4ac3aa48c4b078e22bd`  
		Last Modified: Tue, 08 Dec 2026 19:54:28 GMT  
		Size: 16.2 MB (16169921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c3c5c9c8d4050b1f383e1fb7b9f91134b92071bcd2eca0865191a34c78772f6`  
		Last Modified: Tue, 08 Dec 2026 19:54:28 GMT  
		Size: 22.7 KB (22738 bytes)  
		MIME: application/vnd.in-toto+json
