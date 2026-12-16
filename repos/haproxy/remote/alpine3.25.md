## `haproxy:alpine3.25`

```console
$ docker pull haproxy@sha256:2a67d86ce73536e5ff9dce6aca0c3fedfc16317d6925ea0ac20e368186074c48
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
$ docker pull haproxy@sha256:924346eaa5d4efeeb927c4f8f5061d806c1d63f9292e5d3a2d26aeb1362e1713
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21457455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2b9203f0ff096bb4570ae35b950ee52c8f37a846f8e6a6552fd774b77a4896b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:05 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:13:05 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:13:49 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 02:13:49 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 02:13:49 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 02:13:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:13:49 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:13:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:13:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:13:49 GMT
USER haproxy
# Wed, 16 Dec 2026 02:13:49 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:13:49 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f43e6e049c2437b873c6a95c527bad149887e35400231a2842b32db5f7a604e`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
		Size: 787.8 KB (787849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90d8765a02da002e8f45aa389253fc044c95f4fa59c53f9486b9c9ba5990cb3c`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a922a72bf2d88d8a307b13e483c330a49a73aaae8085e05a7bbaab982b61ca4`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
		Size: 16.8 MB (16794340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:910295d433050ff290b1085be2ccc6d4c0fb9dd0aac9a089fbb789735aa6ab29`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:5dcce1fe85321b42be25cfdeaf4b18210d5a908daf680dcff4a89f9a71949aa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (240996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89edbba25a01ced12008f97b15c9f92f1e67f0cd52406414bea6db20407783d7`

```dockerfile
```

-	Layers:
	-	`sha256:b893a57d9053436d72179ff490b7c5b794a718c010c5e5d39baec8456813c54a`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
		Size: 219.8 KB (219827 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1fa3eb6264bc04d8396e7ccfc247e04972f0e4f9a25defa3e4a524075206b331`  
		Last Modified: Wed, 16 Dec 2026 02:13:55 GMT  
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
$ docker pull haproxy@sha256:659da3b82595777e93120e270518bc128daca5844dd31401278e481a9e394511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21572859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c918cf5ffceb045541ad1a29d55e778445ebfa5cae5cd8f70c973689af57db2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:11:50 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:11:50 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:12:34 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 02:12:34 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 02:12:34 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 02:12:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:12:34 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:12:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:34 GMT
USER haproxy
# Wed, 16 Dec 2026 02:12:34 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:12:34 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a63b7ef767c42fa76a9cb1c8569cb878083a0f6a2f67f2cf21f9e18b5cd1bfc`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 801.1 KB (801064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13d990da4ed77094991e4aededa5a37d456a0596b24c7139cb2c6038b9d81bfc`  
		Last Modified: Wed, 16 Dec 2026 02:12:40 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a0f9cfac25c354e701e384f7c43072461af53568e631a04a3c2d7f5de257b9`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 16.6 MB (16561136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d15b156acc12f63c94ea2558fcc545a08db15d57da1f56e3909019f3ff812a18`  
		Last Modified: Wed, 16 Dec 2026 02:12:41 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:bb6135fb7d95cb8f41d93bed314a508afe2028c4e078d539b6fadac093b51112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.6 KB (240613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79c50cf4250ebf043da98825baf7e96a4937bb8910c3227c38bbdd0e6c2647ef`

```dockerfile
```

-	Layers:
	-	`sha256:70b950b1c62e9caae685f089e396cf43fadb6ee068507af38047d0d07b6e6d3c`  
		Last Modified: Wed, 16 Dec 2026 02:12:40 GMT  
		Size: 219.3 KB (219286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b96f5d2f54372238d8e4704ccd36b14e714ebae0c9107dd5d9473657a3d82479`  
		Last Modified: Wed, 16 Dec 2026 02:12:40 GMT  
		Size: 21.3 KB (21327 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:8b9c63197cf306b6941382c4067ac29686130e1edc858f4ba8337e09d11c5189
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 MB (21052513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:043822ceefc33beafc8b042a36bd87e5e91070d3dadd43395f821f78cacd9382`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:15:47 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 01:15:47 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 01:16:38 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 01:16:38 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 01:16:38 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 01:16:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 01:16:38 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 01:16:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:16:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:16:38 GMT
USER haproxy
# Wed, 16 Dec 2026 01:16:38 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 01:16:38 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad85608e1c9aeb423cdad5dffe516f2e8efc0865aec0d362caf302d096a3da33`  
		Last Modified: Wed, 16 Dec 2026 01:16:44 GMT  
		Size: 792.7 KB (792660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18794dc9eb5236f16e0c82dd5e082b08c1d4122904e69eb46f11069b0b3043d`  
		Last Modified: Wed, 16 Dec 2026 01:16:44 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83f08032538bbd3bd149a794ddc464b3f6e9fd71c3deb17a2a6fa5aa90a385fd`  
		Last Modified: Wed, 16 Dec 2026 01:16:45 GMT  
		Size: 16.6 MB (16562182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ed8ff72b295a2374f542c3cb3d59f35aec93fb1f8169f8dc4fd5954e55b61d1`  
		Last Modified: Wed, 16 Dec 2026 01:16:44 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:2973955e93b471a8ac7bd580b0623afc3bc8ea77527ad61f97a0c563d2ef1b79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.8 KB (240827 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:044864f6db9677dfad83d2efec2272ce2dc06bf0ec56d583d761c039e304bb10`

```dockerfile
```

-	Layers:
	-	`sha256:a2c38873a2179027a0ce87851435d59029565d2ffd4e7ceeee650b0fc6d0a7e6`  
		Last Modified: Wed, 16 Dec 2026 01:16:44 GMT  
		Size: 219.7 KB (219705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09b68310fea59f4107d42c28305e6a68478b1215d8a19c9ba47dee24a55a821d`  
		Last Modified: Wed, 16 Dec 2026 01:16:44 GMT  
		Size: 21.1 KB (21122 bytes)  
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
$ docker pull haproxy@sha256:c99487cdd18e35047da5a3488bf27ebc1ba34353f31b5d1ef620ddac8b8904de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21885723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84f0afaddfef62d79a1fba53b2fb3b049806a9e52814ec64d58605f92797eaa6`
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
# Wed, 16 Dec 2026 03:21:15 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 03:21:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 03:21:15 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 03:21:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 03:21:15 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 03:21:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:21:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:21:15 GMT
USER haproxy
# Wed, 16 Dec 2026 03:21:15 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 03:21:15 GMT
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
	-	`sha256:ec3700b99bd27b79401f86a809c2e3c55d141210474a3937a6e57e3bdf1b799b`  
		Last Modified: Wed, 16 Dec 2026 03:21:27 GMT  
		Size: 17.3 MB (17300326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b04102720b05d2583fa861d57148b0db20b134a3e14dd0b3b31d9b23f02f1b63`  
		Last Modified: Wed, 16 Dec 2026 03:21:26 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:f8b1dbb1cfb4426ccc833bfc28301345df6fde4a167507cd3a0a28cd8fb494a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.3 KB (240316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e5ca0afd026cf537fbc8a5be4c20e3d4d08fe18986b6ba5ee13fb7261f32fa5`

```dockerfile
```

-	Layers:
	-	`sha256:47ae086e5591d7c3af2d55c5ea4e83ad10843a0468b73a6029bcf5d43abf8bc4`  
		Last Modified: Wed, 16 Dec 2026 03:21:26 GMT  
		Size: 219.1 KB (219147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43f64bee35729e9e770199f55926cfaf601ca40c8a466a598a3e3c04d0bc3c23`  
		Last Modified: Wed, 16 Dec 2026 03:21:26 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json
