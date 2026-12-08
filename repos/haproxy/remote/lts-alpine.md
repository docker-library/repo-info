## `haproxy:lts-alpine`

```console
$ docker pull haproxy@sha256:20cfe19cceb8d042d967bdfa7f77f51909beb319da5056d8594572620f0a2ceb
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

### `haproxy:lts-alpine` - linux; amd64

```console
$ docker pull haproxy@sha256:adf4835176024452290aa3da19651f056fa9ac81957269b2b267e04d2fc4cf2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.6 MB (20585315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b041af086c881e6464f1d4476620a9604a4852a962aec065eef218cd224ef8fa`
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
# Tue, 08 Dec 2026 01:19:23 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:19:23 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:19:23 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:19:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:19:23 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:19:23 GMT
USER haproxy
# Tue, 08 Dec 2026 01:19:23 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:19:23 GMT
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
	-	`sha256:30a0ff0a65c051b0f36caffd9745a664f0c8b7165b2297916c2834dc58148789`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 15.9 MB (15925958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e48ab1bfceec144a99dd0b60da35ce604ecdb6993c14c60ac2333bc4877b1580`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:022b7a4a708e5515c3bbd4ef017961bef220fd74e3770f66b284fb7af6f90e5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.7 KB (229745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30278019a9faf364e06c549ad4e7dadb59075cd9c980f212db865500d590c157`

```dockerfile
```

-	Layers:
	-	`sha256:fc2c3e4f96c66972bcfe60af0fc3a93fcfa923a01c8bf506bdeff02f78d0bd8b`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 208.6 KB (208560 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a69719a18853f5d209037d124b504db1ec579384e962041c46c405ba9e3a614`  
		Last Modified: Tue, 08 Dec 2026 01:19:29 GMT  
		Size: 21.2 KB (21185 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:ec076d5ae888e443140403a0921d70f5a9b0daf6958ee70206754ff5c1cf110e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20539179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:886c6f7402d6a004116b2b104d0b865f2dd0695d234b56af42ced4a8bdf1395f`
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
# Tue, 08 Dec 2026 01:33:06 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:33:06 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:33:06 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:33:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:33:06 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:33:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:33:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:33:06 GMT
USER haproxy
# Tue, 08 Dec 2026 01:33:06 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:33:06 GMT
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
	-	`sha256:615c45824a6b720626cc263d41d50626ce2c47844c686b7a498dc20a9dcf3d5a`  
		Last Modified: Tue, 08 Dec 2026 01:33:12 GMT  
		Size: 16.2 MB (16179652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aacd4e204ba087fb60453cde58c9aa5bea243d698fa2e74d538d3bba05b9672`  
		Last Modified: Tue, 08 Dec 2026 01:33:11 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:7cea7284836ee27d87792eba6e95eecae9f1230572892b2850f7f8fa649afa38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.1 KB (21092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:081636b709f0b85cf4736f0968f083bb66aa2e18993339cde500ea4da419049b`

```dockerfile
```

-	Layers:
	-	`sha256:561311d3840697483c65e28b699a4283571e2687ec17bac5c734b385e24650b1`  
		Last Modified: Tue, 08 Dec 2026 01:33:11 GMT  
		Size: 21.1 KB (21092 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:5b8e18af03ac1d4def8676267b27bf1cf01a38f03b62f1f711c6223c186dc516
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.0 MB (20035580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2259af18f6cd2298be95bed9f833930dc8270405df8537f137ae4aeb5d847195`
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
# Tue, 08 Dec 2026 01:45:24 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:45:24 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:45:24 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:45:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:45:24 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:45:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:45:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:45:24 GMT
USER haproxy
# Tue, 08 Dec 2026 01:45:24 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:45:24 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dd0535a8f8f4a135db32516954ac53c079ade844b9be8aa5fc3f38e7d220774`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 734.0 KB (734034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a1bb37bf6e6cb7c1e72b5fce939638f8e23a86abf58191348fe4175ec0ec682`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 970.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c12dd86589380613c09097ba809064276b6ba83fc08f7bb39c7613b1878abe6`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 16.0 MB (16014580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f94b8fe61031b282e4079052b696bc1fa4b49cff97efe1dfa19b758b4d3319d4`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:83fb355aade9a12dfa7bc4bb0ee79ce72a11ffdb193a2daa08cb69dbb4d0194d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.3 KB (229269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a262bbed20e10859fba429037ae240c722747277d6fcaedcf716b70c7cf7a9f`

```dockerfile
```

-	Layers:
	-	`sha256:2995ed67fe22cfc911fd62c0136137d36599e4dc03a99b42bd030bb918aedf79`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 208.0 KB (207962 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f6f84897e1e599930bd0f9d36adad261908350a7c1557f5cfa88b0227b5c220`  
		Last Modified: Tue, 08 Dec 2026 01:45:30 GMT  
		Size: 21.3 KB (21307 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:c09880206eed82ec0e896b82589e4659c5ce6335d2cabc4cbdd2f42c96ed8b8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20682584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2822bfd15ab93a2471ac3fab5532fa7203a69cb23d2266124b1310a0beea300`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:21:40 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:21:40 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:22:22 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:22:22 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:22:22 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:22:22 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:22:22 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:22:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:22:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:22:22 GMT
USER haproxy
# Tue, 08 Dec 2026 01:22:22 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:22:22 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13eb5683c4a75821d697b04a959b9126796cad4cc155cd0c885ea455488a4b59`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 801.1 KB (801063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16eb5637d50bc108b3000884b205929a78b3b5c1d5959879352135e2703b2116`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b3923d6463f62e8da12e1b60379c515ad56df7f6da6ee0318eb508f3414e14a`  
		Last Modified: Tue, 08 Dec 2026 01:22:29 GMT  
		Size: 15.7 MB (15674756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3006622ff1a959195d8ba603f9e531ccc6cf3697565e1acac60384cb87cd1cbe`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:f222c15e2f390438f5c8f30094607e6fcb1633a0f62eabcb036399a7095e10c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.3 KB (229333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcea9a019f46c3020f66672be898735ea243feb29c1d941a866e216617dac83b`

```dockerfile
```

-	Layers:
	-	`sha256:d4da52fd328cfeef97f7cf0a2487548d2ac84d674bb26f4b3952772d932d2216`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 208.0 KB (207990 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06e1d356d0d33e9366e64c0887480a5b560777c15ba2bbadbac0b9d787977225`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 21.3 KB (21343 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; 386

```console
$ docker pull haproxy@sha256:6b24a44de284dab534ccc3f43cb6550431473b0512ad8e5e3052cd5e02770c33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20195991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fed2571c608460a6c509dd7982f054aa7c823193e22d83aaa96f9ca260dd6b1`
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
# Tue, 08 Dec 2026 01:23:46 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:23:46 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:23:46 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:23:46 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:23:46 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:23:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:23:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:23:46 GMT
USER haproxy
# Tue, 08 Dec 2026 01:23:46 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:23:46 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:930cf6dd6a0b8bb45662a5e9bc9a611b9e36d1b39bf3b028659ac1a6f2618237`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 792.7 KB (792669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1053589ba2c61cc05ba7702f5889e15a73a4f14da43b8a0f4b87ae48b0c3b56`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0517d6b4d3fd8a2e292e99b629ef4fa1c48fa7d0116b3d3c6e51e2111f37b79e`  
		Last Modified: Tue, 08 Dec 2026 01:23:53 GMT  
		Size: 15.7 MB (15707920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9438b807db5187a08ab4765c77de18e3e2cd1fce12b82f4ff80f979a30af59b`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:0f6e208be828d3c2b4d0c3dd2265bdf7ad2181a87cf0b72633c87c42835b0426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.7 KB (229664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53fb2952b571281712b17fa32e920197a40e3937ea8bb2e2f0e0df5e08a04461`

```dockerfile
```

-	Layers:
	-	`sha256:334b424305902fba09facaefb4af1002ed5b8e40f1baea7948c2ead78bfe2f12`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 208.5 KB (208525 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de410dbacad725e5d92f63b0900747ce041621e0616ede157c45eeee8ea517ba`  
		Last Modified: Tue, 08 Dec 2026 01:23:52 GMT  
		Size: 21.1 KB (21139 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; ppc64le

```console
$ docker pull haproxy@sha256:a04e443ecf4f41177cdadffd66267963b2171da34c2a5efd6488befbb43d58a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.4 MB (21430430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1643b7955351932df62e03023d85b1880fe521b6d1966d11c0c95ce00cca8020`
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
# Tue, 08 Dec 2026 05:02:47 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 05:02:47 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 05:02:47 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 05:02:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 05:02:47 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 05:02:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:02:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:02:48 GMT
USER haproxy
# Tue, 08 Dec 2026 05:02:48 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 05:02:48 GMT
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
	-	`sha256:3c51782148facd10796da82019632f1e84c27d57036f54dee74da8d9d0c0fc19`  
		Last Modified: Tue, 08 Dec 2026 05:03:00 GMT  
		Size: 16.8 MB (16768772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c51a9af92a5b8a294d17d90da2fd94b30c1eb7e7b8ab1bd46b5e253a64c014c9`  
		Last Modified: Tue, 08 Dec 2026 05:02:59 GMT  
		Size: 444.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:4b38b816a2a0fbd7f3c40c3f58c65eab32ba1ca6e334838d1ca24ccfb170002b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.2 KB (229200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d767b561aaa66575a1e7869defc32d94972afd7c2cbc35754d90bd168fd789bf`

```dockerfile
```

-	Layers:
	-	`sha256:b90363977a38ddcd67d510f871760a2c8a551780f1c9cb82346716796112bd08`  
		Last Modified: Tue, 08 Dec 2026 05:02:59 GMT  
		Size: 208.0 KB (207955 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10accf89a3e15d691c8a3517c01ce3048d615fdcca5a469020cd6b86f0fefb9f`  
		Last Modified: Tue, 08 Dec 2026 05:02:59 GMT  
		Size: 21.2 KB (21245 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; riscv64

```console
$ docker pull haproxy@sha256:fa6a8a21038a8ed3baf9095c160190ef78614550c11f0957b48afe8ad50d605e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.9 MB (23853937 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d7a48ed7c96ef29573341ca3f524f2ae44773426decbf314a9fe6d3e0affd8c`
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
# Tue, 01 Dec 2026 09:12:01 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 01 Dec 2026 09:12:01 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 01 Dec 2026 09:12:01 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 01 Dec 2026 09:12:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 01 Dec 2026 09:12:01 GMT
STOPSIGNAL SIGUSR1
# Tue, 01 Dec 2026 09:12:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 09:12:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 09:12:01 GMT
USER haproxy
# Tue, 01 Dec 2026 09:12:01 GMT
WORKDIR /var/lib/haproxy
# Tue, 01 Dec 2026 09:12:01 GMT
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
	-	`sha256:6bcccea2bf2841918b6783ac1a49aa96262dfbb698d6c9bef071001b1b43845d`  
		Last Modified: Tue, 01 Dec 2026 09:13:03 GMT  
		Size: 19.5 MB (19466852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f116623c77a5e86d6d2d6c6b42660fa0f7af28e940da74f681577133074e3475`  
		Last Modified: Tue, 01 Dec 2026 09:13:01 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:d5c2adce14b733da617ed4563c63c8432a3b69978bd8b9173b71387cb26a7d7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 KB (229633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b27a3ce81f13425046421d2a14e75025d8c49771209a5aab75b086adbce6c28`

```dockerfile
```

-	Layers:
	-	`sha256:19cd9daead9d86b6f8384f177b3cf2efe9298c0f8e37ddc06d43bdf099c62918`  
		Last Modified: Tue, 01 Dec 2026 09:13:00 GMT  
		Size: 207.8 KB (207768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe28ce01ab1c0cf71f0844b46ff4054e0bd2c05597335be672d2cc032b0d8d24`  
		Last Modified: Tue, 01 Dec 2026 09:13:01 GMT  
		Size: 21.9 KB (21865 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine` - linux; s390x

```console
$ docker pull haproxy@sha256:4725ac655a92b7534e85fe930a002bb6999507f9df4dbd4fadc6131eb8ba54fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20943031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcdbce8aa977a48819c1e4790b88a0ba832298253c4189cdb6b8c31a5942e491`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:57:11 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Tue, 08 Dec 2026 01:57:12 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 08 Dec 2026 01:58:15 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 08 Dec 2026 01:58:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 08 Dec 2026 01:58:15 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 08 Dec 2026 01:58:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 08 Dec 2026 01:58:15 GMT
STOPSIGNAL SIGUSR1
# Tue, 08 Dec 2026 01:58:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:58:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:58:15 GMT
USER haproxy
# Tue, 08 Dec 2026 01:58:16 GMT
WORKDIR /var/lib/haproxy
# Tue, 08 Dec 2026 01:58:16 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a17d7afe68553469b12b8e72fc2c0f75bd31eac9adca46bb4757d2e49646acb5`  
		Last Modified: Tue, 08 Dec 2026 01:58:41 GMT  
		Size: 850.9 KB (850910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61526c3960656182bc7b26aabb7bb2b6062e2b8f67770c38b5814e4b3b580dbe`  
		Last Modified: Tue, 08 Dec 2026 01:58:41 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b24b6ba1ca381c76abb5cceae5d3d349be5119080d06dd5c78cbf54dc53162ec`  
		Last Modified: Tue, 08 Dec 2026 01:58:42 GMT  
		Size: 16.4 MB (16361264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0764b2890f0b0898e8c203eb2a9cf90f25c097b36c0d49530307735e668da501`  
		Last Modified: Tue, 08 Dec 2026 01:58:40 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine` - unknown; unknown

```console
$ docker pull haproxy@sha256:46785f34d1d0758d5885575f1a9130578c042c0afbb99137c7fec5a01204d068
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.1 KB (229092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ffedb6069aa84d6b78b85607a42a1bf8e19f8bc217d46e420db28dbc571d153`

```dockerfile
```

-	Layers:
	-	`sha256:c1000ab713300059f1c95b7446d06a331ce0306a1906527e26976f23e53da484`  
		Last Modified: Tue, 08 Dec 2026 01:58:41 GMT  
		Size: 207.9 KB (207909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d8a02a0807e5618d0853200b002bda5e5505e2071b4a6264979125e98508ae3`  
		Last Modified: Tue, 08 Dec 2026 01:58:40 GMT  
		Size: 21.2 KB (21183 bytes)  
		MIME: application/vnd.in-toto+json
