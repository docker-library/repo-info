## `pypy:2-8-slim-bookworm`

```console
$ docker pull pypy@sha256:f74f66f0d2818ba8784e943865e51d430ffbbff138f820ece69c3bc85d0d8fb8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:2-8-slim-bookworm` - linux; amd64

```console
$ docker pull pypy@sha256:fd1e953c94ca8992ab50a8af2c86476d0aedcd85116ae84dd0fc563099b27766
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.9 MB (61933746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:515829fa9a8465984d4349176e1d27fd7b7cf76ff9a7913a03fccaff56e0e72d`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:52:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:53:13 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:53:13 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:53:13 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:53:13 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:53:13 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf2164b29857da0ef6479518ff03108a6c9f8900f548e0ded8f0973a11cc3e40`  
		Last Modified: Sat, 19 Dec 2026 02:52:56 GMT  
		Size: 3.3 MB (3330143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71e2cad84657c11a1ad5ec3613300c2f28619ac5eb17656b5a9e615dbc259ab8`  
		Last Modified: Sat, 19 Dec 2026 02:53:29 GMT  
		Size: 30.3 MB (30349820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:a7e92e65e444a84ccdce617258c0dede203c2ca0770ca7497b5164b6e3c3499b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2529205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8429d0a0432a7a46d06d5326aad32b88ffa4fc6bf2b00e266963325575d9980f`

```dockerfile
```

-	Layers:
	-	`sha256:2fa8aff06cd9cc49874aeeb1f5c0123d03c27a3f45f432aa368da7197b98069d`  
		Last Modified: Sat, 19 Dec 2026 02:53:29 GMT  
		Size: 2.5 MB (2510131 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3271aa723a7e384da159360c752f5469211235ef3143ac65a92ab94dc49eb347`  
		Last Modified: Sat, 19 Dec 2026 02:53:29 GMT  
		Size: 19.1 KB (19074 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:96e55ac44526a964244d8eac6c1d4c1be3730a9611c095654ff25a12674ed6d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.4 MB (60413660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:660fa40822761181b3328af86f88524dfb6208d486e9d695c9f9b020e436520b`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:57:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:58:21 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:58:21 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:58:21 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:58:21 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:58:21 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6fdab3510095393c6b060dc7b5ad2dcc7c5eccd7c581bd37de529eff71020f1`  
		Last Modified: Sat, 19 Dec 2026 02:58:03 GMT  
		Size: 3.2 MB (3161009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126371e868563801896d7d998cb7a070a38a2ff31b957b4a1793782e820f1890`  
		Last Modified: Sat, 19 Dec 2026 02:58:39 GMT  
		Size: 29.1 MB (29098536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:8bdce0e80c28d4989eaa2c4cab5d675c0b872df7cb217126f2bba1c23ff93072
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2529676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d17bfeb040d73a05245160519592a7e7370bde0b94a393df8600fe34ad264357`

```dockerfile
```

-	Layers:
	-	`sha256:072d55ee8fca16939b40d7067370188631d0339e50b7e0abe23a9c028f642f61`  
		Last Modified: Sat, 19 Dec 2026 02:58:38 GMT  
		Size: 2.5 MB (2510436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef193592ddbd7f3e4a9ca1ff2832c6b5e10fec85e576c01cc40406e4680d6086`  
		Last Modified: Sat, 19 Dec 2026 02:58:38 GMT  
		Size: 19.2 KB (19240 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-bookworm` - linux; 386

```console
$ docker pull pypy@sha256:1ae43deb16846ea469d5b88dbdd577569b751f1696f9eb771a237eec9669c611
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59909710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9042f8148e61f2a6e73cb389407cbcb498c167b49ac5732b6c17fced6efddc73`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:18:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:18:20 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:18:20 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:18:20 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:18:20 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:18:20 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e78a871d16b0ba3eb09f8c47b7b26de64eab7971a7e03dedc8e60419de10bb7`  
		Last Modified: Fri, 04 Dec 2026 01:18:29 GMT  
		Size: 3.3 MB (3328935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9f03437c58f14c40589fbc845214198512336e12881dc7ad0a02ce987f47607`  
		Last Modified: Fri, 04 Dec 2026 01:18:30 GMT  
		Size: 27.3 MB (27341563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:076307250fc8b745b7dcfe7a517b9df57d78db8530a4faafc5570305db899816
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2515707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2912c6f84deac760a41f66b00462dd766c42208c2a6624fe9d51811ccb4dde99`

```dockerfile
```

-	Layers:
	-	`sha256:eb95a399c2b09f3555d2862a6137ae9c09f768af988e06ed8042127e32820464`  
		Last Modified: Fri, 04 Dec 2026 01:18:29 GMT  
		Size: 2.5 MB (2496688 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4984964ce9882873af8543b2819c8f354563c0841787f9c3cafa5aeb1fe16c5`  
		Last Modified: Fri, 04 Dec 2026 01:18:29 GMT  
		Size: 19.0 KB (19019 bytes)  
		MIME: application/vnd.in-toto+json
