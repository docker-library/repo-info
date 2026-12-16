## `haproxy:lts-alpine3.25`

```console
$ docker pull haproxy@sha256:83a38fdcedfb18ea2ea8221b8ae9aeefd514d1b72065f41c23c426025938254d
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
$ docker pull haproxy@sha256:8b3c50838b56420deae88e748fb2db3f773c957e28cdcaf2f651f0b8bb8aa43a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20589046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44bc64d67b09702af1fa9ee8dd41594e8624d7be225516143d791ba12231b777`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:11 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:13:11 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:13:57 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 02:13:57 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 02:13:57 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 02:13:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:13:57 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:13:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:13:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:13:57 GMT
USER haproxy
# Wed, 16 Dec 2026 02:13:57 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:13:57 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a91caf393b68044a90698074dc1b4ff832ffc2f6fc4b68be43b26c7f6fb9999`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 787.8 KB (787837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78aac73318f5c3d8b1a0804799b3e0401c2f96b4b9ff377b80d90fb19680fdc0`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f184a056297d4ef9f150db3d2d65010c021b44b36eb9836b1ca3abc4d3b922a`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 15.9 MB (15925946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be7a76d8cbb18988a92c5b25377d6f4f1f619282e20efa2aa9974be49e8c7a5f`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:76d7c871c1e8209fb4672016bbaa1cd0889d1bc799b1a8a51b7feb59a4b879fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 KB (241028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:494139a6e858cb727773c13edcc788758149208f46f89fa4c6fbafc185effe1c`

```dockerfile
```

-	Layers:
	-	`sha256:7a2adbdc11b97778b517e29450937e14dcd7e5c6a9d203fafe4a54dd69ea0979`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 219.8 KB (219843 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5a546c84784be6939d4628a2d76814bec4fa6573d6784125bbe5495e261eb7c`  
		Last Modified: Wed, 16 Dec 2026 02:14:04 GMT  
		Size: 21.2 KB (21185 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:e5f8506f09d4ad147fc79799601de55cf05f22b61f874a9b35e4add3db4a910a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20540445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66861e7eee3a25ee21be278cbfed7133e1ccc33a419171434db243d16612bf46`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:16:07 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:16:07 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:17:22 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 02:17:22 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 02:17:22 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 02:17:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:17:22 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:17:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:17:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:22 GMT
USER haproxy
# Wed, 16 Dec 2026 02:17:22 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:17:22 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ed725f94e94bb6bb605a1822c2ffcf41394d8b553436fba1a14f26f9599246b`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 779.9 KB (779873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85f65fa320f8d880a874a2ee1b089f9b35b2102ca79f5a85196ae62d7832f4e5`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81e2e857fccafdc5f73186d32ec3e056a1b5d5f3c8823b5870698de6819613c6`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 16.2 MB (16179695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1be06fa253e104b555e34f81cb84718946dbdfb66c88ec81245f5edf7130a925`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:8d3879fb5062de65183e261a94cadc10ecbc631f8a4e71ce0d0b3cfd413708bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b1abb52a9c10cd954e575dee4c27cb7fdb49743bf9e26c5ba1e3bfe62f20840`

```dockerfile
```

-	Layers:
	-	`sha256:68662f1d3deae874ff8f4e6e90835104379f93a6da21af6d207887f4634b05c4`  
		Last Modified: Wed, 16 Dec 2026 02:17:28 GMT  
		Size: 21.1 KB (21092 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:c4991fe6cf69eb8566f133b4b02ed2d3e17fef822b0644fd8e7e97c984613ab6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.0 MB (20036589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba0ea37039fe7137aec698b52d88a1fcb06753ea3909b4f0654bb221bff7dfca`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:15:12 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:15:12 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:16:02 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 02:16:02 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 02:16:02 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 02:16:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:16:02 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:16:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:16:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:16:02 GMT
USER haproxy
# Wed, 16 Dec 2026 02:16:02 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:16:02 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a726faa1df065b8212a8e57e8e1575110833cb2ba740edb93efd6201050c14e`  
		Last Modified: Wed, 16 Dec 2026 02:16:08 GMT  
		Size: 734.0 KB (734048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f41cbe8a60a268e74abffbc28e055de1bcfc263eb4e636315ccb013afd7a341c`  
		Last Modified: Wed, 16 Dec 2026 02:16:08 GMT  
		Size: 968.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9e11e3dc85659728522850bf74a5b1306eae4f3d36e48a1cf4bda6373e7129d`  
		Last Modified: Wed, 16 Dec 2026 02:16:09 GMT  
		Size: 16.0 MB (16014571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49b64b19892fbd5e403a3f2b1704d573ec8c85c2eddb3e0d9d13e362dab3de25`  
		Last Modified: Wed, 16 Dec 2026 02:16:08 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:948d0a4bd21676ce7fae7e7868d07316351b3386c136f3e718facbec99917f10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:854c0794338a8b3bc6e9596abd31c1ac7485f1e10ab90dab845cedf579083034`

```dockerfile
```

-	Layers:
	-	`sha256:9621fa92466ed3a092f14c0f00eae2b2c1ab8be9fe9deb9713f992f431e2dbf5`  
		Last Modified: Wed, 16 Dec 2026 02:16:08 GMT  
		Size: 219.2 KB (219216 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4a71bc592b278b51441548b521f9b22b9c18f0d111fc77a775344f7123162d8`  
		Last Modified: Wed, 16 Dec 2026 02:16:08 GMT  
		Size: 21.3 KB (21307 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:8cd4e9e717d2e9909c550590b32c63ae4ae9d4ae960f487754922764758863a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20686445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4d54e2bff77ce81cd46dc1c1ee0e104f721af51ecd7f3fc89a8889715375dca`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:01 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 02:13:01 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 02:13:44 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 02:13:44 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 02:13:44 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 02:13:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:13:44 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:13:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:13:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:13:44 GMT
USER haproxy
# Wed, 16 Dec 2026 02:13:44 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:13:44 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:055c212c59638c3d43eff2d6480089a33bf4ce9c01e864e93361eb04c8fdb5e9`  
		Last Modified: Wed, 16 Dec 2026 02:13:51 GMT  
		Size: 801.1 KB (801059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deeb593a1784f1bfc943d8fc1399a02080c4f88cad70d560c9502c4d7ff85db9`  
		Last Modified: Wed, 16 Dec 2026 02:13:50 GMT  
		Size: 967.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a806b907fd020025650002a968aecc00a3cdc9b2582907e34f69b746fd7b1d0b`  
		Last Modified: Wed, 16 Dec 2026 02:13:51 GMT  
		Size: 15.7 MB (15674734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdc5c11ee256ea03d0848daa036c43c44bb67ca2c06d05c564c4cd5922bc5c9d`  
		Last Modified: Wed, 16 Dec 2026 02:13:50 GMT  
		Size: 441.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:a5997713557e77348e771f4d8a34478d9e9a29b6ba8fc796b031838ca8f08c85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.6 KB (240644 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2f9b8a410836688280a310d0c8ed0fa00e808ea5b97bd4e12fca2c6f2ea8d19`

```dockerfile
```

-	Layers:
	-	`sha256:bdc42fac09c8d351014518b03a7443777a86e3e7366c876f1ae448c2353f03a8`  
		Last Modified: Wed, 16 Dec 2026 02:13:51 GMT  
		Size: 219.3 KB (219302 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e239225291cdbb6e483bc4ec59f62ef5a17669a82e1f51284a66cfc354e355d8`  
		Last Modified: Wed, 16 Dec 2026 02:13:50 GMT  
		Size: 21.3 KB (21342 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; 386

```console
$ docker pull haproxy@sha256:e5e404e0286eda69686ed93f5892bf359d532059525d870b8cbef4b49aaa4ffa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20198239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:318f4f1f52cffb7a8d5508dc63737ab9010f25b0b770e535df272862990632b8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:16:29 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 01:16:29 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 01:17:24 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 01:17:24 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 01:17:24 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 01:17:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 01:17:24 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 01:17:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:17:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:17:24 GMT
USER haproxy
# Wed, 16 Dec 2026 01:17:24 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 01:17:24 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d292a96d9d07f1f3f49a47f9a1cb75b8517f5a1ee67b4f3e43c36072bcf79d4`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 792.7 KB (792660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:566413604caebbc6d5b230a4e6812cf1d08e8220be63ccc869d5b193546a6cc7`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62de324ab7829b64bb6796005aa8d95cbfdb044c672d30959ec6999c838bbe11`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 15.7 MB (15707905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ec1f1512a144a0675591626ff28ec4fac8c57a44c39f0ea31a7134e9e793217`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:a5f506cf902b29a66c538bff034e5b0a9b2eba2ad8f55ab83163eb6ffd82260f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.9 KB (240860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60c15644e47d11ebe95d4d9e3e07242d1dd4379631dd0d5f9af0a12bbe74c01d`

```dockerfile
```

-	Layers:
	-	`sha256:23f4f2075a3181132bc17f0c7af6fa4234a401636b605abc8d5ee7b797ec6d97`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 219.7 KB (219721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7c1e171925a4a14755eeeee3f1a449f6e55757100df3ec1b0bdaff865d6200bc`  
		Last Modified: Wed, 16 Dec 2026 01:17:30 GMT  
		Size: 21.1 KB (21139 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; ppc64le

```console
$ docker pull haproxy@sha256:60dbd4b36f1561a6486202708f16854815b4b284c29967732a78de1b0193aa89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21431779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22440f5a1864d5468565c8ff5a38bcbe4ad64f04cbf445a71d641c7fa985cb1f`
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
# Wed, 16 Dec 2026 02:26:16 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 02:26:16 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 02:26:16 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 02:26:16 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 02:26:16 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 02:26:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:26:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:26:17 GMT
USER haproxy
# Wed, 16 Dec 2026 02:26:18 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 02:26:18 GMT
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
	-	`sha256:a94536fd8613ebe29e54b8c88c5af290d053b6d4f18450419869a41c9df03c7e`  
		Last Modified: Wed, 16 Dec 2026 02:26:37 GMT  
		Size: 16.8 MB (16768785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c11e0200aa61f4f8ce4a8387e664d8dd97e76d32ca4538a0a442abf9ae7a51`  
		Last Modified: Wed, 16 Dec 2026 02:26:36 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:1655ea958bc1b746dd70e721feb22133b38b2fbad58395e274a85875302e2935
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.5 KB (240512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c59da5ad6a7cedc30b36e16b1014d9aa88ecf8af49b353f8a6dbe2e1c73073a`

```dockerfile
```

-	Layers:
	-	`sha256:69d5a4fa0da7cf8dc61ee964cfc36396ceee6d5533500795e1e7dd2a6b874dc9`  
		Last Modified: Wed, 16 Dec 2026 02:26:36 GMT  
		Size: 219.3 KB (219267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b35bdff8f10cb3093a25f5d9aa63f738378cf1a4708c8bdbd96d739354827721`  
		Last Modified: Wed, 16 Dec 2026 02:26:36 GMT  
		Size: 21.2 KB (21245 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; riscv64

```console
$ docker pull haproxy@sha256:9a8ce3c668a53544dee4c4a63aef0e22da5ae28889dfb13e354c44a0d8ac23e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21569558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:960f434e303d219a4d5307c61f895163596c031fdb8b2c1c0b3dc11b4f943bf2`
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
# Thu, 10 Dec 2026 05:11:45 GMT
ENV HAPROXY_VERSION=3.4.9
# Thu, 10 Dec 2026 05:11:45 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Thu, 10 Dec 2026 05:11:45 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Thu, 10 Dec 2026 05:11:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 10 Dec 2026 05:11:45 GMT
STOPSIGNAL SIGUSR1
# Thu, 10 Dec 2026 05:11:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 05:11:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 05:11:45 GMT
USER haproxy
# Thu, 10 Dec 2026 05:11:45 GMT
WORKDIR /var/lib/haproxy
# Thu, 10 Dec 2026 05:11:45 GMT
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
	-	`sha256:0236144be0f29856e597429a6a1ca441e4079660efab85bdf55790b6b3122269`  
		Last Modified: Thu, 10 Dec 2026 05:12:34 GMT  
		Size: 17.2 MB (17165068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a73088b243f49b516c00e7ab256821a5dd7d085797bb99fe19e93064cdc453`  
		Last Modified: Thu, 10 Dec 2026 05:12:32 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:1309304a7820aa6144b0ef76463a27c3e6bf9105c13815ba73133f6cdb398422
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75d7f8e9ffa0452748e43282aca457635818f71736e59b1d6604eef62491c2ce`

```dockerfile
```

-	Layers:
	-	`sha256:e540ed38f0a56f3c620a70eb1e75b8324495c918c9dfb6baa2beb554a61e7c79`  
		Last Modified: Thu, 10 Dec 2026 05:12:32 GMT  
		Size: 208.0 KB (207951 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:068ffbf58f2fb3e085f5da41f4962dcf248dd726d15a20d1d066bfb67384b4c5`  
		Last Modified: Thu, 10 Dec 2026 05:12:31 GMT  
		Size: 21.2 KB (21245 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.25` - linux; s390x

```console
$ docker pull haproxy@sha256:2ab77b35fc9ec0856fb42dd544d542c535fe9d4c99a52025933b0fe05d44c0d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20946641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62e5df9d38e38f01002d7474d721808feab654321d2e74a1d4d47fa5063816e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:19:59 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Wed, 16 Dec 2026 03:19:59 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Wed, 16 Dec 2026 03:20:58 GMT
ENV HAPROXY_VERSION=3.4.9
# Wed, 16 Dec 2026 03:20:58 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Wed, 16 Dec 2026 03:20:58 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Wed, 16 Dec 2026 03:20:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Wed, 16 Dec 2026 03:20:58 GMT
STOPSIGNAL SIGUSR1
# Wed, 16 Dec 2026 03:20:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:20:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:20:58 GMT
USER haproxy
# Wed, 16 Dec 2026 03:20:58 GMT
WORKDIR /var/lib/haproxy
# Wed, 16 Dec 2026 03:20:58 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4272638fb84b79a08aa739b38aca65cebfcc92aa65d7184e0a99124bd1107f47`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 850.9 KB (850901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67f1e9123ca47c3489e9ae132ba26d150f7ff38ed7a8382e4d075da95e1e53fe`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efbe4b88e43afa490e7324654e8457c698ba97b87cce1c642a046213d2501da2`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 16.4 MB (16361247 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5571e22eae270f76427b5267749e029cba7431961a055863a574d6ea98e9ff`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.25` - unknown; unknown

```console
$ docker pull haproxy@sha256:201d1d2b3bc46cd845a949948d21bfa4990650fc760d1b390e985d9b98da93b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **240.3 KB (240348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3ec2967bf58e965b3307b96fb87f70d6e53b272fa7f2afc03a674ed697fcad`

```dockerfile
```

-	Layers:
	-	`sha256:3b8624f53c6fbd5b2ce6324bf566da0e85227da7409a24ec6dd1dcfb324562fd`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 219.2 KB (219163 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc33c962d147819d58aae8d0598df28c40d70b9096f1effbf4099b0f7a88a3aa`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 21.2 KB (21185 bytes)  
		MIME: application/vnd.in-toto+json
