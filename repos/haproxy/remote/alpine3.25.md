## `haproxy:alpine3.25`

```console
$ docker pull haproxy@sha256:6da713708dd6cde9bfd7c57ea21fe76296063ba0d6531681819dad44475ac838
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
$ docker pull haproxy@sha256:1253f57a8830f20730a6619dc0db0d4209ee178b8dc36c13895b5a3b7869350a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21490416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:165eb301fe63727d200266803040ba524bb98cdc5fe63b73e0dff8efa5b4f449`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:19 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 22:02:19 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 22:03:07 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 22:03:07 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 22:03:07 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 22:03:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:03:07 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:03:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:03:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:07 GMT
USER haproxy
# Mon, 28 Dec 2026 22:03:07 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:03:07 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7eb1399a345d1493b3c17da13f68766c2c4005880bccdc577fa44589c20b9a3d`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 787.8 KB (787840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2d59075273a5ab184566a09de82291a530c1607e76b453e41d58312b407bdd5`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb32ec5ff7b7191c3d28032981068882f7d0ab15d01f1c79e5fedd487cb323b9`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 16.8 MB (16827312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66add429263e63f4eee92f9b46da8202b6560306f77a0d062342239bd5e4b371`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:a5a7f323902748d85a606cb8a27c501e63473ca7d99bef04feb5e4aeb1fe764d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (240996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e80610d9d2f5e21c3a252d906532c8b1cceee2d3c6f769cf2e842c02f6c5617c`

```dockerfile
```

-	Layers:
	-	`sha256:0981adcd1ae8394b20aaa768235b5b8df476339facbe2ec70802c4ad13b343a8`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 219.8 KB (219827 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e81abd03a2967d58f761f54c84ad4841bb7fe83c0476624c6de3c1e60523956`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:167c2fa30e2fccec59ec9f5894f3d8b2585bab960215267a5c0a67411a432511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21449346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f005cba4ced864262b11e6273853fef2a68edba104f2167604706569ba5d6fbf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:56:28 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:56:28 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:20 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:20 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:20 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:20 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:20 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:20 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:20 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98978bddf1a574f215734de88db5da69202518f847ede5975efd231ec0900934`  
		Last Modified: Mon, 28 Dec 2026 21:57:25 GMT  
		Size: 779.9 KB (779902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ccd1a52efb4ca02d38fbb485ee5446bf897872a4580f480829486d8afe23839`  
		Last Modified: Mon, 28 Dec 2026 21:57:25 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9caffc46430d9e5d39fdaf5ce3eca1c3687c974dc66662ca37b58c6e2d6d34ab`  
		Last Modified: Mon, 28 Dec 2026 21:57:26 GMT  
		Size: 17.1 MB (17088567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:273af4804a11d14978b42821caef7cf4ea50e6d0c8c6a5c92ab82eed70f650f6`  
		Last Modified: Mon, 28 Dec 2026 21:57:25 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:fa9cdf9b291eb1ca5ad6dea560e5b86321ee8770c2a41415e304a7e42f6d4001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6dc20b9eeb1d0691ed9f0b0a1b35e2f4a5e596c04e7bd6fa3613fb00b19d840`

```dockerfile
```

-	Layers:
	-	`sha256:b58226a91790ee76ae0cd9e384492ec8c4c7b1866ac55f2835498ff9682416da`  
		Last Modified: Mon, 28 Dec 2026 21:57:25 GMT  
		Size: 21.1 KB (21076 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:37e640936128fb0ae15920257e0a178795503af77278dc51f97714fd2fbe9750
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 MB (20981954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5a8dc8f240f70b8ce709b1a726e2c9e4009f42ac5e5c47b138c7a78b78e4aa9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:56:31 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:56:31 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:22 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:22 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:22 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:22 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:22 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:23 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:23 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69023e1931d606735c5568304e35e8ab858547d2042ca31754159f4ccd7b96ee`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 734.0 KB (734037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6adbe7c7a5e5cda634174e956d4c05d5c0bfe6afd2c85d43c21e9de6cf38dc9`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e383c99842edd21092b27968b1bff33a6f33629ff1169cad66c1e32682e36683`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 17.0 MB (16959945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0007dd93b663af0f418a50796add1a742d1a4f2f78fad368a7dee9bdf6980d3`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:0ba25e3140bbe4d3ab17d5c2cba35abe541544f6f2d0345ada942dcbce840e2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2134f6e9bb8294326daa548cc2965a2e56fd6447dcc3d4fbaabaa85c91ab818d`

```dockerfile
```

-	Layers:
	-	`sha256:303c37c5e7a181640e0688c827a53eb39dadbc1a147441945f4d5575f4e36267`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 219.2 KB (219200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7da0a9fc05da275c8f3a251f7cdd7f2165724f363d029b306c20730061160b51`  
		Last Modified: Mon, 28 Dec 2026 21:57:29 GMT  
		Size: 21.3 KB (21290 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:6405f0cae069167050c4f442fcff6bf3ea68443ea557d59b01cacdfb32d858aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21611125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd217f99716c8811b8cd9737e04eb83d02b362ec62d6aaf28ac31739c1614777`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:59:01 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:59:01 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:59:45 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:59:45 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:59:45 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:59:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:59:45 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:59:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:59:45 GMT
USER haproxy
# Mon, 28 Dec 2026 21:59:45 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:59:45 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:424f956ac8467e2835a3ac0373af7d917c438a47b94ef12f696ef54928628aaa`  
		Last Modified: Mon, 28 Dec 2026 21:59:51 GMT  
		Size: 801.1 KB (801073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5da94b1579952193379e3d41125dfcb259acbe59ca56c6e374c5de0468af260`  
		Last Modified: Mon, 28 Dec 2026 21:59:51 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cc46ab4d3ec382dbbdd707d31892842a7ef70c1dda9bcd4eff57a270e84ee51`  
		Last Modified: Mon, 28 Dec 2026 21:59:52 GMT  
		Size: 16.6 MB (16599397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec88ca76602db59bd48297262173709196be07293791bc736a239d786b08e5e`  
		Last Modified: Mon, 28 Dec 2026 21:59:51 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:8fa83a3d80fdd0aeba59e512278f5a4b6ecd6b32cd37f95f5b0a70b242216a9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.6 KB (240612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54a70161d17c9506de241e42b1672235d7fedc174548dac0e68902acbae7cd3e`

```dockerfile
```

-	Layers:
	-	`sha256:ded2fee67eca70cfec29ecdc9658ad48ef0cc3f8aaf37e95b9bf0c2c9eb11e45`  
		Last Modified: Mon, 28 Dec 2026 21:59:51 GMT  
		Size: 219.3 KB (219286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:008acb8b1168d54bd08a0915f2ad994cf203a9d799c92072854c9a1fff591081`  
		Last Modified: Mon, 28 Dec 2026 21:59:51 GMT  
		Size: 21.3 KB (21326 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:5827dd594bafd977eceaf959cf75e269c9700d0896c818941fdace6915ab8c10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 MB (21092163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b39517fc8c427f8ebfe242afaec27781458cbe913cf719d46304fe7a1fbc7728`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:56:41 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:56:41 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:37 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:57:37 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:57:37 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:57:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:37 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:37 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:37 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:37 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88169cf30d40760b7363fbc43e9958eadb285c542018edbdf67ef753f2c340bb`  
		Last Modified: Mon, 28 Dec 2026 21:57:43 GMT  
		Size: 792.7 KB (792677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a29d34bdb94444bfcc4df8d447e182832a88e8b8e0379068f83b4c330683f8f`  
		Last Modified: Mon, 28 Dec 2026 21:57:43 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31c5aeafba5171bb305b9b9d9a11fa791cb72fa7444c43917952dc4dacd3d286`  
		Last Modified: Mon, 28 Dec 2026 21:57:44 GMT  
		Size: 16.6 MB (16601813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1930b45df3833896bbca81fa08feb08ad2eb7fbb209c99d86b8b2321a7bcb07d`  
		Last Modified: Mon, 28 Dec 2026 21:57:43 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:cbab9284dce36ef0c22a4de2380ee0a9f7dcbd638b9ba2715cfd9d5bb05ada20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.8 KB (240828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59f9d0479b14c32ec11d35ceb013258fcec7cd59012db1591e845c05c4c1d02c`

```dockerfile
```

-	Layers:
	-	`sha256:9106c258d7689673ce32ee336494b32368309c3b1798cda6a9ac3ba432981d01`  
		Last Modified: Mon, 28 Dec 2026 21:57:43 GMT  
		Size: 219.7 KB (219705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13dd8d376fe8ce48630835885748d508af8df2615a5126767f1694ab2c857bd4`  
		Last Modified: Mon, 28 Dec 2026 21:57:43 GMT  
		Size: 21.1 KB (21123 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:e7c06641342912a751fbcbf3296c9876a7a6bfe191f34232b84a3a93ed349430
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.4 MB (22432655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:945eac94a7a3c68dcb6d15da6f1fe50e7382e12064e4fba7682cf720e79931c4`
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
# Mon, 28 Dec 2026 22:06:42 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 22:06:42 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 22:06:42 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 22:06:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:06:42 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:06:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:06:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:06:43 GMT
USER haproxy
# Mon, 28 Dec 2026 22:06:44 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:06:44 GMT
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
	-	`sha256:b762b717b015da6917dc4e4f8f092ba3d58fdcb2c1dac33966e89375e7da5cd9`  
		Last Modified: Mon, 28 Dec 2026 22:06:56 GMT  
		Size: 17.8 MB (17769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df105db0e138693d7030ce528ed8d3a9d7dea178e02b4dda165e8f56fb72d44d`  
		Last Modified: Mon, 28 Dec 2026 22:06:56 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:f51cf077019a4fec5b3f03f99b325fccb33bad26eee3074e93657aa46a62d875
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52c6e4113fdaa53cc1078ec009d18b6dec249dc8f52560a025e42a0600ad8b00`

```dockerfile
```

-	Layers:
	-	`sha256:9ff4c0753d374eb750aa63ead1c0d4838c5b95e1028be1cbda0c7642ecb0649c`  
		Last Modified: Mon, 28 Dec 2026 22:06:56 GMT  
		Size: 219.3 KB (219251 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:962ad0b9f616079788a54327167b7cd567348a1eccc7a1f81491781357672732`  
		Last Modified: Mon, 28 Dec 2026 22:06:56 GMT  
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
$ docker pull haproxy@sha256:375162088ffc215af1f44bcfc0902336c1302930b7a719507dca72fdc7c76ea4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21925208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d76279b5c96c7ea2b9e36130f332492d3d8ee0e4af88a684586da66621386735`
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
# Mon, 28 Dec 2026 21:56:05 GMT
ENV HAPROXY_VERSION=3.5.2
# Mon, 28 Dec 2026 21:56:05 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.2.tar.gz
# Mon, 28 Dec 2026 21:56:05 GMT
ENV HAPROXY_SHA256=c20a9f99784f39ca0f198df0220db84ce6be2c80bed7d4cd17c5401c8992b9ea
# Mon, 28 Dec 2026 21:56:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:56:05 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:56:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:56:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:56:05 GMT
USER haproxy
# Mon, 28 Dec 2026 21:56:05 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:56:05 GMT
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
	-	`sha256:1629b1efaf4f93df730f55269b50ffbaeb3df4afb770fe06838a4abc30129f8b`  
		Last Modified: Mon, 28 Dec 2026 21:56:15 GMT  
		Size: 17.3 MB (17339816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac049913b9d430cb6074843513115dacc35741d7543d467bde5e76cc23b6b764`  
		Last Modified: Mon, 28 Dec 2026 21:56:15 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:392479ab4527e7e79bbfe31ed3043ff76be9f39e988508330f7f3907a693d8e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.3 KB (240316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:847d8a1100ec6856d51a47f8936e438c0ee9f4cade465c287c762150fd9c9401`

```dockerfile
```

-	Layers:
	-	`sha256:354f8b3a5ad5d81d5a6d20166c8848d4522f9b89fa3749b64cf045a181c37736`  
		Last Modified: Mon, 28 Dec 2026 21:56:15 GMT  
		Size: 219.1 KB (219147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3f857351792f9cea17bdfc30891318a0f0728d7a3ce0fa41373f15fb0bb730a`  
		Last Modified: Mon, 28 Dec 2026 21:56:15 GMT  
		Size: 21.2 KB (21169 bytes)  
		MIME: application/vnd.in-toto+json
