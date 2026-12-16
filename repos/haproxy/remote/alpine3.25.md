## `haproxy:alpine3.25`

```console
$ docker pull haproxy@sha256:e2f143f24f03c0139b94fb8a5bc833e8921c895baec9eb598b643924d51c2e68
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
$ docker pull haproxy@sha256:b8dd53efd623d7156229a5deb843452ae18cb8845ff9043f853cf6358eabe595
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21412516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:388566fb3441433e24c2578c28bc6b19a79d1fc9bbef866dce21a9d4948cabad`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:15:41 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:15:41 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:16:33 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 02:16:33 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 02:16:33 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 02:16:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:16:33 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:16:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:16:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:16:33 GMT
USER haproxy
# Wed, 16 Dec 2026 02:16:33 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:16:33 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c310f6f36233055bcb08ad3eb06019aecaada886fefa4d130806fc1d30bcd5b7`  
		Last Modified: Wed, 16 Dec 2026 02:16:38 GMT  
		Size: 779.9 KB (779900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a50cbf9e069c287a0f3a3ff33b79996aed1dc4c63190766d50e136d940582f33`  
		Last Modified: Wed, 16 Dec 2026 02:16:38 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fa0ac941ec2157d74f753af413c72c1b74bcdfeca005ecd6488cb377c1662f9`  
		Last Modified: Wed, 16 Dec 2026 02:16:38 GMT  
		Size: 17.1 MB (17051734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb430c4d336528a5fe70a79200d59ccb738b48d1c48197e0d10a7f6623aaa40`  
		Last Modified: Wed, 16 Dec 2026 02:16:38 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:4a8775b46b3d7b83449c1114de0ee0003f09ffd3240b44fc13c890b56d528a35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bf351d5554a0ae47083ba659ffc19cf5824dfc39ee1613d3fabca737c874d46`

```dockerfile
```

-	Layers:
	-	`sha256:16363cda2857a77376493189130d2f29a700f38d6985b98fcec02e6f81926a38`  
		Last Modified: Wed, 16 Dec 2026 02:16:38 GMT  
		Size: 21.1 KB (21076 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:8c854eeb2416cbf5eac62f482fffadb3fffc545e643321355a3a95b79da60c2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20947060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a840aa4efb5ed81955b77e2030561d52205f58aec2061936f7fa7ff8693d04bf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:15:05 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:15:05 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:15:57 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 02:15:57 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 02:15:57 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 02:15:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:15:57 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:15:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:15:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:15:57 GMT
USER haproxy
# Wed, 16 Dec 2026 02:15:57 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:15:57 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54fee62a41f22840d02f7f27d632737a660ddf709cd544074e561b5ff01875e5`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
		Size: 734.0 KB (734046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:884e3d8a7bc7804d31eb23569225812127ee4334dc515ea7faa8534bd164ac6a`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7778d7b615e8e1dbdd526f48e51fe2dfb4296ac4913b5ac27222f00053a7cf45`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
		Size: 16.9 MB (16925043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dacbaee26d412306d655a71ee7f9e6d2f38675e85b34a50d753e68ced9ff862f`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:44609beb626bbe650d049a891abaca3763b98523fcc3b4b916b7e37338bd2fcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5de6b9e3c2c7e7d8e7b70d86bf1b51df75dd6a8cd3db67b7407e73beed69da5b`

```dockerfile
```

-	Layers:
	-	`sha256:346acfa6c11d160d92a054d9a08286d36d51334ba7f52417e90d81b643d420e9`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
		Size: 219.2 KB (219200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2393acc1e9d902f7418ef0c318c8a12f6bcc7d3d57310546cfe7fa89232da312`  
		Last Modified: Wed, 16 Dec 2026 02:16:04 GMT  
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
$ docker pull haproxy@sha256:e006a0edac3c3216c49b56285002191bf92df5372b71df8137632a9291763f9a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.4 MB (22392784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cd0df42b300f30aa01797ef8508fbbf54a5ff93344711ec6405f8780760e95f`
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
# Wed, 16 Dec 2026 02:25:47 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 02:25:47 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 02:25:47 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 02:25:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:25:47 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:25:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:25:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:47 GMT
USER haproxy
# Wed, 16 Dec 2026 02:25:47 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:25:47 GMT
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
	-	`sha256:b58d7071d341dd868ee18d7d8b492f9cc379fb026b6aec502e148b3a18943398`  
		Last Modified: Wed, 16 Dec 2026 02:26:09 GMT  
		Size: 17.7 MB (17729789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4a9862c6e5911628122fbd4d330809758aeb03ee860c92dd44780ec436fd919`  
		Last Modified: Wed, 16 Dec 2026 02:26:08 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:584d365ad5b304be581a9073984c5c528867f8d251625c408e5db535eb85112c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96f198ca28e02ccd4a0674ab7267301b0e1231cfdafce0ae081976b37266fcf8`

```dockerfile
```

-	Layers:
	-	`sha256:86612e7bf1936dd10a2bf2d1527dc39dd84b2b8fec5f1a85b5ebba9c03e960ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:08 GMT  
		Size: 219.3 KB (219251 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4ee731680129629f41d45a894eec6fad08f972fe9dc4a10ce403d8bb4d621ae`  
		Last Modified: Wed, 16 Dec 2026 02:26:08 GMT  
		Size: 21.2 KB (21229 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:alpine3.25` - linux; riscv64

```console
$ docker pull haproxy@sha256:1ab485f1a56900db1cef121f97506e1c611fec8b496cb2d22b0bccdc7636cca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22566981 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98c45db5797c48daca2d9fa00b89a5d59d34c931553a13ecbb24190e03954ed5`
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
# Wed, 16 Dec 2026 14:12:00 GMT
ENV HAPROXY_VERSION=3.5.0
# Wed, 16 Dec 2026 14:12:00 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Wed, 16 Dec 2026 14:12:00 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Wed, 16 Dec 2026 14:12:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 14:12:00 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 14:12:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 14:12:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 14:12:00 GMT
USER haproxy
# Wed, 16 Dec 2026 14:12:00 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 14:12:00 GMT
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
	-	`sha256:e8a87713acba8d85d5d05610e552e0d88c9caa7a86631a0e12be5787f9cdb267`  
		Last Modified: Wed, 16 Dec 2026 14:12:54 GMT  
		Size: 18.2 MB (18159220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcb03e6b21f875d10f60c133d2755c42bf65b779619dc56f9fc5a8e404875584`  
		Last Modified: Wed, 16 Dec 2026 14:12:52 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:30c56b68a9d170b5f3d304befe2bed91643bd319e7c6ca52b835c717114bc6bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:610e994d0312f96f68073dcc23d99d5f7f13c20ee5cae8be26d56a65cffd476e`

```dockerfile
```

-	Layers:
	-	`sha256:eebc823aefce13a562740c855a79aef7a468d929808c210df3980e95f1746d55`  
		Last Modified: Wed, 16 Dec 2026 14:12:51 GMT  
		Size: 219.2 KB (219247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcc172af915fd3c946904056b6d2456e6a31f86ba01494a131a75485c2921b3c`  
		Last Modified: Wed, 16 Dec 2026 14:12:51 GMT  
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
