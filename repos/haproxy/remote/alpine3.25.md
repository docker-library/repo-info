## `haproxy:alpine3.25`

```console
$ docker pull haproxy@sha256:41d4b184a81d499ecd2fbb5cd3e268a7c93d7c0a4398c26133e1efada4766cd4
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

### `haproxy:alpine3.25` - linux; amd64

```console
$ docker pull haproxy@sha256:528c432f2e74769cb1cff02e8fbe71af562c34ab32ad5a5d9cdb3ec47c3533aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21475866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5743be11a05571f9699031f6b89866c1b8c445c02d44ce07fffa29578383a7af`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:40:59 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:40:59 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:41:44 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:41:44 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:41:44 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:41:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:41:44 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:41:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:41:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:41:44 GMT
USER haproxy
# Fri, 18 Dec 2026 21:41:44 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:41:44 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8edcd3a20680e6ad98a676a0713f9976830e3e7a2bba4b9764e724fc0b70b900`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 787.8 KB (787843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:618389030d3cf71000b358dd40fd1830e9884bc3ca4169abf18f1861dae1e4e8`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c7b44689e72531020082f941343a58b7184095e884d478d08835173060a024`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 16.8 MB (16812760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:695f61149a045bf156200ea71ea0b1de25dfc9fa1044d711c80f6535eb7b1ebb`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:0592752a299783db5b1df89dbd1896ea6e95a2ae57a4bc6d465fc1083be37ef5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (240996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a02f54c2f69fa97469adb357161f82861d8e2a67b72452e655b9fae98b4c76ec`

```dockerfile
```

-	Layers:
	-	`sha256:8d181b32329de72ac494535d0d504adc41b5f181f83935f9f1c689111a4a1441`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 219.8 KB (219827 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7e4f869fa5cee844f438a0b54e709e59913a7ee9efd1f3cb0a2b8e05c44e3c7`  
		Last Modified: Fri, 18 Dec 2026 21:41:51 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:723e947d9d70c8c5d249a0a07160d901cf946fbe1b4d505ec50ce1ba968b1b5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21433747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3c17ae4c42e86e161b27ac18eb03ac5ede12cd0069980957dea3d885ba3675d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:34:50 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:34:50 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:35:41 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:35:41 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:35:41 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:35:41 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:35:41 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:35:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:35:41 GMT
USER haproxy
# Fri, 18 Dec 2026 21:35:41 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:35:41 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f740c2517d7af19c435fb9bd5df902ad6f2325f7f6ff3f14336be8b772c3ff4`  
		Last Modified: Fri, 18 Dec 2026 21:35:46 GMT  
		Size: 779.9 KB (779877 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c908179a665fd4fb38cc7890c1496709ac2a776aedf27e54b588cb55111e5de`  
		Last Modified: Fri, 18 Dec 2026 21:35:46 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45922119728c8ecd855e0ccde7af30a86999e330555d3a43f28e36bc9b8d8722`  
		Last Modified: Fri, 18 Dec 2026 21:35:47 GMT  
		Size: 17.1 MB (17072993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:754caa0ed70abb49e1139b28c2f510d1ac3c44d4869c0e2e2e030f170b063617`  
		Last Modified: Fri, 18 Dec 2026 21:35:46 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:df06ea9f5227b08afb484e550cb0134730b7860009a46b7cc92a8bc95e67393c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:093a31e97b75189c0ccd21e856c484a9e91094d2b41205835e8f98672ca18b20`

```dockerfile
```

-	Layers:
	-	`sha256:567ceec20152674eccc33099938398840b54ab0624441a405bdc6adaaf8b6aac`  
		Last Modified: Fri, 18 Dec 2026 21:35:46 GMT  
		Size: 21.1 KB (21076 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:a5349ef4abc14d1799f0456a30f7f4dfd7345b9a73e6d74a8f815f5ea4ad5146
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 MB (20966350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2786ab033d90e395ffe269aaac12f59e47764721b5bc75bda5b994d6deb7c3d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:35:04 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:35:04 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:35:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:35:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:35:56 GMT
USER haproxy
# Fri, 18 Dec 2026 21:35:56 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:35:56 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b302f3f631ea40e69545fef5a4e311ff7e9072506255f421f5755ef55da24b7e`  
		Last Modified: Fri, 18 Dec 2026 21:36:02 GMT  
		Size: 734.0 KB (734020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c125253613355b69fd74b58a8f5f397b467ba44b8c9035643c836429bebd0f19`  
		Last Modified: Fri, 18 Dec 2026 21:36:02 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8e57241d4cdfe081b620b7a2161a09b6f7b4b22a9b28513cd6116858b7f9160`  
		Last Modified: Fri, 18 Dec 2026 21:36:03 GMT  
		Size: 16.9 MB (16944355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cf61f66afa6deb3a3027481ca5597b812d3c524b6cba2f10feeb6008e6dd6e0`  
		Last Modified: Fri, 18 Dec 2026 21:36:02 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:c8f0d8e23378e2a2bbc9b1cbd1efbe97471fdd7a1de8ad05e517aaf46f7382ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:514c09ad63a40215a844a069cf3d2583fdfab4ded53e6db4a6761ada3d6a6a91`

```dockerfile
```

-	Layers:
	-	`sha256:63a28ab290f1d643c7422df290a3c7d6839375826844bdde95663f1e4ffe2997`  
		Last Modified: Fri, 18 Dec 2026 21:36:02 GMT  
		Size: 219.2 KB (219200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72fe968402192dee64353a019d4c3a2cbfaea9999298e96bbca5426102e2f3af`  
		Last Modified: Fri, 18 Dec 2026 21:36:02 GMT  
		Size: 21.3 KB (21291 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:91b9f484761f8f4d2ac1207d57524439278311ab1dc72459fc3721b5f33ad255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21595323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb3cf84b190df64547bf17348836087f14953c68578945dc4be6c65e5665f94b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:38:30 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:38:30 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:39:13 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:39:13 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:39:13 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:39:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:39:13 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:39:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:39:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:39:13 GMT
USER haproxy
# Fri, 18 Dec 2026 21:39:13 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:39:13 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ce5bda767fdd17ccb84a35bb3ea09a191b3656664cb294b6ed5d0b2902d482d`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 801.1 KB (801058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed2728a50e0dcec65846732f17a1f21b87454ca8b32cab89899b087884df3af`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a14247f420b9caf8953ce4dacaef0684a87564e65639cca364c0f64ba160631`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 16.6 MB (16583608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f1df2cd6bd6fcf2baadd57a8c123e7558ae437e84f85977478e8308ce14230f`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:6fc3c1125bd9308e01974414212c538d40f46380d351a80aadb035d53d6ff28f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.6 KB (240613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df4ba47c323775e47419228790c62141606d21c4c6aada5890da785f8f630024`

```dockerfile
```

-	Layers:
	-	`sha256:c36152549d19a5223f5d19fc85805a0d713d18a4b72edd7ad1c61ee857b05032`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 219.3 KB (219286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d33a881ead24f132e82edf14cbe728def9e995f5f9d0a3531bc1912a60a4edb4`  
		Last Modified: Fri, 18 Dec 2026 21:39:20 GMT  
		Size: 21.3 KB (21327 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:128c227674249c3b6519708d933c499813f5fcf8903d8caa1efc11ac13c7b407
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 MB (21073473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b37dbb52ca75fbef60406df04046adab8ac01bd12963ddad0b0f8e01405cb878`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:35:10 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:35:10 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:06 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:36:06 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:36:06 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:36:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:06 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:06 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:06 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:06 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0750f88f48273e67aaf0ea0941539e99b092e5981709f1069eb8f1b45ee2ab3`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 792.7 KB (792685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da2d29b926835da6c5db96fdd6244583c8221259f3c2457fc65c7209401a2c18`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:285d7a4152f21c1feb9f8e4eae0f457425cd3c0a1fd10ac5b1fcf3077dfac1c4`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 16.6 MB (16583116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a55b7c9a73801a5578f86bb6c407ebadca5c03ec977f32e844f63848b95dfe01`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:5a14a92d1635af9393058f1fad6c93e96894764823060a86e268480ca6b5912b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.8 KB (240828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4926b1d8d35f7a2ad8f5e2d33ecb0da6db0d9abd8b6277291cbcba6c38ec75a1`

```dockerfile
```

-	Layers:
	-	`sha256:03ae0db07afbec2cfab0ac17d904a5b9e11bc2359fb1c575f50e4b06e1eb9e16`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 219.7 KB (219705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fb9eb7a295db568e715f954ea91fd0964d9865358dcac7cdc907fd7fba22466`  
		Last Modified: Fri, 18 Dec 2026 21:36:13 GMT  
		Size: 21.1 KB (21123 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:b30fe177b454db767627dd6c260a93911c9135844ca8dce51ff43f052eb89c73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.4 MB (22414368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c91d94599acb46716b89ea9dc490ab6748cf5a64fc4f61a7507435c6e99459b1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:53 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:23:54 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:48:06 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:48:06 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:48:06 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:48:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:48:06 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:48:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:48:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:48:10 GMT
USER haproxy
# Fri, 18 Dec 2026 21:48:11 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:48:11 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad97879da715d6eabeeb259045aa8a586cfc08060889e162734ed82c432cf251`  
		Last Modified: Wed, 16 Dec 2026 02:24:59 GMT  
		Size: 823.0 KB (822969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02679ceba5f707514a901ff1cdea3b5d474a6b3facef34418a00e2c958d6b19a`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7cdd95d4cfdc9e49202ba09ccd918119da745a2f9f4983e82a526cbcceccc64`  
		Last Modified: Fri, 18 Dec 2026 21:48:25 GMT  
		Size: 17.8 MB (17751372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974d3a069f100f41a6b5ca5bf4c0d53a09e9a76a454cadcfe6e19d4dea1c4e7`  
		Last Modified: Fri, 18 Dec 2026 21:48:24 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:f08b90668a0a7e9ecfed88dd1f8095d5b8b7fd632e67c62e52e4940ece79684e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5d323c826405845a280bb1dd53c14bd20379018b26d2c83d0c5d7d32d045e0e`

```dockerfile
```

-	Layers:
	-	`sha256:2b567667902fe5e739a77da5da24b9d59483d3b184492eaaef7145d3ad595c8e`  
		Last Modified: Fri, 18 Dec 2026 21:48:24 GMT  
		Size: 219.3 KB (219251 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:afcf267dfe6ed3f0eaf86afcf404a2b9eef87ba2009116ed5b46da2df0f466ba`  
		Last Modified: Fri, 18 Dec 2026 21:48:24 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; riscv64

```console
$ docker pull haproxy@sha256:39a3ab87b711db072d99c2fe2fad210e97cee4e7fb864c58ecb13b6656be5511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22588336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8acb8c68fb8991cd3e08ca6bac315a25d5bc78e7ef3ca15d4d9f1be4b36188e6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 13:33:42 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 13:33:42 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sun, 20 Dec 2026 19:51:15 GMT
ENV HAPROXY_VERSION=3.5.1
# Sun, 20 Dec 2026 19:51:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Sun, 20 Dec 2026 19:51:15 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Sun, 20 Dec 2026 19:51:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Sun, 20 Dec 2026 19:51:15 GMT
STOPSIGNAL SIGUSR1
# Sun, 20 Dec 2026 19:51:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sun, 20 Dec 2026 19:51:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sun, 20 Dec 2026 19:51:15 GMT
USER haproxy
# Sun, 20 Dec 2026 19:51:16 GMT
WORKDIR /var/lib/haproxy
# Sun, 20 Dec 2026 19:51:16 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fecc10b0497f4cdd320903548be6b0e27279ee3f83e7f177b277c8e96fcec3e2`  
		Last Modified: Wed, 16 Dec 2026 13:53:05 GMT  
		Size: 807.1 KB (807057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c00c3601cf38204769e95cfd59ec0889598a4743c83e649f44904243a77c05`  
		Last Modified: Wed, 16 Dec 2026 13:53:04 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9131b2ee476f1a75bd33e68c8c567a60b156ed8bfdb2dd06af7ea7712ee74309`  
		Last Modified: Sun, 20 Dec 2026 19:52:07 GMT  
		Size: 18.2 MB (18180576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d40af9a2424e4deb269e7eedfe693bcab9de049a93f014cba3253bac2f790f83`  
		Last Modified: Sun, 20 Dec 2026 19:52:05 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:59c7c201a53e4f25ad91a3862244076c2e6cce578cd658a903e726e23eec2e91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7464c64b3b10b268946c6102bdec388e16bbe6667460c7b5d6151663cfcc2b28`

```dockerfile
```

-	Layers:
	-	`sha256:f8bb1272ccc82289012425e4d4404285266953481ddf3192b770f0742522bfc1`  
		Last Modified: Sun, 20 Dec 2026 19:52:05 GMT  
		Size: 219.2 KB (219247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2ae3722af944bc9396a2b7d3454db17b739538c331dc4ddeda5a6a56ac3a207`  
		Last Modified: Sun, 20 Dec 2026 19:52:05 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; s390x

```console
$ docker pull haproxy@sha256:a07cd528b8541a704456cdb7322e032ce8524ace1ac237099b0c7f2cac9c1245
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21910821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a24efb64656aaffe83185fdb01f192fcfec4f4bf18520413def3d69f2bfe6f6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:19:29 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 03:19:29 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:44 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:36:44 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:36:44 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:36:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:44 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:44 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:44 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:44 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d83f23ee14cfcd5bb40d42c362e40e3a11d8d8c3813fa58a0783d3cc480b99c`  
		Last Modified: Wed, 16 Dec 2026 03:21:04 GMT  
		Size: 850.9 KB (850903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aae8affe89553dfa1dccdf8d77dd972e54f6125c7fc94eed360203f08ec3def`  
		Last Modified: Wed, 16 Dec 2026 03:21:05 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14aa04cefe7855aedf5649b84d40c64221cb2f960905dde24db63685ea920dec`  
		Last Modified: Fri, 18 Dec 2026 21:36:54 GMT  
		Size: 17.3 MB (17325429 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36dc33cbc1e65091ba94f190d6d472065a4b9804a104b4437edeac4dceb95995`  
		Last Modified: Fri, 18 Dec 2026 21:36:54 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:487443de1b74880b6a177ef3ed56bc9b199dd0082195ddabab5250d477bc44b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.3 KB (240313 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd741182763f0742daceac46240c5cb5062d178ab2b61e44a5197d4a87d59380`

```dockerfile
```

-	Layers:
	-	`sha256:5a2994293e2509cf550920ec306d4e8e1911068e1a3362add574378d545c6c40`  
		Last Modified: Fri, 18 Dec 2026 21:36:54 GMT  
		Size: 219.1 KB (219147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58862a5f9ccef5c28012d8d7ae3dee0d25e7480dbd9c4cd051e3667bd88d9fa9`  
		Last Modified: Fri, 18 Dec 2026 21:36:54 GMT  
		Size: 21.2 KB (21166 bytes)  
		MIME: application/vnd.in-toto+json
