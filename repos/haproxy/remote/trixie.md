## `haproxy:trixie`

```console
$ docker pull haproxy@sha256:963e56e93ee970ee2d1c88fe32664d274259e3b21ade20c3a87f98a30f410290
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `haproxy:trixie` - linux; amd64

```console
$ docker pull haproxy@sha256:ccededf1eac7e02b8e8ef606e9ef36f16f6ff813c579ef7ce07621a8ce612061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.1 MB (48127602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4abc32b1a56cfa5cfa9f86fb1208db42ffdb28296579e6a9eeba133ad53785c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 00:55:16 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 03 Dec 2026 00:55:16 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:55:59 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:55:59 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:55:59 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:55:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:55:59 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:55:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:55:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:55:59 GMT
USER haproxy
# Thu, 03 Dec 2026 00:55:59 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:55:59 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65c81f78dbc4e5b7cee6a54b5c4351ff42587c270b56b595a545c0d4f865b72`  
		Last Modified: Thu, 03 Dec 2026 00:56:07 GMT  
		Size: 1.6 MB (1578441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3c8d05cce8fc35437242e1b1c0f0c52dc1df82a31c9d1ea57680e9523c2169f`  
		Last Modified: Thu, 03 Dec 2026 00:56:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4941b71624cc26d358cf49d2d92e7c41f2dcea938a544067c03a45cb3650c3ea`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 16.7 MB (16705335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bc87161e808405e0f0d581830194a0f01ca045e135891204bee877b3209b132`  
		Last Modified: Thu, 03 Dec 2026 00:56:07 GMT  
		Size: 451.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:1fb6ee62c149fb3abe254fb5dcf49402c80bf38dd4bb028ee144a843115814eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2140891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc32277e9749b8173c63af6fc82143b5bac36fe10630de6db7a9aeca8c81375a`

```dockerfile
```

-	Layers:
	-	`sha256:70d38a0ef5a7bf0d012e3ec9d23e0b181aadb11117dc1886ba32689f11dd6ade`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 2.1 MB (2118553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b2ede48175d0a9216ac0e050ea4aa3fb8fd40ea6677af7a7c31e9ea5c9fbea6`  
		Last Modified: Thu, 03 Dec 2026 00:56:07 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:198b81fb6e7eaee02e48ba06e5a7ba9b5889a2135982e7ca7e0a6acff4fa35f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.5 MB (46490426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e0a042722cc040282935cff1fab0107624db692439bf2df24bf0e54b9b8636a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 00:56:55 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 03 Dec 2026 00:56:55 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:57:58 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:57:58 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:57:58 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:57:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:57:58 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:57:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:57:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:57:58 GMT
USER haproxy
# Thu, 03 Dec 2026 00:57:58 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:57:58 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38e75fd1a0140e16d4f4de25662aec07826ab7b1d45efc4c49af399d80b164f5`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 1.5 MB (1532984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d7442c2390179398c89ece7ac25e2bf3d96d8f26bbb2e2b539afd88f2dce852`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 1.2 KB (1163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a571262fa27ca05ae806c0fd14bc1c4040b64f3fc8467d40b13a8a79307ea432`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 16.9 MB (16947015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5a5efea656e0d6c295c52ca98ccc4b8284643308ee19427e76143532c18fe6b`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:78a16baef34733d1320675025b33113f21667ed226461eb2ed9ada245d926eaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2143993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a07a2096421f58d162fc009fa01c6f2d59f9999830fde9ceddfe1ab49197a0a2`

```dockerfile
```

-	Layers:
	-	`sha256:379fd50f6621de08e4d26d290785bb79128a8546f39822dbe7ce1301587430b4`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 2.1 MB (2121533 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6794387fa077cc67315dd3d0622fa4ea28439da55e4526f14a1e9c4d9891648a`  
		Last Modified: Thu, 03 Dec 2026 00:58:06 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:08ea85b6a9f4a22df9755561d01cbc1370d433048718dc15fb4e3ed98c588be9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.5 MB (44523852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa6f7e4a4d821ace372d1dd3fed98d3a4bce6a3a154bc242bc5f02c1ff4524a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 00:59:29 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 03 Dec 2026 00:59:29 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 01:00:24 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 01:00:24 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 01:00:24 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 01:00:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 01:00:24 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 01:00:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 01:00:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 01:00:24 GMT
USER haproxy
# Thu, 03 Dec 2026 01:00:24 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 01:00:24 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33495d83d053471951e7bdfbebbf9e00dab6c47802de0cd622045e2457d98477`  
		Last Modified: Thu, 03 Dec 2026 01:00:32 GMT  
		Size: 1.5 MB (1487513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fde590ce71df3877d2ba760b8e39cd0d090c82fa38eed20c851f2e20dad10e9a`  
		Last Modified: Thu, 03 Dec 2026 01:00:32 GMT  
		Size: 1.2 KB (1163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300a50b51c44b58f39c44ad9b4b640d721e7df24ce52e8c2ec71f59dacf8dfe5`  
		Last Modified: Thu, 03 Dec 2026 01:00:33 GMT  
		Size: 16.8 MB (16772238 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68d74a666bb3f30bd8f05ffeafe5496457cae848b324fa227ca7a665743c797c`  
		Last Modified: Thu, 03 Dec 2026 01:00:32 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:abb0ee9fea3eff840c0ee78b268d1ec31b1cbf4650c8962519cf0141a19ac1e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71720c81d1e24a0864f4d19407ccd8b10cacf3a99e6c0311a47332d4c58ad241`

```dockerfile
```

-	Layers:
	-	`sha256:7c402fa87f1c5d5bdceea1d2fc7c7aa50adc5f6e2381d9c1ed5a234f0aab88d0`  
		Last Modified: Thu, 03 Dec 2026 01:00:32 GMT  
		Size: 2.1 MB (2119976 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d88b296530c2248341d1a8347c4ecc19d87479cf4fd57602704d5c6699ac897e`  
		Last Modified: Thu, 03 Dec 2026 01:00:32 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:06a27cc471c5add5e6e4ad7271f79a2e4243d1de83dbff535247032658cc7f84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.4 MB (48370586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:582642f4e5532e161dc5b8b88566d5b3319ba316edb69aea00fe0ed4872b16ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 00:57:05 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 03 Dec 2026 00:57:05 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:57:55 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:57:55 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:57:55 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:57:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:57:55 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:57:55 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:57:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:57:55 GMT
USER haproxy
# Thu, 03 Dec 2026 00:57:55 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:57:55 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:228f70b90b03a9ff2665e6d9b34bd588bf5bc7d966f8a8e2f2dbdb9278f78b9c`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 1.6 MB (1560444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9164b3ea39a6ecaf8e1b6134de3230b45f33256c288d3fb1f94e11f917bf5058`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249a88ef0d0a01094c63a1b1707862d586796d99b61508e35f3e588f2a57facd`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 16.6 MB (16610470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28426e8db10ba0bb574a309f5edf5bff4b4d5d170be72e4137dfdbe7c88ba56f`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:a86193765c6af7d2978478b42f5a986eaa96a75c121cf220d502df036a3f96e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2141326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbbcf3cb1a0b76331624f6135ade3bbc290fea656a7c81f6093b1ccfaf4f0695`

```dockerfile
```

-	Layers:
	-	`sha256:aae3618cc563240ffabf5c75b35bb6964a40cf3e3522d507004502d21a6cf9eb`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 2.1 MB (2118830 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ece7158a72a94a5beaf05a65fcc3a49b6d20573dc2972ceb7a08c176070d33d`  
		Last Modified: Thu, 03 Dec 2026 00:58:03 GMT  
		Size: 22.5 KB (22496 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; 386

```console
$ docker pull haproxy@sha256:ef0318e5799b55532a61be64379b1582e124ec745098024181db1779c13d97a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.4 MB (49435285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11bf1afdc6a49ad41db6d84fc972fb1ca3a3cc28c7c91e69e5b3ea6ab9a99f30`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Thu, 03 Dec 2026 00:55:32 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 03 Dec 2026 00:55:32 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:56:27 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:56:27 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:56:27 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:56:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:56:27 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:56:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:56:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:56:27 GMT
USER haproxy
# Thu, 03 Dec 2026 00:56:27 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:56:27 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29b3fcb591398a113fcb9bd23630914e0fef81f82dc623a8f4c5f4010aa2cb57`  
		Last Modified: Thu, 03 Dec 2026 00:56:34 GMT  
		Size: 1.6 MB (1602262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bde469ca6c3ba297e612bc0d91b174806d7a9efac1460fc7890ab804fb6a822`  
		Last Modified: Thu, 03 Dec 2026 00:56:34 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa0a74e34a445dc09a6d4bf6cd68417bb964025e488f0cec9887b12bc3c28ef2`  
		Last Modified: Thu, 03 Dec 2026 00:56:35 GMT  
		Size: 16.5 MB (16473461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c08be1946565c05179c62945e63fa7714ebe80b51492d0c8c4d643dbeb432ee3`  
		Last Modified: Thu, 03 Dec 2026 00:56:34 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:9bb6508f6cc8afa6bbf97a7d1ab1c6336cc4beff5a63a810fb533f76a0abf86f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2138026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8968a74a14cab0850dadd0e691f2d9bab04111c1016ec9984a5313f3ff2b03e`

```dockerfile
```

-	Layers:
	-	`sha256:ed09cca4ffcd6cc8afac2f4daf0e3930a0932dfc528887261699fc1d97740b29`  
		Last Modified: Thu, 03 Dec 2026 00:56:34 GMT  
		Size: 2.1 MB (2115734 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10b0f830263356ea10a1f052d01120e6f2fab4a27df75b9c79cc8eb40cec3984`  
		Last Modified: Thu, 03 Dec 2026 00:56:34 GMT  
		Size: 22.3 KB (22292 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; ppc64le

```console
$ docker pull haproxy@sha256:dfd215a86c4ed2401efcc6bd9f2cf895c818fe3ee7842a43dd0164a863433ad1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52896691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfe6deee7396cd9d83314848a6ea503cec0d3ff52085125bc61d245da129ab23`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 02:29:49 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 26 Nov 2026 02:29:50 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 01:15:54 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 01:15:54 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 01:15:54 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 01:15:54 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 01:15:54 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 01:15:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 01:15:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 01:15:54 GMT
USER haproxy
# Thu, 03 Dec 2026 01:15:55 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 01:15:55 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:168a0d511971bb818db5b1c46698412a6176b0a55b30be1774fae6993a459011`  
		Last Modified: Thu, 26 Nov 2026 02:31:33 GMT  
		Size: 1.6 MB (1635970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b88657e533762914bc9a0236a225504e24e0a7564c294625a131e9e1a8d489fc`  
		Last Modified: Thu, 26 Nov 2026 02:31:33 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e4538f37732ef2531f2cbaae502e50fc0f65a4142e564ba06af71992cf39a18`  
		Last Modified: Thu, 03 Dec 2026 01:16:11 GMT  
		Size: 17.6 MB (17606445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ae4988c6b9a8d7314608751b8ec10b2b1fbcc320169cddf1c12cb5526b031ba`  
		Last Modified: Thu, 03 Dec 2026 01:16:11 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:79364b66f23da78e505ff9b1797ad453db61a369139ab9e9ddebd7ba8e9889ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2144497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:780f35a0b7d3bc23161b07dd1c0219596df147cb3efb34e86b86f6483debdec5`

```dockerfile
```

-	Layers:
	-	`sha256:55d2452b18e47ea83a601ab5222bcd1261f9b4b253d8e14efdf509485bebba6e`  
		Last Modified: Thu, 03 Dec 2026 01:16:11 GMT  
		Size: 2.1 MB (2122099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c5662f02571754fff5c3426e1e1cf6879bc7545a194d6f0619606068f3c251d`  
		Last Modified: Thu, 03 Dec 2026 01:16:10 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; riscv64

```console
$ docker pull haproxy@sha256:aaf3928ad4091621c7fe88870d9ec6ceecb0a3d2ad7392975a5abcaae645d511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (46046898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2a654c9b100b7d36de2e06da999b0aae2cd72a92d9302ba0aedb3fea59b03c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 02:28:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 02:28:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 02:28:12 GMT
USER haproxy
# Thu, 03 Dec 2026 02:28:12 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 02:28:12 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de195a6c7651a3de240cf85a453e7c31654003332e9b60e6b5a77b1582ec407f`  
		Last Modified: Tue, 24 Nov 2026 23:54:28 GMT  
		Size: 1.5 MB (1533254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3cbcfb85941f4c3a7feb05e09401d3fcb70458a2f0c4f370ef096aa5ca17b72`  
		Last Modified: Tue, 24 Nov 2026 23:54:27 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:288c080f5eaaa57d7cd95433eca40db62e54c9fe6b18d2329da25cd278be27a1`  
		Last Modified: Thu, 03 Dec 2026 02:29:35 GMT  
		Size: 16.2 MB (16178356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a83dd1f413a86325dce3a761ab2a41b8501bc01cfb1509f450880ac33513b4f6`  
		Last Modified: Thu, 03 Dec 2026 02:29:33 GMT  
		Size: 450.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:88a08fa36e3159f60d2f9ee67dfc481946d20272861e231641355d69fce74eb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2134888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d3f91ea69acebbb55c3abf16e2232f628bf8d358e8c139ae96b29b49c8e671c`

```dockerfile
```

-	Layers:
	-	`sha256:5b385580642a0be4f436082cfd8b1035c4d055b1160efdbc3d77d73eaa8462f4`  
		Last Modified: Thu, 03 Dec 2026 02:29:33 GMT  
		Size: 2.1 MB (2112490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c81fe0037512e12a11ba0b3e22e7b668e56fa4bf155b96837bc063f91889b569`  
		Last Modified: Thu, 03 Dec 2026 02:29:32 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; s390x

```console
$ docker pull haproxy@sha256:d235c53a7e9e622b0df4b5ecc0b994a5ce91006964843b6e7fab68a25e24bedc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48742516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d367542ebcb00b5297ee5ef750441a89374b2b6919d034af603400d1b1d95bc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:29:57 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 21:29:57 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:57:05 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:57:05 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:57:05 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:57:05 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:57:05 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:57:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:57:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:57:06 GMT
USER haproxy
# Thu, 03 Dec 2026 00:57:06 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:57:06 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d144d0d3483cc05de9c1c0281cf44e8631a9b2646c337970ca239632428a5b6a`  
		Last Modified: Mon, 30 Nov 2026 21:31:40 GMT  
		Size: 1.6 MB (1597176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfec323914091d70a91dbd467c8139314222d7aa253c151143224ff240cfc003`  
		Last Modified: Mon, 30 Nov 2026 21:31:40 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21f9bc3e921d752e2a26d69ab92e2f4cc43b9fbf2b4114b3c72415340013cfcc`  
		Last Modified: Thu, 03 Dec 2026 00:57:31 GMT  
		Size: 17.2 MB (17233675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c372e24887bbb6208a3c55e1961c3d16578c96132e4f3a8b0e13ffbbf64b46`  
		Last Modified: Thu, 03 Dec 2026 00:57:30 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:ab30cbcbef1c3e387fa26d45aa142ea9c1af8ccfe677da244366e0309771302b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be501c46203dc89c7246b462a3c71377946ebef77513a84f7533bd996be0a870`

```dockerfile
```

-	Layers:
	-	`sha256:a8435fd97c9543169f3c824286ed166b391a69b88af13a55c2b9043ff13d4800`  
		Last Modified: Thu, 03 Dec 2026 00:57:30 GMT  
		Size: 2.1 MB (2119997 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78eac118cf7734f16bfa6da7ae35e84f8f0ef68fa380330d5b8f5c6567b2a695`  
		Last Modified: Thu, 03 Dec 2026 00:57:30 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json
