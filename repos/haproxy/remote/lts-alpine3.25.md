## `haproxy:lts-alpine3.25`

```console
$ docker pull haproxy@sha256:149ef4c49457fdd7fd306ff94e2275f9332cde2e1115b65fe44d9485f9f81107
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

### `haproxy:lts-alpine3.25` - unknown; unknown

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

### `haproxy:lts-alpine3.25` - linux; arm variant v6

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

### `haproxy:lts-alpine3.25` - unknown; unknown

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

### `haproxy:lts-alpine3.25` - linux; arm variant v7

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

### `haproxy:lts-alpine3.25` - unknown; unknown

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

### `haproxy:lts-alpine3.25` - unknown; unknown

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
