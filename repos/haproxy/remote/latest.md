## `haproxy:latest`

```console
$ docker pull haproxy@sha256:4406bf415c5b5086c9713570fa6aee17f7532beb91280375f7ead9be09ef964e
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

### `haproxy:latest` - linux; amd64

```console
$ docker pull haproxy@sha256:ce72b08b07fcce4af955c23049442b282d6faa535efc7c49bfbf6236e431d023
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.2 MB (48211703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12201c559bef9d654d9b97ba92473d9701bfd6956d8c4391f01582089a413ec6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 22:03:15 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 22:03:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 22:03:15 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 22:03:15 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:03:15 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:03:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:03:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:15 GMT
USER haproxy
# Mon, 28 Dec 2026 22:03:16 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:03:16 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc303da192853c1a8ba4327969b2c1a427e4ff60f623087e58f4b6d8cb1c39e2`  
		Last Modified: Mon, 28 Dec 2026 22:03:23 GMT  
		Size: 1.5 MB (1538940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faea9a6d07937a8c59085f6d8b0a9e1500c3e399b52da295db6f5b4d638403ca`  
		Last Modified: Mon, 28 Dec 2026 22:03:23 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ac53180efa3446dd529fc1b4e851e23a67c70c362677061554df9a8fa2d1247`  
		Last Modified: Mon, 28 Dec 2026 22:03:24 GMT  
		Size: 16.7 MB (16741308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d537d05ab4005967fed8c0090cfda4e3a3652ec826220b324b374dd52f33e8b8`  
		Last Modified: Mon, 28 Dec 2026 22:03:23 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:7c53a8dd6b777db0ed00a715e5ec4ae161e0f4b1ffb221b2876b086eaaf1116d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2152691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7295883d69dbf8ac90d6ba9994b9b37738ccf0317af9cdef3b07820a761de48`

```dockerfile
```

-	Layers:
	-	`sha256:e3e842b63f844b244b1c14a6e353f93d839a269d9d3954f4597d6d41aac09cbb`  
		Last Modified: Mon, 28 Dec 2026 22:03:23 GMT  
		Size: 2.1 MB (2130353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4fe2ef3836da5caf176101ac2097652c5d76ccd5284c530e4c4d84d87a0f882`  
		Last Modified: Mon, 28 Dec 2026 22:03:23 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:cc61389f78f212e396708c3ad2fb2c6faad64b30682a915418796407cbc2dce4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.6 MB (46572046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaf166a709514b5b95f81d5d2870c5725eb392027d53387ec28fd3ab28dce266`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:26 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:26 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:29 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:29 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:29 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:29 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:29 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:29 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:29 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:29 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cf7d2381828685fd6465e62db4fdccb10eb855bad8d9311b5441626e02ddccf`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 1.5 MB (1492661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef6f1a5047480322a938a1094a3e7ee7cb1ead0365fd09a87111855f588ab4d0`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8755478c7dd07db481282799ec605b966e76888076b3ad604d242a719b36aa0`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 17.0 MB (16981348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48b44392fd8003ec6c138fa43b7078f033076b87ca98b46ec3226a70be9b48fb`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:1daf766be7604b0e7e882c64abaa5e4a4a8a14a5a0e8ed579963a95fc0cc90d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2546522ae58973da9c5ad69ac9d8e3c3cb0894071570cc4e20a65b6022e828a5`

```dockerfile
```

-	Layers:
	-	`sha256:b519cd565f22921a1b80ec710020d587c300cc2f783ea88066902d11ae447757`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 2.1 MB (2134794 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd1b2a98552d7e2d37a83469c987346466777a7da05252faddb18d9b04ddb0a7`  
		Last Modified: Mon, 28 Dec 2026 21:57:37 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:73b941b36201e12c1922cfe2fba1383a8ea629421459fb2b795d098eccd39e67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.6 MB (44605145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b6fa7fc15a28e9ba5f5cbf2a2f0a34598a3777c73028164cc3c8febb5f6f61b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:23 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:23 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:19 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:19 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:19 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:19 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:19 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:19 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:19 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:661e2a60d3b872323081db96dd5f98392a05f8a28915318766f7c779a8671af5`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 1.4 MB (1447476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d34ecd45aa8cc411233cf6129086d6f7d8b03ca49a9d485eee2ce8d4ee64c64`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14cfdc9ca7c26ec0318a60afe1e37791a15c69b87e4357b36fd8ea2247b9d235`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 16.8 MB (16807293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a8e3c0da5c5a3982a1ee7fd9e5682efad12432a0faedd6cef10d7c7f9b57dc3`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:c6a1bf9f9d17f49df4b23cf161c0478d60d3f0391043f67132905b9c404f33de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9188609bb1125cba3bbe1721d3d40dbdfb2ad91eb9d95b7edfaf8a84bcbbed1e`

```dockerfile
```

-	Layers:
	-	`sha256:8e98524527bbe863e5bf95d8074573e3dcc17cb10a712d26fef63dbe42eee85c`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 2.1 MB (2131776 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7650b862f072f508ae27562eea16b7c9ef2a45b8d2b839205547ad7a88b6ffae`  
		Last Modified: Mon, 28 Dec 2026 21:57:27 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:bb946192b45623c6041b10801262d2693cb103c5265e303031c8cd2aa5f0665b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.5 MB (48452696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd0fe84b5fd4d414f8223b4c7108667ad3b63498566d1803c44318b38e92683`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:06 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:06 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:59:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:59:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:59:57 GMT
USER haproxy
# Mon, 28 Dec 2026 21:59:57 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:59:57 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5641413a1413b738f6c7876ec9da6616c3343ac592627ff244fcea526bf885a4`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 1.5 MB (1520652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:551e1424d0b2d585dcf83c23b223a9769ce4bc3dea7e40a722c8f7e9c5152f67`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24bbcf0c2d65196e81146d2241e37aa1dc46b58217acff5c697d7182b49e52b4`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 16.6 MB (16646111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d0a1de9cf43330a2e5ed66b45db9101fb190d8a4c163add308b5a5d0903ad2`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:12ad95df731f025033650f866f2c297e409907aa568e0a408252e145740f34e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcf73a57f18741e0b1f20c5bee92de5a9a1a0487a42a5acdee6a3a832be0c0b7`

```dockerfile
```

-	Layers:
	-	`sha256:ca62e6144424ae0b49f2a121a79ed79d11e5c606ea6abbff47ee6a475870a32b`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 2.1 MB (2130658 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e94e96deff4626cbeef95283b5b870671b32d6761678dc168885e2f47d5edc0a`  
		Last Modified: Mon, 28 Dec 2026 22:00:11 GMT  
		Size: 22.5 KB (22495 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; 386

```console
$ docker pull haproxy@sha256:ba1c4bf07a811b548ca1cfdcb3f282e525f1e0214bae46fe9946189086a17482
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49523395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c04c9e1307ad5e3dddf569cfab3a5667d5c3e8b52599117d9665d6af8c33f135`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:32 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:32 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:23 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:23 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:23 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:23 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:23 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:23 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:23 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa32db6fc06aa1548dc863924f87022a843e6477657e15dba885ea9821af52fa`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 1.6 MB (1562066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2a20c1fb4a59b850f037c0ab594975c60476a5c9b8d3256dbcc3c4983a7676c`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4cd9a01c9de11e055c6772a2508b65ed742f72b3899f4c35bd9fe860caeda41`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 16.5 MB (16514624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc294cfa3f2739f2a9ae24a36a5bdae15b3ae43cc950aef8b3f710da153b43de`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:17fe934eb15a090f051010400f7f826aa3fd7ac7103842f9414a7caafe524bc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d5422519d7beea9e72c7b2f166faff7dd6f374c4b0f58d623c6bfb5c9d1bdf3`

```dockerfile
```

-	Layers:
	-	`sha256:d313749196d1f5126254b2a9d9a84c7fb63e46d9a14e36b6feec3b03a419f9d2`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 2.1 MB (2127450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec9a879bcdc2a5ac262513c129ff26b194be2b2395dd721b153f59627e663818`  
		Last Modified: Mon, 28 Dec 2026 21:57:30 GMT  
		Size: 22.3 KB (22292 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; ppc64le

```console
$ docker pull haproxy@sha256:48df1729a326bca832e62a6e656aa70d62f360d77fe1cefcee37970594239c4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (52979386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a094b8711ed184538fe9d86e6b27a1b9f01209ac7ea5c5bf0c5e7cc31a63b285`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 22:06:37 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 22:06:37 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 22:06:37 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 22:06:37 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:06:37 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:06:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:06:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:06:37 GMT
USER haproxy
# Mon, 28 Dec 2026 22:06:38 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:06:38 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd4e39d58292e54053741beb8351ba66f0bac80d17678565e7b6c6c8d6272028`  
		Last Modified: Sat, 19 Dec 2026 02:15:16 GMT  
		Size: 1.6 MB (1595817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cd086001f80c90849683ddbc42155b03f686cb48a42db9c5f624950c7f4880f`  
		Last Modified: Sat, 19 Dec 2026 02:15:16 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa02859b3bb36195ece6948ea83f9a3b7c70ca531e65275bc37610f6be72909`  
		Last Modified: Mon, 28 Dec 2026 22:06:54 GMT  
		Size: 17.6 MB (17643588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33d297429da7e8f581158b7354c46d92550a32e7f5ec304a35ee50a989461291`  
		Last Modified: Mon, 28 Dec 2026 22:06:53 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:fb9293efb3fad2de68e313114506ba054f109c0c34c9c33e72913cb41539492c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2156465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23d1a8f8f9341c95f2f0c566af51f9a3f5c5eb8f2ddaad3810dff4bb4ee12556`

```dockerfile
```

-	Layers:
	-	`sha256:36228b2a595de205dc3ec99a06479d62ad2d2ec759dd8b4b70020620827c21f1`  
		Last Modified: Mon, 28 Dec 2026 22:06:53 GMT  
		Size: 2.1 MB (2134067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aef0b340bf2237545f9daf6a3121ca6cdb3edb2cc1160289cf61f007498f8db2`  
		Last Modified: Mon, 28 Dec 2026 22:06:53 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; riscv64

```console
$ docker pull haproxy@sha256:4183bf2ac817ce96edf038ab9d7039b218a7ca1d78fed19fd8c45af8f3fa2159
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.1 MB (46095426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33eaea794039e24d0508d4cf0796dc9838511e1ba908f7686b3c4953e70e651a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 11:56:30 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 21 Dec 2026 11:56:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 21 Dec 2026 12:18:48 GMT
ENV HAPROXY_VERSION=3.5.1
# Mon, 21 Dec 2026 12:18:48 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Mon, 21 Dec 2026 12:18:48 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Mon, 21 Dec 2026 12:18:48 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 21 Dec 2026 12:18:48 GMT
STOPSIGNAL SIGUSR1
# Mon, 21 Dec 2026 12:18:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 12:18:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 12:18:49 GMT
USER haproxy
# Mon, 21 Dec 2026 12:18:49 GMT
WORKDIR /var/lib/haproxy
# Mon, 21 Dec 2026 12:18:49 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c679de3827249075b50197bc61033b8d03edc5dfc0539a2388006771506dee`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 1.5 MB (1493191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ef854b50e303b081838884b1eb684f1407e7c7e7aced22223317670e8e308c1`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f136ce4f66be0535a105bf1131e6948cde8d0022ebfe94a5ad24157f332bb1`  
		Last Modified: Mon, 21 Dec 2026 12:20:01 GMT  
		Size: 16.2 MB (16179506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:031eb628351c3db5648236d60631202fddc7a1675abbe6d8e9e0386bcdebb2b0`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 450.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:f2cdbe665365035d9943771fed20769f14b1084087a548a448255dc61af3219c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2147113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff62880c2381b45477fc26f2628bf247dce4507e4a015344da5a9830fd60b872`

```dockerfile
```

-	Layers:
	-	`sha256:bf0ed6f6ab774968f9220a0ab94550e223b4c7a27b5251856865b4ba3a367e2a`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 2.1 MB (2124715 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5ca3e981e4ccefa17bae74a9b8ec96ecdf2d05322045cdfc46dd8a8db4802a8`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; s390x

```console
$ docker pull haproxy@sha256:292fbe4ed06d62027d6f44b17435ed3e07f052979de796dba25f8c4f185dae50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.8 MB (48800189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44c8a2d2c6decf9c24443b50a013a3f6363d79718e58a49d293613f2eafa5044`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:54:54 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:54:54 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:56:09 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:56:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:56:09 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:56:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:56:09 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:56:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:56:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:56:09 GMT
USER haproxy
# Mon, 28 Dec 2026 21:56:09 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:56:09 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c5420d9909004f05a75615d1d450baf3b97d8ff8f1034800caab8781f775675`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 1.6 MB (1557148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c05cd2612c957bea92fda811fb7b2712bddda6f50cebc45414dffb7957cf154`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d9866509e8c6a77945ae45858dc47aff7a78b515568f33717ea5daab0ee7070`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 17.2 MB (17247165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f658c05cce9a8b5c72fec5f2d583f8b37664253339b9e7ac92e96d02fae7a445`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:7101ea7c2b7666b80acb4f75dd9e437cbea4bd34688f91088e496a7056d36abd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d155cb3fbe8ac471752008c809f4d01a6cb56f815288f34c9ebffdb06f920c82`

```dockerfile
```

-	Layers:
	-	`sha256:8ba7fec3046034ace390ceb0297ce09b6bc1628a47a0530f5c9494f96fc80d88`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 2.1 MB (2131797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dec07075bc2e2518dd18d943e54ddd3399e00ab203cb66320b91e1d4e4c53def`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json
