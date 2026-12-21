## `haproxy:lts-alpine3.25`

```console
$ docker pull haproxy@sha256:eb760ad68bff4bef110822057c299adf13919dcf21bcd4883e16516e8c7f9388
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
$ docker pull haproxy@sha256:94fbbf729827d25c58a88939fdf2175a8ec9d856c28b6c62c4fd80d79d6cec53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20621743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d001c8044425838ca0db51566000f2bc480d5a981fa9a88c1dbe38005e44060`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:41:53 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:41:53 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:42:35 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:42:35 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:42:35 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:42:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:42:35 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:42:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:42:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:42:35 GMT
USER haproxy
# Fri, 18 Dec 2026 21:42:35 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:42:35 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72a9c6eb6a86951574ea4d3fcc53f0c192d58bb85f9b03bed288635d116a0bd2`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 787.9 KB (787853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0a399dc5dc20f4b93afd532d135e3e963a25ba770bb013568bdca9c2673b6a0`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 974.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d619f971df4dad6f99c06f4f5b6bcf7f5e97ae7c866a4995458407e308fb7f6a`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 16.0 MB (15958625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03480e15eb522dbc5d2f2e281c5c71e357e4a8b1c8c1cb820c1d453c2d26e3c2`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:bab2b50b0e47fe09ca8525ce3b53d67b99f819ac29749cd49aa3800ebe4e37e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (241043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d74a6c55ca390673874a80830957fabc8f0757fd3c3cf16ead033f9bb3f09b4d`

```dockerfile
```

-	Layers:
	-	`sha256:bb76e127fedafe6d30d701896eff9985669245d6b610463426f4bdaa9ea4fc1c`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 219.8 KB (219849 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a4d58b34e38444981693e9083d3a3b4b10152ffa2406299468fb6e7c2a0d0f2`  
		Last Modified: Fri, 18 Dec 2026 21:42:42 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:b75625427e57187ad364b6035c2f7ef369564b73fadd901558ec210c184a2cb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20577013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f83c6de11b58e9b8200c1429e6e74660b2831228c59ea792060ca61432421a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:34:49 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:34:49 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:35:39 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:35:39 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:35:39 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:35:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:35:39 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:35:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:35:39 GMT
USER haproxy
# Fri, 18 Dec 2026 21:35:39 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:35:39 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beabd81c56f8d0a555704b487712159aa9432a8e346795a1a9ce8b34c90d9ac2`  
		Last Modified: Fri, 18 Dec 2026 21:35:45 GMT  
		Size: 779.9 KB (779874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:083ff040b158814cf3e33a3a2be208fe4b0eae843fc858191e61a318fb009b2b`  
		Last Modified: Fri, 18 Dec 2026 21:35:44 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55ca742f8fa93f9f481dd7ff84cc276e85c31fab7f28ddee054d0486d543cda2`  
		Last Modified: Fri, 18 Dec 2026 21:35:45 GMT  
		Size: 16.2 MB (16216261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36a44c75d167068fc5dd55be1680b8a1c93bfbe734eb1b1e0df4e3a5d673e87d`  
		Last Modified: Fri, 18 Dec 2026 21:35:44 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:b61fbab985c6154aa0511f84642bab652df22416a02b4d3c31e6507de2cfd363
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b343d34b16e27c3acabbc8d91251c7c27d58d33acb0f74f0be0bdc9b5d22a0c3`

```dockerfile
```

-	Layers:
	-	`sha256:a539cc77f6af1ef63a3c89bb5c5c47f226f800c12de785c585742178a6ca9c9c`  
		Last Modified: Fri, 18 Dec 2026 21:35:44 GMT  
		Size: 21.1 KB (21102 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:f5c32f97a29bc59bcc68ac8b0b884c0a1a017bb55bbed93c1eba5c6e6da474b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.1 MB (20068851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dda55712d5967dcac10b1a3022a6bf342f5a61dc390a005639d6bec928ef3a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:36:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:36:09 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:36:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:59 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:59 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:59 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9c7ccb56e8f3c8e4ab0a1c10d5b68d3b82417ffb19acbc1f4b98dd155e1dff`  
		Last Modified: Fri, 18 Dec 2026 21:37:06 GMT  
		Size: 734.0 KB (734040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a09a63ccfa0967df7d818b6028f85f52aae083255ecfd5573c7d2efddfbe45b`  
		Last Modified: Fri, 18 Dec 2026 21:37:05 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03fde90ac45109c1a5078351669bc09e82899361dfc03330eb7fdb321e518c5e`  
		Last Modified: Fri, 18 Dec 2026 21:37:06 GMT  
		Size: 16.0 MB (16046839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18294a760cb732ffa4029f6cadc53dad4ad900f9f644f33a4f3d4b2b1ea05d2c`  
		Last Modified: Fri, 18 Dec 2026 21:37:06 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:d469a4b7bc629da48d27882372da0b0a564c1fd96a52a236c5a1a9511f6da6b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea1683518b952d3187e1f280f7a634f5504d6b2d88b5bc10745ad484d110843f`

```dockerfile
```

-	Layers:
	-	`sha256:1eee8361f1711576b0f47a64ed943a3447c932b858d6f8d1d2b4406fcbc52bf2`  
		Last Modified: Fri, 18 Dec 2026 21:37:06 GMT  
		Size: 219.2 KB (219222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f3b13ee14d4f58a936ebb8f966290babe48fa3621eea5ff07aa12ec48de1b13`  
		Last Modified: Fri, 18 Dec 2026 21:37:05 GMT  
		Size: 21.3 KB (21317 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:16406351e124239da5a408e126d049a8f81ae10b50920065812cec6f986cabe6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20717293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65eecfe3e495bcd7e4502ff6c9dc884ea45833f5a2d5e08770e584d82b0a5239`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:38:40 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:38:40 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:39:22 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:39:22 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:39:22 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:39:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:39:22 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:39:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:39:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:39:22 GMT
USER haproxy
# Fri, 18 Dec 2026 21:39:22 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:39:22 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:991d3b397e213028d8609ab4384bdb1c6e3e0880bf52f5e741c58d782758a1ff`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 801.1 KB (801078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:086e911b52cdc548322f41749c74e5c2a88d7c9b22506b59ba7ed66f708cc100`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03dcc3256430302ed60f07ef7ceb7abd20da05f35d65f71a3f41ee38184a0749`  
		Last Modified: Fri, 18 Dec 2026 21:39:29 GMT  
		Size: 15.7 MB (15705558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8931ab05744e7592b9a9bf36ac0df565f97b7617cf76b195aa729455e5f1edd9`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:50dbb516328a7eb37a9b26752565fedfe0e5b577c1bbf7bc0e45da3eb8017d3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.7 KB (240661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c96b3707eefcbf86d87ea9acee8d4b930bddb544edaacaa8770b65856c88b92`

```dockerfile
```

-	Layers:
	-	`sha256:71daa93ce2d67f60417c77c0dda6034308228dcf81296e3a8b3b7a62cadf5f09`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 219.3 KB (219308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71d295ab52ac986b1afe37ff3f7e9c8e8cec6f3b4d968a34a13fd1ec40b3146d`  
		Last Modified: Fri, 18 Dec 2026 21:39:28 GMT  
		Size: 21.4 KB (21353 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:2891314f12a77c5b56a7cfc6959b15bd640dc0ee4662c9b98c1626d0519879e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20224224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab70ecf9326ac0ad828816eed447d6aab3b63a73edb80d41742bf31b8ad91593`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 21:35:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Fri, 18 Dec 2026 21:35:35 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:28 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:36:28 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:36:28 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:36:28 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:28 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:28 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:28 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:28 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2c48f2f606afeba784a17abd1cc0f0649bc8cb96add2e188b43467e3398e605`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 792.7 KB (792655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c702af140f94e44f919aac69afc67e11086fedfc1240b839e1000016058141`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7696aacc84e48198ab89293b17445178a7cbca248e3b51bf3240e0d4364ece07`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 15.7 MB (15733899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a58e5d8fd458208e4ecd5f3d21d16a5d079b98688177be47e56d85f85d6a121f`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 440.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:d980dad68639c537c850f65ceb56cecb0220b230dd91532de152e95200dc2362
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 KB (240876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96981cceb0405f92b00f55e635b0d969064e531f08b7ce5a7ef49d4ac832d5d7`

```dockerfile
```

-	Layers:
	-	`sha256:b2ea98dae861c1250bea6462665723b91e12c4f2c2db7c22ec987879094d8bf7`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 219.7 KB (219727 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4f7f3fd81da42cc17527249df5d9cbd3e37965e76116e2f85e6d92f5df9a7cf`  
		Last Modified: Fri, 18 Dec 2026 21:36:35 GMT  
		Size: 21.1 KB (21149 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:85e2ec9f5d4f61fc46d2e2e267a374b6fe0f1621588e30eb19b3d4abf6d20f43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21463133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24d2847bd43a33beeb540915efb35cecdeca3557ce591c6a7e3db2e6c8589d89`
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
# Fri, 18 Dec 2026 21:49:49 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:49:49 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:49:49 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:49:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:49:49 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:49:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:49:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:49:50 GMT
USER haproxy
# Fri, 18 Dec 2026 21:49:51 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:49:51 GMT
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
	-	`sha256:e9404cd1f6221d1018d337e2d4fa13cd62c4f4c512e620099fc95ad8862608e3`  
		Last Modified: Fri, 18 Dec 2026 21:50:05 GMT  
		Size: 16.8 MB (16800135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f13102e5513c579690e5077f62ffa1081a418d9c44819d8e980b6167471af24c`  
		Last Modified: Fri, 18 Dec 2026 21:50:04 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:e31cf055929a7d5c386e4ace0cf3a9edce20aa32a8a4f33b5f9cf7e17386b132
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:382079f0e2b4ed70b939054dbc750a3fb18d660c69020f0cdbd0a404be2385ef`

```dockerfile
```

-	Layers:
	-	`sha256:2e0a1868e1b583c064a2b0a0c529305591d26f760a198f50b4108c7f9e72d857`  
		Last Modified: Fri, 18 Dec 2026 21:50:04 GMT  
		Size: 219.3 KB (219273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58f8d7ce1747bfa936cdce596a3e18a9fdc1a1adad1a11bc67ae923cb3292871`  
		Last Modified: Fri, 18 Dec 2026 21:50:04 GMT  
		Size: 21.3 KB (21255 bytes)  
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
$ docker pull haproxy@sha256:521c5e5ff665ae880c717a862c1488ba0ae062b4b5b906187d11cde32e358772
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.0 MB (20978615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c11466970fbb6fa3ee435bdf40fa5a6f9bced72a8075cfebcd8f76f4fda33c3`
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
# Fri, 18 Dec 2026 21:38:22 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:38:22 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:38:22 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:38:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:38:22 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:38:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:38:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:38:22 GMT
USER haproxy
# Fri, 18 Dec 2026 21:38:22 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:38:22 GMT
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
	-	`sha256:b2d97f615b1a281685822bf14e123ae1886396b227a60ca03c4d328427891ad1`  
		Last Modified: Fri, 18 Dec 2026 21:38:33 GMT  
		Size: 16.4 MB (16393218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0452216a3011ce3ee4c3590c434c64b162b4d66b165263f6dc2f28476f515d29`  
		Last Modified: Fri, 18 Dec 2026 21:38:33 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:efd22b53d2fbc194404fa336933fd7108e30545757cdb4b8487515dbaa8a39de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.4 KB (240364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abfce2a510f6f8d18e449b9817e8c1cc2e2a61c34352e3893dc63e6657a43509`

```dockerfile
```

-	Layers:
	-	`sha256:01a0b0363b4e9df8bfb33d5b55dd6bc1535b4ca1be2d94ecdad9f805417d54ef`  
		Last Modified: Fri, 18 Dec 2026 21:38:33 GMT  
		Size: 219.2 KB (219169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3106ff25e360456f37f3db725d65d958f17b8bd2070483ebe6fba657e721e60`  
		Last Modified: Fri, 18 Dec 2026 21:38:33 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.in-toto+json
