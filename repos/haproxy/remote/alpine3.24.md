## `haproxy:alpine3.24`

```console
$ docker pull haproxy@sha256:3d582482834d79c27172e8fcfb4ca8d1e5b083bb13ad0381a4015d4e4ec05ad9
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

### `haproxy:alpine3.24` - linux; amd64

```console
$ docker pull haproxy@sha256:41cf81b76e65af5947fb3f07361897a98022e3c45f526fb662bdb4731fd98536
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.1 MB (24069173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ca564a62dbfb83dc96a19b5f855943bcfaffddaa821c7b981d9c8bc5b873b94`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 00:55:13 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 03 Dec 2026 00:55:14 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:56:01 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:56:01 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:56:01 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:56:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:56:01 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:56:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:56:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:56:01 GMT
USER haproxy
# Thu, 03 Dec 2026 00:56:01 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:56:01 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188978ac9dc7a5f50a4f45482efd551b01d99a6c9c863bd5abfdf4f827819be1`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 785.4 KB (785377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34dd1e7454ab329b7f0da1d84be72eda5df8a8e73415d9486a1c00ec235e8839`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:882b199eff911e0189c27e2e144932aca57cb143ad08bc21483c5d0670f6de9a`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 19.4 MB (19428680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e18f433b2f037bb14c33b1731e21ea1c540aea1f2dd052c47c0400b1ec0dc612`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:107fa500914a7f7306115901a9096e21d5411c830fff2217f5bb2971cfe34848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.9 KB (228916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:447c6438d5451366dc0f916769a23d876bea60a72d0a82ea9f2632a2e2233f93`

```dockerfile
```

-	Layers:
	-	`sha256:bad7e203e5ff764972a54195d6cfe42a0ceb44f11c73d45c9cd58e1b9f23d36f`  
		Last Modified: Thu, 03 Dec 2026 00:56:08 GMT  
		Size: 207.7 KB (207747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9e0b4c3fd95f5ed53e7f7c0d9f140bc4a979ffb560a035bace20654dcf2230b`  
		Last Modified: Thu, 03 Dec 2026 00:56:07 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:054a07a8b5dcc00118514ffbce0cf94fd9d15698f41da712989ea59a3399db70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.7 MB (23655196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c671f06f7c013be8c34d2f3dc88e2da2cc017dfcd9f4b023513dbdd23e4e1d1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 00:57:14 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 03 Dec 2026 00:57:14 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:58:05 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:58:05 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:58:05 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:58:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:58:05 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:58:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:58:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:58:05 GMT
USER haproxy
# Thu, 03 Dec 2026 00:58:05 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:58:05 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d32e3b9058147191815e6f2355b7c9c49a450c1c63d534826ba5ff404c999183`  
		Last Modified: Thu, 03 Dec 2026 00:58:11 GMT  
		Size: 776.9 KB (776890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:766a20100c33da0f21ff77077b0027af398e330efec50c0c024597891cbadc72`  
		Last Modified: Thu, 03 Dec 2026 00:58:11 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc79d2df02e751bfabbbf2abe441f383075dfad2ba2d3a03335fe0f6db9edc55`  
		Last Modified: Thu, 03 Dec 2026 00:58:11 GMT  
		Size: 19.3 MB (19318468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c784e0ffd9fc1aa9c1126095f39b3938f3a12e82c0389f667c944b1df58cc0a4`  
		Last Modified: Thu, 03 Dec 2026 00:58:11 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:fba6d9b85871af7e6e3e5b56a602061d32b9b27fe5d40b7d4d0ac9a046074ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e732fae2e470305a6f6d73fa2ca2f3041495f1c1cb52e90e0eda87d1a179154d`

```dockerfile
```

-	Layers:
	-	`sha256:af000590e2440a52010041e2e4fef613aaefb35b30a1dc9f1f923f1d4737c340`  
		Last Modified: Thu, 03 Dec 2026 00:58:11 GMT  
		Size: 21.1 KB (21075 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:cd156c461ebe9c41eb11da431675a69931c08ac41cca3d27ca68b48149c836f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.0 MB (23022394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c45bcd2a324a49bf54ab8ee3b57c6399024c6295af42a67502d59af14925ad0e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 00:59:24 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 03 Dec 2026 00:59:24 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 01:00:16 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 01:00:16 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 01:00:16 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 01:00:16 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 01:00:16 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 01:00:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 01:00:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 01:00:16 GMT
USER haproxy
# Thu, 03 Dec 2026 01:00:16 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 01:00:16 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45dde39af1cb415997ea84bf1860447b8425b9ca85031953adac9b6dd2bb1fab`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 731.5 KB (731502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb69b55c9c8fa010525b0eeaedd6c3fa93a2a9821986064a1e4737498d6ec7c0`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e5cf396a9f9913749b6fdf173f6193d009c50c0bb9985856774d930f5f9df96`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 19.0 MB (19021722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fd7414db58f5f7ff9407503e1148d8ec3e26a96d97b6b19cfcda00f8bc991be`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:6cde5a1298f761b58156bcfdc59ff32e9d45d72a26bcb6a28f9d6f03dd3cd02e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 KB (228440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84a1448a9e5fb60638b598fe2bbe0a05c1baaac3d54aff31de00c2642c896e40`

```dockerfile
```

-	Layers:
	-	`sha256:450632216646f3d70881763e7bb1b53c41a7ce44b31c769eb909e2082243b88a`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 207.1 KB (207149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1835693d7fe2665aea18e461c6bb518eeff7abf637146e35f20e6c55b67023b`  
		Last Modified: Thu, 03 Dec 2026 01:00:23 GMT  
		Size: 21.3 KB (21291 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:89542ffacb24aa2f4c316e8bf37a2ab687f5abebce511942250ed9cd9476fcac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.5 MB (24490551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83bb7fc9797200822ac663327e49b9742227842778cc860d5882f66daa1e6e01`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 00:56:59 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 03 Dec 2026 00:57:00 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:57:43 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:57:43 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:57:43 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:57:43 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:57:43 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:57:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:57:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:57:43 GMT
USER haproxy
# Thu, 03 Dec 2026 00:57:43 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:57:43 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20eeed1f5ffd64e44b6e576446eac166ad7fcdfebba1addbe8c684a72f182e99`  
		Last Modified: Thu, 03 Dec 2026 00:57:50 GMT  
		Size: 798.5 KB (798464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eb93b8b0da377fad3c11b15afb9e3a47ce20fdfc4fdcb21cd438ef9da297b4c`  
		Last Modified: Thu, 03 Dec 2026 00:57:50 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64f2478f803e99b12034dc99e7b3108ef39cf6736e4f811aac0189874851fafb`  
		Last Modified: Thu, 03 Dec 2026 00:57:51 GMT  
		Size: 19.5 MB (19500056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:559e69a17edbcea886854ca92a353323ad03ee08038059881ca5e88551a061ea`  
		Last Modified: Thu, 03 Dec 2026 00:57:50 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:fa01c396331a82c9ab1e3a82becbceb9a5256daf9f0f350f26fff992194b17aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.5 KB (228504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:881a6afb3cc11e083cd340fb1e23e9d42c2a73a29244eb6cf025db71b3a3d1c4`

```dockerfile
```

-	Layers:
	-	`sha256:45d5b0a160198325ea0bfcd8239d0266a2038f95003770aa5d8800ce7b820db0`  
		Last Modified: Thu, 03 Dec 2026 00:57:50 GMT  
		Size: 207.2 KB (207177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1017d8a547301df11418d583d599042c44a3bdb482589c78d2c0a9c9229d8602`  
		Last Modified: Thu, 03 Dec 2026 00:57:50 GMT  
		Size: 21.3 KB (21327 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; 386

```console
$ docker pull haproxy@sha256:4aeb00f84ec43c01802ba4a135e417861b4ebf50431d5b81c3f353a9481382f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.5 MB (23488486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a770ba0a2f2fd13b38526b4060933fbc350466270725198b41d7721c231af2e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Thu, 03 Dec 2026 00:55:30 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 03 Dec 2026 00:55:30 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:56:30 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:56:30 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:56:30 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:56:30 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:56:30 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:56:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:56:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:56:30 GMT
USER haproxy
# Thu, 03 Dec 2026 00:56:30 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:56:30 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b21b3773f0f3e17e20f833be94014a8739472496bebe3085f812d84aba9dee2`  
		Last Modified: Thu, 03 Dec 2026 00:56:37 GMT  
		Size: 790.3 KB (790336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c72be68b39ab1ce22e1ff60dacb5d97111251d7a382c24d19862e6ac17a08c29`  
		Last Modified: Thu, 03 Dec 2026 00:56:37 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f00b38a5379f5ba0daf3cfea744f65e0735d2bacc1cca97966e245fb0ab2f214`  
		Last Modified: Thu, 03 Dec 2026 00:56:37 GMT  
		Size: 19.0 MB (19016354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5e340d6156f77a0f7e54d1158d3bf321452a416cbd54cbd41b78abfef4f0f42`  
		Last Modified: Thu, 03 Dec 2026 00:56:36 GMT  
		Size: 440.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:4408e9e0552b957693c1c0fde2c1e90f1cb97d65d77460f652070fe6f4bb2eeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.8 KB (228835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b1b519a87ffc20fb9b9d2c0427692d828c8221e16021e4eaedb0a5d3173a526`

```dockerfile
```

-	Layers:
	-	`sha256:d6c117141dbc58ef47b9aa76037e42080c312a0c938f9a5904fec2cbdbf4b267`  
		Last Modified: Thu, 03 Dec 2026 00:56:36 GMT  
		Size: 207.7 KB (207712 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:488a04b2d938a3a4403e30af427d8146e57f89bb98322f107d4293889498ab02`  
		Last Modified: Thu, 03 Dec 2026 00:56:36 GMT  
		Size: 21.1 KB (21123 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; ppc64le

```console
$ docker pull haproxy@sha256:ab19ff7c7ea615c86758d16bdd8b1ae942d569d7abd3ed62854778c2b2cda587
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24887693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23b72d48ca8900c688710d8dbb992a2860153682a155955ca1abf250d4f66e81`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:25:40 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 05 Nov 2026 21:25:42 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 01:15:58 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 01:15:58 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 01:15:58 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 01:15:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 01:15:58 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 01:15:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 01:15:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 01:15:58 GMT
USER haproxy
# Thu, 03 Dec 2026 01:15:59 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 01:15:59 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc6d5b24291d6f352f899fd532b41468114718cda599fe9ab7f99d6d27c1d259`  
		Last Modified: Thu, 05 Nov 2026 21:27:13 GMT  
		Size: 820.1 KB (820129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6296ce30ed59a677efeca40ad5531e07540f7d680650dbf66fcd0f15a584255`  
		Last Modified: Thu, 05 Nov 2026 21:27:13 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df78dbd126cf732f10718b90da43e7ca28c3d13cbb0a6013827d87c9ec4567ee`  
		Last Modified: Thu, 03 Dec 2026 01:16:14 GMT  
		Size: 20.2 MB (20244208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:658839abd065b71c32202ecef07da021aa260f0d9c5df3ca163d35ae838d3003`  
		Last Modified: Thu, 03 Dec 2026 01:16:13 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:0c1cd084405d29627d7c44885b942294986d498ce031bd1b793714b32cdeb1a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 KB (228371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e452741ca220611c4eee8bb9781e78b0f727ecb6d00017527349370993715502`

```dockerfile
```

-	Layers:
	-	`sha256:786069b360022bc98add407201c79e9a3f614a5720e1936858f983187deb88be`  
		Last Modified: Thu, 03 Dec 2026 01:16:13 GMT  
		Size: 207.1 KB (207142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be2ad41e789bdafb4571aa05c8b57c1efe346537fad67d85bd22028369818774`  
		Last Modified: Thu, 03 Dec 2026 01:16:13 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; riscv64

```console
$ docker pull haproxy@sha256:bc9c0c406c46e0e19a259bbffc1fdf15010664500314e8e6eb432075d67e1fff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24851757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a88ab9456108c4e9d7dc70706d0087dfa5f75b89731b22b3083779678308a6f0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Mon, 09 Nov 2026 22:49:46 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 09 Nov 2026 22:49:47 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 02:51:33 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 02:51:33 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 02:51:33 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 02:51:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 02:51:33 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 02:51:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 02:51:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 02:51:33 GMT
USER haproxy
# Thu, 03 Dec 2026 02:51:33 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 02:51:33 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ea53636635b4e232efe75c63b2fb1892cc2073b432b5cacd58f63c59bbeb729`  
		Last Modified: Mon, 09 Nov 2026 23:08:48 GMT  
		Size: 805.0 KB (805030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2935853d1cba32ef560e8d86c5bb5fe8dcc3fec6ccebc5b59dfb5f46d8eac6c`  
		Last Modified: Mon, 09 Nov 2026 23:08:48 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6b448e31fe79465cbb7654596eefc38f4d65d2bc8ef8bbc721f451c021e1f7`  
		Last Modified: Thu, 03 Dec 2026 02:52:37 GMT  
		Size: 20.5 MB (20464673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b1eb838e3d026927001af9c9051d474974a14814faf8ec60a837bdbfe2cc88c`  
		Last Modified: Thu, 03 Dec 2026 02:52:34 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:b51a213b5d7d945d6a557a963f6ca8d643f4d4d86260d522a4155d2f917eea93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 KB (228367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39b5bbd4d0ffd451435d206c6c7c852d1274c0df869bd8cf6ecf4a73e911169b`

```dockerfile
```

-	Layers:
	-	`sha256:c66b4776390058e87bbe58d499da44977cb32fc26e5e28e26d002c296c7bb356`  
		Last Modified: Thu, 03 Dec 2026 02:52:34 GMT  
		Size: 207.1 KB (207138 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0260c9da88f556c8f91c93fd6287415f5b01d048c72e14e487c2ac796ad2d9b9`  
		Last Modified: Thu, 03 Dec 2026 02:52:34 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.24` - linux; s390x

```console
$ docker pull haproxy@sha256:bcb1d664ffe6ea97819315e48d888280d996a4232ab4904740b34fd39064a5cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.3 MB (24287299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86e9a7adf269bafd2cb5f44ac2bcdac622196467827bd71521196f609c70dda0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:29:53 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 21:29:54 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 00:55:48 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 00:55:48 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 00:55:48 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 00:55:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 00:55:48 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 00:55:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 00:55:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 00:55:49 GMT
USER haproxy
# Thu, 03 Dec 2026 00:55:50 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 00:55:50 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c64d69856c7b62f3ef3819240babac6bb7e04285caf553929a8592d8672b6ddb`  
		Last Modified: Mon, 30 Nov 2026 21:31:26 GMT  
		Size: 848.3 KB (848299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfebe9b4a307d3de1a944a10ab32f2679ecc3c825283a81c13c1489f9651442f`  
		Last Modified: Mon, 30 Nov 2026 21:31:27 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b4e68405e3463a48e4a75a4935a992cbcd17e2dff02480f6a066fa8b916e00d`  
		Last Modified: Thu, 03 Dec 2026 00:56:17 GMT  
		Size: 19.7 MB (19716886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d219cb93c434ea387710dc862daa7805981f748a4ba40189e61dce8e9eb432fa`  
		Last Modified: Thu, 03 Dec 2026 00:56:16 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:ef7b5b84bc91b9bc374415989592daa88bf17d1b0819270d702918a90577edf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.3 KB (228265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dd661fc8626fa40ae3e3f49c57ed5a91d077a05fb36f65961c869d00008e89f`

```dockerfile
```

-	Layers:
	-	`sha256:61d2bb0fe8aced75ebab43b36903c02cdfaec316e7b0ddc2803440eb3eaf52e5`  
		Last Modified: Thu, 03 Dec 2026 00:56:16 GMT  
		Size: 207.1 KB (207096 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc95fb206ac5f37c4d1078c599af34033efad34b3e5f53e4c1d5556b2ae83711`  
		Last Modified: Thu, 03 Dec 2026 00:56:16 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json
