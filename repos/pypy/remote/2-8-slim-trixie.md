## `pypy:2-8-slim-trixie`

```console
$ docker pull pypy@sha256:b8bfbbdc6371ecdb24cd10e41b246e68d32c18d59ae8a83067cdc6a549c43509
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:2-8-slim-trixie` - linux; amd64

```console
$ docker pull pypy@sha256:1dd16fdbb7adfdd2ab13e754401d1cd53b26d8032b69dc1d51c9ac54842613a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.5 MB (61496761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c16c7e3a330e0da647671b692ec317ae502a8a15f24bc89e8b91ef36a659758`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:51:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:52:42 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:52:42 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:52:42 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:52:42 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:52:42 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:369f390cc823279ba083c3d76baa4bfa075393d4bb15b5b14c81388a5a6e65d7`  
		Last Modified: Sat, 19 Dec 2026 02:52:25 GMT  
		Size: 1.2 MB (1222318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b134487ff09f78912635bd2282c8358fd3b914bd8bf0b06ba2d6329051f014a`  
		Last Modified: Sat, 19 Dec 2026 02:52:59 GMT  
		Size: 30.3 MB (30344628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:ee605e48c278e6b08ebf45bdd0dcc52162d380986a2c7112090927f429c573ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2147998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4170df9ba9dc4b5d1c262d8167f49ca07da2aaed1f2b626ae6c4779faae2e101`

```dockerfile
```

-	Layers:
	-	`sha256:42d0e9857470059de3ca4b2cc80f450116f72d6b3a96d90a8b9899d36b6edd59`  
		Last Modified: Sat, 19 Dec 2026 02:52:58 GMT  
		Size: 2.1 MB (2126547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4b2ca00810497834c25aed3b5ecb1904972e776395b716017f9dd14a7eddaf8`  
		Last Modified: Sat, 19 Dec 2026 02:52:58 GMT  
		Size: 21.5 KB (21451 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:403aa7b5f661c7878a5cefc8f3a6327302dcbe8f7f927e57b142e37b6d3444a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.6 MB (60582390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:433e7277e4bbe71adaffea7a5fde9e8a5d1ea02efc8931d9c1bf27448654aa17`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:56:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:58:13 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:58:13 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:58:13 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:58:13 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:58:13 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5938bc289a21da8a3c37c0e5c3ef46e2db4ed96fc999347d1b43cb6fc24d424e`  
		Last Modified: Sat, 19 Dec 2026 02:57:53 GMT  
		Size: 1.2 MB (1204279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7e97570587fa7eb98544812460d7927b2e147f5479238b6d78f38e13b710919`  
		Last Modified: Sat, 19 Dec 2026 02:58:31 GMT  
		Size: 29.1 MB (29093820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:1ef5b84ae44b20e3eb40b9b30aab58f8b7c2a865ce4619cda4504c3ef0485d26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2148684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09572346d07aa4cacacbe90c25acf4ca1e785b78cc5cad514eaf48158e08ae4d`

```dockerfile
```

-	Layers:
	-	`sha256:b2462b94a01cf8e53e87e5f35758d3b8165707d369c174b9c253f00fd007fb20`  
		Last Modified: Sat, 19 Dec 2026 02:58:30 GMT  
		Size: 2.1 MB (2126969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:967871bfeffcd00845b1eb9bd3d3692056befdc76a30baf6c2454982a6f95beb`  
		Last Modified: Sat, 19 Dec 2026 02:58:30 GMT  
		Size: 21.7 KB (21715 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-trixie` - linux; 386

```console
$ docker pull pypy@sha256:513b932772870bcb1e452e33c8b95ee3ea7e929fa36bc04fe6d9a1441befef69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60012108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:317a50c1e172ef1f762a836e59c78ec6fdd0a25279aed0f8d01e1583c79bbe10`
-	Default Command: `["pypy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:49:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:49:12 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:49:12 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:49:12 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:49:12 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee7ac90fd85485c1e2d87355669b122af86dc021e6c40e08d570a6b9d4a99d65`  
		Last Modified: Sat, 19 Dec 2026 02:49:27 GMT  
		Size: 1.2 MB (1230300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7f715ebd0e1f03f8559e075c985bceea9e30aadb2c89c4e7ccbbd63a368dea2`  
		Last Modified: Sat, 19 Dec 2026 02:49:28 GMT  
		Size: 27.3 MB (27336743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:10851fac9e604e4518b7d336bae203e53f744123c052b8bad1843e3a5a5e6072
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2144961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:368d31da3cd51a1bf7711591654e576495ad0ca6f5b7519b110eb6184915b3e7`

```dockerfile
```

-	Layers:
	-	`sha256:70458653ca18bfd86042a13698bda23df60fbcc8b666a312fc3226000b51458f`  
		Last Modified: Sat, 19 Dec 2026 02:49:27 GMT  
		Size: 2.1 MB (2123603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b90fc0193aaf78de7baaef0c86d182bc3ec8191bfa12084d431680052f13578`  
		Last Modified: Sat, 19 Dec 2026 02:49:27 GMT  
		Size: 21.4 KB (21358 bytes)  
		MIME: application/vnd.in-toto+json
