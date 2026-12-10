## `haproxy:alpine3.25`

```console
$ docker pull haproxy@sha256:41a4f3b35868f48abfb9627e7a4d488da2b81874a3c9d2e53b0d3493a09e31a1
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
$ docker pull haproxy@sha256:f6816297ee38f3ec7736ca1cfa848b3244efe58b30b997b4b0d9eff73329456a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21453725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7d13204d9518c68ca7728f3c9a45489599594d37ecc160ab51bc4f927bbeafc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:18:39 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:18:39 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:19:29 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:19:29 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:19:29 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:19:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:19:29 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:19:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:19:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:19:29 GMT
USER haproxy
# Tue, 08 Dec 2026 01:19:29 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:19:29 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fcedfe23d723c8fad54e1da27054205b5a793fa087600b381d79cf5114bbd5a`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 787.8 KB (787825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9182ec834c6ca6e2f27ca22e2e39f11b6bc0c1543795c587ca8e7f6ca4aec92`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a61bb08e558e58aa6903b3b346531b3fa30adbd4bae7fa7717888c1eecb123f8`  
		Last Modified: Tue, 08 Dec 2026 01:19:36 GMT  
		Size: 16.8 MB (16794373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6e14eca4fce5708e0fda5f64496fa7ccb34e18c4e45b913db09a8ee26305148`  
		Last Modified: Tue, 08 Dec 2026 01:19:35 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:2a9a9af38ca4b2435c612d045fe7730b61e135221ce31642104146a17a2d9f5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.7 KB (229713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9468355b8d2cf447054056d866b9537346eaa474551a6ffd86deaca21162e087`

```dockerfile
```

-	Layers:
	-	`sha256:6f00ba8b698826cc9c0d4fb7d1b3942fef872e111154e8f7bf96a9a01b57deef`  
		Last Modified: Tue, 08 Dec 2026 01:19:35 GMT  
		Size: 208.5 KB (208544 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bbe68c59d9b9f02d6a79e0a71fb04b7cb13c6b6d49fd9db323d8cff8deced3dc`  
		Last Modified: Tue, 08 Dec 2026 01:19:35 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:6e32d95871f5a7984b09520f5f4db2a3d2aa726e3c5f3f035aa2057ece10dd33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21411285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46c5ffa6628ede3c0148b427d81888536b4207beb53bb7b258f592f29a89e7b5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:32:17 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:32:17 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:33:09 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:33:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:33:09 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:33:09 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:33:09 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:33:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:33:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:33:09 GMT
USER haproxy
# Tue, 08 Dec 2026 01:33:09 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:33:09 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5df5ea58e212292e98482c1c335ac6899aec7b3788cc72ea27a8eef6abf96831`  
		Last Modified: Tue, 08 Dec 2026 01:33:11 GMT  
		Size: 779.9 KB (779881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84b19807b93d53988c7376cc29b7bdeaa9358ad3f0fb64d450620db2352e0256`  
		Last Modified: Tue, 08 Dec 2026 01:33:11 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a3829a61585f3deb6ce0823eff927126a7b9b28f269bf5b6cbc3946685cbca1`  
		Last Modified: Tue, 08 Dec 2026 01:33:15 GMT  
		Size: 17.1 MB (17051758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:280d35ed5a42e8795f753e673e233c81cd027916d9dcb6fa24b52f38f6c8cfca`  
		Last Modified: Tue, 08 Dec 2026 01:33:14 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:708508cdac3d29b912cd7c9734bc33ebfce5c7b94604a521c3bf2994595618c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8472e7160632339eceea758f59b99018aad1ae90e767471cb7a9b02e0c9d5b21`

```dockerfile
```

-	Layers:
	-	`sha256:8c3f66d46660b627e9b2b52c2a937f7facc5ff472c38184fefc05c61effc0d9c`  
		Last Modified: Tue, 08 Dec 2026 01:33:14 GMT  
		Size: 21.1 KB (21076 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:698790ed741938494bd50cd87c20e2e7d9f141d52e89a67ce8abb135ae2c2d09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20946034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5408c36f7c7731ffc7e4aa0399306b583721f115924568d70cd899e65b7ec3fb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:44:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:44:35 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:45:25 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:45:25 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:45:25 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:45:25 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:45:25 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:45:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:45:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:45:26 GMT
USER haproxy
# Tue, 08 Dec 2026 01:45:26 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:45:26 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f92d44a7b5d6c06cd1909c7fb39f63f5c9f4f58d137a2e6cb87cbe0c7d73f368`  
		Last Modified: Tue, 08 Dec 2026 01:45:32 GMT  
		Size: 734.0 KB (734031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a1bb37bf6e6cb7c1e72b5fce939638f8e23a86abf58191348fe4175ec0ec682`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9400c43f4d90bfb7f1be60e8516276fea0c243c5f3241c6a8e741eadef27eb04`  
		Last Modified: Tue, 08 Dec 2026 01:45:32 GMT  
		Size: 16.9 MB (16925040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2fda991adce935419151d0bdb75c04ee51da0bd520a2a99f0f37c68867e4aba`  
		Last Modified: Tue, 08 Dec 2026 01:45:32 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:69bae3ddd41135dde401963e93d460a5867d4fffaf227e567ecc4933e986d09b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527ca4e929867bb20d38b8565c833ef526e9e7167afe2c499b3c0973317560f9`

```dockerfile
```

-	Layers:
	-	`sha256:578ccf76672feb5e07e3cdf35e9bb45134c0a4fc797c4dab5a2dfbd540344335`  
		Last Modified: Tue, 08 Dec 2026 01:45:32 GMT  
		Size: 207.9 KB (207946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52caa23278d3bf97c1756a4da3644e39662023fd6bc1152f949914bd7f28d47e`  
		Last Modified: Tue, 08 Dec 2026 01:45:32 GMT  
		Size: 21.3 KB (21291 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:ee01e06f232713a5315c6a7ced7c69b415caae612c199f4d344a3b844ed79d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21568976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b596326721b8e2a7af6c78df84b527dec6c4f4e1502646ab254cc39150e70d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:21:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:21:35 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:22:20 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:22:20 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:22:20 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:22:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:22:20 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:22:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:22:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:22:20 GMT
USER haproxy
# Tue, 08 Dec 2026 01:22:20 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:22:20 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5cf1c15ad5030fb174253fff8c2d08e05d7aa35a94078702156c2b1b25bb6dc`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 801.1 KB (801069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c60b8e4c5049ca98b42eea747310ff5a8e3eedb9a5be05ec923c47c608b90db6`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d079688306fc1828485e776a9779e9e24f0024f4eeb7b35b76b25bebe30549bc`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 16.6 MB (16561140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb09c865cae4d44d37a5c5b996704e4b52a5daf43e2acf3029369a1e6f373283`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:5f4d024e3d1c441b8798f3d6243991aae323109a554e48f3c4c65b3574386a13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.3 KB (229301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82bc08d2bd716d85a3efe2f00ce34eca7af15ba58c3a962909e27e97217b0d8a`

```dockerfile
```

-	Layers:
	-	`sha256:3e7c0fe54104210fb22d905879e4e84d6630959d6ad289a6a965c31f2f93151d`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 208.0 KB (207974 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3289d08675bfc16f6231ba7426840cc4364d1ed9356a653486906ea6e88aea2`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 21.3 KB (21327 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:ce4e86955b055f5468dfa2cc7c289cce46b51d236d399689b660bd25c82af5ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 MB (21050261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbdc9750104263f3aaca48229da8f1d02d4c8a66d572d4654d53c8c5a7da9edc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:22:55 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:22:55 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:23:47 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:23:47 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:23:47 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:23:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:23:47 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:23:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:23:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:23:47 GMT
USER haproxy
# Tue, 08 Dec 2026 01:23:47 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:23:47 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e771f74ff102c6fbd6840bc70c685e899b1715107549f98bae0829539130be`  
		Last Modified: Tue, 08 Dec 2026 01:23:54 GMT  
		Size: 792.7 KB (792677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1053589ba2c61cc05ba7702f5889e15a73a4f14da43b8a0f4b87ae48b0c3b56`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19874804c0a64f3f2c558dc7a215bc30b37c1b07307e09bd2e24bff81a29a702`  
		Last Modified: Tue, 08 Dec 2026 01:23:54 GMT  
		Size: 16.6 MB (16562183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccc48955dcaa7c3abb1583af13b77740817b94bd065f49c4923625362efad54e`  
		Last Modified: Tue, 08 Dec 2026 01:23:54 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:8d019190755db0717ff0cbcddd47e287400177f5f5674c47c26c89fdd33b9f24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 KB (229632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd46d4e0b84fe2f8548f855b1ec557f73810596f25d5b62b58b0562f125487e4`

```dockerfile
```

-	Layers:
	-	`sha256:5f141f077cf7e5877f269de0bb69b9f80a6a70d565fc5a1a0e8075307ebef152`  
		Last Modified: Tue, 08 Dec 2026 01:23:54 GMT  
		Size: 208.5 KB (208509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7dc41f361283f59077fc80168e4a12186f6db98fe9a594b902727dd730d35c37`  
		Last Modified: Tue, 08 Dec 2026 01:23:54 GMT  
		Size: 21.1 KB (21123 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:44ce71a5f6b0551d6e06aa762450f2128a23c92c860ebef66b3aef689868d177
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.4 MB (22391443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97a8e9966cebcceb3840de890ceabbb57c0e937ba28530a83641667f7f15218d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 05:00:42 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 05:00:42 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 05:02:13 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 05:02:13 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 05:02:13 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 05:02:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 05:02:13 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 05:02:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:02:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:02:13 GMT
USER haproxy
# Tue, 08 Dec 2026 05:02:14 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 05:02:14 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36c90f72c432623a433d1fa1689213807fe9242d2ad0e56938851c6a5feced27`  
		Last Modified: Tue, 08 Dec 2026 05:01:48 GMT  
		Size: 823.0 KB (822995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b986792a7e52856298ecbaef1ae8e3ca1621497110f70dd931737b5a32a55b62`  
		Last Modified: Tue, 08 Dec 2026 05:01:48 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dbac7602ef88f6d11f3ab5fd5148802da551c802a137df7e76beee256dc5f1a`  
		Last Modified: Tue, 08 Dec 2026 05:02:26 GMT  
		Size: 17.7 MB (17729783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dc53989794bb1f5d6b01137b1f0fc6fc537d3d9661280fb5a2d2146837679b`  
		Last Modified: Tue, 08 Dec 2026 05:02:26 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:fc2a1be4094f9d9cf1e313fd82c47611ba99ab1baaead96ed0d9734266e9613a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eec7fe7f71624d0d0f3a24ef85394c69f6d5ac01d77c243bdd6f487c0237bfc8`

```dockerfile
```

-	Layers:
	-	`sha256:d79a4e1ed58415aeb7506eeeffafe2d9df55d8eaff8978ed9554f11093887f6e`  
		Last Modified: Tue, 08 Dec 2026 05:02:26 GMT  
		Size: 207.9 KB (207939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c40a735d0cbada200aa7275475ffab55fae1e6d4c042ff231ee323f6b4c6270a`  
		Last Modified: Tue, 08 Dec 2026 05:02:25 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; riscv64

```console
$ docker pull haproxy@sha256:50a9412d16b422a840f2b724658bb62321b4417c5331b4c0b4b98ccba537e255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22563702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:664e7a8929944cabc5b50c43fa48421a611a8d3d8d31ef6e5dcc8f1dc9e07c24`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 04:14:17 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 10 Dec 2026 04:14:17 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 10 Dec 2026 04:52:17 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 10 Dec 2026 04:52:17 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 10 Dec 2026 04:52:17 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 10 Dec 2026 04:52:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 10 Dec 2026 04:52:17 GMT
STOPSIGNAL SIGUSR1
# Thu, 10 Dec 2026 04:52:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 04:52:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 04:52:17 GMT
USER haproxy
# Thu, 10 Dec 2026 04:52:18 GMT
WORKDIR /var/lib/haproxy
# Thu, 10 Dec 2026 04:52:18 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba65413af477f15ba24ab852e62856a3ebb43636809520bb58457596973d7dde`  
		Last Modified: Thu, 10 Dec 2026 04:33:33 GMT  
		Size: 807.1 KB (807052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5ffab5a75ae490fddac66fd0910c8919ceba2447122a2688a6bf5708e61ca72`  
		Last Modified: Thu, 10 Dec 2026 04:33:32 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffaca6b5e849f942274a9eae3e25bbae3386b32c483d076eae9b685a87318baf`  
		Last Modified: Thu, 10 Dec 2026 04:53:08 GMT  
		Size: 18.2 MB (18159209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd9fb5e075a39844a912ddd664f7c1f1b9c0650d80278d151c1eaedeb8c4c398`  
		Last Modified: Thu, 10 Dec 2026 04:53:05 GMT  
		Size: 451.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:7fc7d9705e921665b52f485605438f096cd869776b69b22377b85666c07b5894
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:746287cbab36c2ee846c53bb9eb8b28cdf272c88f2c273929b12af91e1daeb60`

```dockerfile
```

-	Layers:
	-	`sha256:7e2c759c68f9e6dd130de3330fc3447d37e8d26b1294af249a9e9383aacbe51a`  
		Last Modified: Thu, 10 Dec 2026 04:53:05 GMT  
		Size: 207.9 KB (207935 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e95938a6759e7961b55060fa37cb5ddd12a27ccec1dc9389402e98bd37746595`  
		Last Modified: Thu, 10 Dec 2026 04:53:05 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; s390x

```console
$ docker pull haproxy@sha256:47269ff7dc3e0272bd0ed4fe3b09702e283b8ea2e817f90d1f4c3c9422c6543b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21882137 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf7fb6b090bc89047a9ab526a6e7ade6cc38ed069e63ab451dd9fe816c0b8225`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:57:13 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:57:13 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:59:09 GMT
ENV HAPROXY_VERSION=3.5.0
# Tue, 08 Dec 2026 01:59:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Tue, 08 Dec 2026 01:59:09 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Tue, 08 Dec 2026 01:59:09 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:59:09 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:59:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:59:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:59:10 GMT
USER haproxy
# Tue, 08 Dec 2026 01:59:11 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:59:11 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5226a87bdb2753ee202841b22e9d9def97979131380dd427cebcea21e1203fc1`  
		Last Modified: Tue, 08 Dec 2026 01:59:38 GMT  
		Size: 850.9 KB (850924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5aece638e12af780640ae895805060e82027f0855fba13f68bc0189cec7956`  
		Last Modified: Tue, 08 Dec 2026 01:59:38 GMT  
		Size: 973.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32092da43c27dc8d771564e26c496c169498c6acb576ebdbc7518abcf38aeaef`  
		Last Modified: Tue, 08 Dec 2026 01:59:39 GMT  
		Size: 17.3 MB (17300354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80d3d453b445c9a7977c6b5ca47ef9feee92640ce2d1b767db26c196bf838ab4`  
		Last Modified: Tue, 08 Dec 2026 01:59:38 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:46c612a597ea09ca466c82c4793c36511b67c86b459db1bc5c291268915ae3f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.1 KB (229062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7bb121ad13666972b2a7479eaa12ab983dbcdaf6e7e5eabe3746c653bba00abf`

```dockerfile
```

-	Layers:
	-	`sha256:39bf7d7dfd6d8807622c9771f34d4ae5bf67f0c705921cfb6022c8ae99127389`  
		Last Modified: Tue, 08 Dec 2026 01:59:38 GMT  
		Size: 207.9 KB (207893 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a8235631a2a82216c314fe2a65888533e28fa0167c193e04c8b2bb7b6737a1b`  
		Last Modified: Tue, 08 Dec 2026 01:59:38 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json
