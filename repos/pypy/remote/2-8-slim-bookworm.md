## `pypy:2-8-slim-bookworm`

```console
$ docker pull pypy@sha256:c48764bd44bf36b53abe4f06b3d9fdf968df41b207a301bbb97eeff8bee74feb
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
$ docker pull pypy@sha256:fb86cf3ebc9f8f41f5ca2c099386e0826f2d2df80843a12ee3fc0b8ab2bb1b39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.9 MB (61927731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e36d92ece5f3c38e4854ce50faec8d539c2ba1805be3d926e2c8f01d54bdc774`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:20:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:20:17 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:20:17 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:20:17 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:20:17 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:20:17 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5b7b1e8762c066f9824d2b0c33ef54c02c0d79feebd131ea0e9429abbbc4781`  
		Last Modified: Fri, 04 Dec 2026 01:20:27 GMT  
		Size: 3.3 MB (3330176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d045aa215cc1b3981682f9dcd8ad97865a956c4aa4762c85734f904b3db0fdd`  
		Last Modified: Fri, 04 Dec 2026 01:20:28 GMT  
		Size: 30.3 MB (30349595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:fe17c7c69696f8a6ae148a0474c68ea6f7ece721722fd0da27347ca9036fb035
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2518599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07686ed9b6f3616f53a80f29c473b943b31fecb593f527095abf1ab810de20e1`

```dockerfile
```

-	Layers:
	-	`sha256:8dcca615871418bee4a2bd43e2a6974924b3b8c32c91267f7123e6c1efd99e23`  
		Last Modified: Fri, 04 Dec 2026 01:20:27 GMT  
		Size: 2.5 MB (2499525 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0482029dabb6ea5ec2327d58c7c052c8530faba6c6dc85a691ff6d7748cf6621`  
		Last Modified: Fri, 04 Dec 2026 01:20:27 GMT  
		Size: 19.1 KB (19074 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:9eb2621a32c5d9ca5b91bb8a76efdf8e1b9b2d6005d1f380238cf09b94b9df3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.4 MB (60403768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c3de5d72de5f8e93f562ff0a1bd2543c29d26d6468be1cc3f9841bd2e5a4b4d`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:19:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:20:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:20:09 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:20:09 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:20:09 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:20:09 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f482c1e188c5750d2ab5ad6c5e4749a35dae99e8082ec8fa9265b583943f090`  
		Last Modified: Fri, 04 Dec 2026 01:20:19 GMT  
		Size: 3.2 MB (3161001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d528a6f8b855f2e6b09612054fdda2eb0a2214870d4fe99dea1afc3276494ba9`  
		Last Modified: Fri, 04 Dec 2026 01:20:20 GMT  
		Size: 29.1 MB (29098462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-bookworm` - unknown; unknown

```console
$ docker pull pypy@sha256:082ccd458d9b10fe767cf89eb22ca96c909b05c37545bc5914b3f5f2b3e8111c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2519071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:917faaf37e0b29e6afd19284baa473d8bb2461d31eadf6d819ceecd2d466d01e`

```dockerfile
```

-	Layers:
	-	`sha256:6cfd106434825e9183f6f88f0d3d85c27810293dcf0f9eab393acd7b72325233`  
		Last Modified: Fri, 04 Dec 2026 01:20:19 GMT  
		Size: 2.5 MB (2499830 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebb4be6b48eb805ecb9521e5aaf7c0bfc1856b5e17d8fd48e67dd2010e3b9f53`  
		Last Modified: Fri, 04 Dec 2026 01:20:19 GMT  
		Size: 19.2 KB (19241 bytes)  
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
