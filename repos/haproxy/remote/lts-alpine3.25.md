## `haproxy:lts-alpine3.25`

```console
$ docker pull haproxy@sha256:a5133f3b28da78d45e08efb86ab5d44866ee53138d0faf54aa7ddf1f0f590913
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

### `haproxy:lts-alpine3.25` - linux; amd64

```console
$ docker pull haproxy@sha256:2b0b0424b0226d22442a6824bffb5784f26798a9f4671b59b149276e2e007686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20636053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3565491278aae30003957ee76826887a192b7f5958a1b5ec213e6dc7efcf2435`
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
# Mon, 28 Dec 2026 22:03:56 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 22:03:56 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 22:03:56 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 22:03:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:03:56 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:03:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:03:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:56 GMT
USER haproxy
# Mon, 28 Dec 2026 22:03:56 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:03:56 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d99c7f832535ca7eea8b3dc69a6dfa5e270029952880bcef2038b58f6246bc0`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 787.8 KB (787844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2d59075273a5ab184566a09de82291a530c1607e76b453e41d58312b407bdd5`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29dd9d2acc243fcd54e8f4cf27605316b4946019834254444d84eea2b4649b98`  
		Last Modified: Mon, 28 Dec 2026 22:04:02 GMT  
		Size: 16.0 MB (15972944 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe9490711f38617c7c4757651a3388cd4ef25bd2a60684de07525bc9984a3890`  
		Last Modified: Mon, 28 Dec 2026 22:04:02 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:83994aa2474f94194938f1acddb099e1c8bf820c17fdb1b9a51143e86dfc1f4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (241043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00da1b75538ee1db76e6d4a1f1fa5bf163d8f2b3e7bbaa4d811884b6f5529737`

```dockerfile
```

-	Layers:
	-	`sha256:6fa6a10e689479ff4588d600c6edf65cf793ee0b3b2f9a315bee6417556e10c3`  
		Last Modified: Mon, 28 Dec 2026 22:04:02 GMT  
		Size: 219.8 KB (219849 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57af27dc2b8d7b76c7dfd159882936f37c45ec7224168a44b174977c1ab863df`  
		Last Modified: Mon, 28 Dec 2026 22:04:02 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:16ce6160786d28706b94ea14817baa55d13f64240753d57a68bdd1cb9d30afc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20592267 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25933f920ebb90b01d90f6d2a0c2b0fd72f2d4412ae5cd3b023f7ec38c331e1c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:57:33 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:57:33 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:58:21 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:58:21 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:58:21 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:58:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:58:21 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:58:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:58:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:58:21 GMT
USER haproxy
# Mon, 28 Dec 2026 21:58:21 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:58:21 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccdcc468be1fd1d0c7c236376a0b92bfd9a1623c7b1f89c550ab7294e5175c7a`  
		Last Modified: Mon, 28 Dec 2026 21:58:27 GMT  
		Size: 779.9 KB (779885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2c081c0547272ebb9f91cd083fb32f895ca824cbb8c6a47a263e2bca400efc4`  
		Last Modified: Mon, 28 Dec 2026 21:58:26 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7972b46d7583addf1deb606cb9c732cfa62e11928ae1d9a0b1b5eb6553e07b83`  
		Last Modified: Mon, 28 Dec 2026 21:58:27 GMT  
		Size: 16.2 MB (16231504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f71080efc41d56bd40a376dc4afec17f2421b4b74a2bde36577624c7a98f1e5`  
		Last Modified: Mon, 28 Dec 2026 21:58:27 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:b05c44c305e11c996b246abae95b8a61077272fc3f85055ac76099b43b5319f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:071b8f78105d3ddd610909521bf4cb0a7b942be5fa790f33218267c15159832b`

```dockerfile
```

-	Layers:
	-	`sha256:2d7350805b331a1697fa254bd8114d6a3df0a314075a3a68224c34fa15a8c9f9`  
		Last Modified: Mon, 28 Dec 2026 21:58:27 GMT  
		Size: 21.1 KB (21102 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:61d29ed58d036f0e1f36f9a97bc2f6a5c22c58c5566fb9d360dc0314ef9c4fdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 MB (20083265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d1747e48ee1c4f70777ca4408f4a5e0e97afbe6a64b2bba86f6ee791260eaf9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:57:41 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:57:41 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:58:31 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:58:31 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:58:31 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:58:31 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:58:31 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:58:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:58:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:58:31 GMT
USER haproxy
# Mon, 28 Dec 2026 21:58:31 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:58:31 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39fd9d7cccdee3623aa820d4aa95c1326c38eab9d7a304229562c96f1f014d8`  
		Last Modified: Mon, 28 Dec 2026 21:58:37 GMT  
		Size: 734.0 KB (734021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1146ad2c5727dea5e128b3ad31df543502d28ec2eca1895cc9d1c60b58257653`  
		Last Modified: Mon, 28 Dec 2026 21:58:37 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c59fe655220da5e6ce621b8806cba30d24208269665a5313c41886811235cc9`  
		Last Modified: Mon, 28 Dec 2026 21:58:38 GMT  
		Size: 16.1 MB (16061272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9bb4ce8890859c9625831a0860e2fca18157a5436f89b578c95851551917b69`  
		Last Modified: Mon, 28 Dec 2026 21:58:37 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:9fdb36e5949c4ec88bdf95831a3b271642f0866c83dbd98c756e6399c512c57a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a42a4a9e0e3d8c680842f28f2f334e7f05deeb2aad47fa7388717f953493ca75`

```dockerfile
```

-	Layers:
	-	`sha256:fafa6bbf734463d39138383eb55ba8fb4363700ad37ed18c5dc3d3c1c28e0a59`  
		Last Modified: Mon, 28 Dec 2026 21:58:37 GMT  
		Size: 219.2 KB (219222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a4357646ff1eda3996c6ec81c26e60bcda51cd86a138273713cf4992a0aa294`  
		Last Modified: Mon, 28 Dec 2026 21:58:37 GMT  
		Size: 21.3 KB (21317 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:c3f3ce9c809aeb0f37287623ee06dd5910a6ecdb829415a8a449dbbf8ff4a2de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20734066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:261aff0deb23862be179bf3e9a2710aa63da4e2db629584137986864ac3f088e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:59:08 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:59:08 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:59:50 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:59:50 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:59:50 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:59:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:59:50 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:59:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:59:50 GMT
USER haproxy
# Mon, 28 Dec 2026 21:59:51 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:59:51 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f60449087b0b8d281bcda62d4aea0611b293d3545c9b834b70a66f92e408dc38`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 801.1 KB (801073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ece82e9d8d7cc0999f38801bdab8d173e287fe2587b87c6e54fd98a2e58d9f19`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1a24fd55c0b6825e8a190d19ab486520dbd824335c0ae17152b90901e5bef4f`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 15.7 MB (15722337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:184abaad21dc89df682c4739677c8dd7a48dd76c428ea725019629e0d4887089`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:5e2dcf52df5e3fcb581ac9e821fb8759904deccfdaace35d2bfffdb35adc0bac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 KB (240661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb30fcaf252cf35bc6accd405d5256d7b5cd7823fffe8da069065bd542cc5833`

```dockerfile
```

-	Layers:
	-	`sha256:2ba50fd63970407028e3a8df1eebeeb9203eb16a35721275767fddd2cbaa7f8f`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 219.3 KB (219308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8646b3a15ca95e245b60af42d120d0938481160c7368a775499333c93ac21276`  
		Last Modified: Mon, 28 Dec 2026 21:59:57 GMT  
		Size: 21.4 KB (21353 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:ef0f37823515dab9bb9cd0bf9149b6678480e61db7068d09c6154ad6966be81b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20242817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1f9acc2bc6bfed160b2975dbfd717280f734ddf9d1f0ba7b8e97e37b5859e55`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 21:56:56 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 28 Dec 2026 21:56:56 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:50 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:50 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:50 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:50 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:50 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:50 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:50 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a5c92d9e84bf8ccaf15c9f6a62699a8c4f69c13fdc0a5ecddc93302f6b192c`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 792.7 KB (792668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07c966dde19a4d7cd60dd2053598f97ec8abb1955a21b844f609489865650003`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d87dc472eb6584dedb139fffff43f7bee6e52320df8a8fcd0bd8b7d9c1e287`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 15.8 MB (15752478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e92244eb834d65b09bd930487262befca896fe0d3484ee970c670840d270b22`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:5aada409508a70037802c326fa8b5daa417e3a102144604c08d92f0469d24d71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 KB (240876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7ca8f6ea978d1d099608b44e4d4594cc795c5b42af46bd6edb8f7c7098af908`

```dockerfile
```

-	Layers:
	-	`sha256:204f71794e1473dfa74e5f809c80500927dc842488a0b3a98b43791102e7f440`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 219.7 KB (219727 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02effa7568785c5ef4717ada8aa617a766ab5ddb7bbf86152cef69d6f26150f3`  
		Last Modified: Mon, 28 Dec 2026 21:57:57 GMT  
		Size: 21.1 KB (21149 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:c9b4908f2b76e6f46b54d054e80928e0f3c90e3e91cb6fe2b6ea498526e4f9e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21478995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:308d93d4e363ef62bc3c661c8a060aaf933b495f80f47e0381d43bc837ef6170`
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
# Mon, 28 Dec 2026 22:08:09 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 22:08:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 22:08:09 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 22:08:09 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:08:09 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:08:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:08:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:08:10 GMT
USER haproxy
# Mon, 28 Dec 2026 22:08:10 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:08:10 GMT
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
	-	`sha256:11987c2851c141a1b8dc61f66ea4827cb7a8bddba2d16510d82b59a17221b015`  
		Last Modified: Mon, 28 Dec 2026 22:08:23 GMT  
		Size: 16.8 MB (16816000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be7be6728d8c27e6d8efab78fc2cb089c06069b84975a1ee7e5b976551465d17`  
		Last Modified: Mon, 28 Dec 2026 22:08:23 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:c193d76ca7880a87fdd804444c08ded7b1356f55d07947b8dfc489e8816bb16f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eea22168af3b49dd01caf8c1c4be027b353c603b324109aa8336051dc7a4dceb`

```dockerfile
```

-	Layers:
	-	`sha256:c1294c92c4fe2f5fe60ad9fa48a5c1d5659b370e2d2c7812ff20841edbc51222`  
		Last Modified: Mon, 28 Dec 2026 22:08:23 GMT  
		Size: 219.3 KB (219273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a94dc46f4126202547a378f455c3ace7b8ee0bf75eb1505a9812acd99452d691`  
		Last Modified: Mon, 28 Dec 2026 22:08:23 GMT  
		Size: 21.3 KB (21254 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; riscv64

```console
$ docker pull haproxy@sha256:f1939ce8f48fb4240b9389d3e0b32cae947c6908e536d9fc2205c1dfe801c623
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21609369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5801c28a300c1e0a964d640f83f7f1cfa71df1f7c9992442b3e4ac1acd5f86e5`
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
# Sun, 20 Dec 2026 20:11:15 GMT
ENV HAPROXY_VERSION=3.4.10
# Sun, 20 Dec 2026 20:11:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sun, 20 Dec 2026 20:11:15 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sun, 20 Dec 2026 20:11:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Sun, 20 Dec 2026 20:11:15 GMT
STOPSIGNAL SIGUSR1
# Sun, 20 Dec 2026 20:11:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sun, 20 Dec 2026 20:11:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sun, 20 Dec 2026 20:11:15 GMT
USER haproxy
# Sun, 20 Dec 2026 20:11:15 GMT
WORKDIR /var/lib/haproxy
# Sun, 20 Dec 2026 20:11:15 GMT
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
	-	`sha256:feed72bc3ab025d5f5e73b886698f36ac68f71d72894e8a97a0ca35fcf092037`  
		Last Modified: Sun, 20 Dec 2026 20:12:07 GMT  
		Size: 17.2 MB (17201611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87c62d9568e87f29a404aaaf05642f8744fa909f429105df02375d19f1ae7a6e`  
		Last Modified: Sun, 20 Dec 2026 20:12:04 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:e4fa340a1b1480685eec6adfa91ece8f3b6418ef89ec712e7841cfa3064f3113
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aac6c6dbb1ea3b22daf8351d91711a5874fdae102a42946815163e26e883d0a1`

```dockerfile
```

-	Layers:
	-	`sha256:27e40e188edfeba247bc4041ddb8fd911b0e4fcb3005f72a2c3481831e873c56`  
		Last Modified: Sun, 20 Dec 2026 20:12:04 GMT  
		Size: 219.3 KB (219269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a191f63cbdf647a411d129b13f636c33c83f05f48e6cfb44512ea473f61a6a3d`  
		Last Modified: Sun, 20 Dec 2026 20:12:04 GMT  
		Size: 21.3 KB (21255 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; s390x

```console
$ docker pull haproxy@sha256:da2814e7c2bbce50c32760d4a1d020aececcef75f366decd6cd4678eccfaebbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 MB (20995163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1f12032b0f823373b7c7ee4135f233680564cb49f61ab657e27fe87df8ea100`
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
# Mon, 28 Dec 2026 21:57:48 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:48 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:48 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:48 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:48 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:48 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:48 GMT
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
	-	`sha256:cf553973f782d149c32ff76f5cde4c570a4035a0459adff0000ea01d16326244`  
		Last Modified: Mon, 28 Dec 2026 21:57:58 GMT  
		Size: 16.4 MB (16409771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:654a8fad4d0e50fff62e273392e0d1ba485f4d917fe189d9ad2ccf777ac699a8`  
		Last Modified: Mon, 28 Dec 2026 21:57:58 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:c9bceb10495103e5309bf0562a9e7613d4afb8e0d0d8208fe24385aea01be55a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.4 KB (240364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8161b51ac3dcbadde332c17c2c1a1baf2e30253c9ee13dba413be40e9e8ba56`

```dockerfile
```

-	Layers:
	-	`sha256:6ad09c49929ce79819db49321a8256f36f09e653eb6fe7c72acc760ca8289f18`  
		Last Modified: Mon, 28 Dec 2026 21:57:58 GMT  
		Size: 219.2 KB (219169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb749df563bd298288b2204ed89633cea7f93279d3cf6c1aa8aecc94be45aaeb`  
		Last Modified: Mon, 28 Dec 2026 21:57:58 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.in-toto+json
