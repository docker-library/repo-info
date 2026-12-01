## `haproxy:lts-alpine3.24`

```console
$ docker pull haproxy@sha256:6dc6651f12e1b569d02c9070ddd943231f8e9a9fa0c7f2598f2dee23966fc92e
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

### `haproxy:lts-alpine3.24` - linux; amd64

```console
$ docker pull haproxy@sha256:bacc6351f3a0e5aade7d1c7366b62476647ab93a06192e7b6f52c952530415fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.2 MB (23202338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c333f067f9dd4b887d46a01b699ccc40f8b6db9fb49d7dfaa9787e3b459dc358`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:37:45 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 21:37:45 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:38:31 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:38:31 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:38:31 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:38:31 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:38:31 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:38:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:38:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:38:31 GMT
USER haproxy
# Mon, 30 Nov 2026 21:38:31 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:38:31 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa36d130e9f4394af76d7da459bb11cfb1938dcb3ce14dcc60f2e7524e1d0b6`  
		Last Modified: Mon, 30 Nov 2026 21:38:38 GMT  
		Size: 785.4 KB (785375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f09fdf79b46cbcc1af6874c0623eeeed0cc983e2cbf9197fae9b897dc16825d`  
		Last Modified: Mon, 30 Nov 2026 21:38:38 GMT  
		Size: 963.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6482b458e1eaf61a77c0e4636e1516916197600ec0ebb606f784eda9c90ee2a`  
		Last Modified: Mon, 30 Nov 2026 21:38:38 GMT  
		Size: 18.6 MB (18561853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a470b2c18ad9a6cc786fd5e93bb4bf30b7c4db4903bdc4e4eb22fbf2f5819c6a`  
		Last Modified: Mon, 30 Nov 2026 21:38:38 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:480c39ea8b45910c498c50d04d9fe3e8efec05e5c4dd806e9c86be92cde68504
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **230.2 KB (230158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e18c229a45a3a2c1f30f49ce1057ad113ec05a852cc35076789d7c3a203a8f08`

```dockerfile
```

-	Layers:
	-	`sha256:1f42ba06df0d3aca3f5aa1789231883afdb086fd8d3a944a7e4375d073cbf4b8`  
		Last Modified: Mon, 30 Nov 2026 21:38:38 GMT  
		Size: 208.4 KB (208365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4be937325d4c87bec46caa0b35ef2a14bed8b3f363f823df07fc8605502be7ae`  
		Last Modified: Mon, 30 Nov 2026 21:38:37 GMT  
		Size: 21.8 KB (21793 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; arm variant v6

```console
$ docker pull haproxy@sha256:39bba1fcb207dca3fc271957c8139fe8a827896c7d0ae3f09207fe24593e2282
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.8 MB (22782407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f28b336f4cf7c612b8512a832e7f9050f51f131f53ee313734d5c54749f7a6e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:29:46 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 21:29:46 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:30:37 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:30:37 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:30:37 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:30:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:30:37 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:30:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:30:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:30:37 GMT
USER haproxy
# Mon, 30 Nov 2026 21:30:37 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:30:37 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f00f5cc51da4dbe09fbbb0be104cc59d1af52037d5ef9fc6a665615c299cb3da`  
		Last Modified: Mon, 30 Nov 2026 21:30:43 GMT  
		Size: 776.9 KB (776891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0198c867cac805071422512f6a43d4a7abfa23f4538648709e5cc418486eb039`  
		Last Modified: Mon, 30 Nov 2026 21:30:43 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6163bfc5b7b83af070a160e0e2c407eab429672201f2293311ff5116b9ffa5d5`  
		Last Modified: Mon, 30 Nov 2026 21:30:43 GMT  
		Size: 18.4 MB (18445679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dc66b38557aa5fdd4fb2f53e3a9bd7eb73757a1c4673266b16e7c3e281785a3`  
		Last Modified: Mon, 30 Nov 2026 21:30:43 GMT  
		Size: 440.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:571b39f00b475e8fa7a505e25478812d81a81586bf165923f28044d873f85066
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.7 KB (21716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:927a4a81334ba6b15a712e5f2aae4ff1e3718f9c556d7139dc559f959e64b66f`

```dockerfile
```

-	Layers:
	-	`sha256:cffd753fa9a8ee3d5b4db2aaced1dd9ef2214ff99fd27231d443caa147477d7e`  
		Last Modified: Mon, 30 Nov 2026 21:30:43 GMT  
		Size: 21.7 KB (21716 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:29c89ce1eabd1131e182fba2e2282169996699b9ec34bb58a465504eff21b58c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.1 MB (22112413 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80d33aad4ad1d51bc3c82dda0861d239762b936b9183d2194c624806fa825127`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:31:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 21:31:35 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:32:24 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:32:24 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:32:24 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:32:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:32:24 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:32:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:32:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:32:24 GMT
USER haproxy
# Mon, 30 Nov 2026 21:32:24 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:32:24 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cfa58202901adb87be30962573c81c8231587650c0392e178d3535a20ce4e28`  
		Last Modified: Mon, 30 Nov 2026 21:32:31 GMT  
		Size: 731.5 KB (731499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:167b975daf780600525b90268bba7576a4c3d6600eced59ea1f4cd3eafb3992c`  
		Last Modified: Mon, 30 Nov 2026 21:32:31 GMT  
		Size: 964.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:984960f5064f5121462dd5be59ed3d97269563c60ddcf8eecd4e181fb12c1d8f`  
		Last Modified: Mon, 30 Nov 2026 21:32:32 GMT  
		Size: 18.1 MB (18111745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab94704c51ad2c47916d11fa3058ff52851e5f5311255924108e2ea86f25788c`  
		Last Modified: Mon, 30 Nov 2026 21:32:31 GMT  
		Size: 440.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:12087b1b39b003a39fc03f8e06353d6bc082477fbcd9f516f04ad27b4bdd8505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.7 KB (229714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ebbca0496140ed32176d35805651cab31307bb95f848407d2358530937e93c0`

```dockerfile
```

-	Layers:
	-	`sha256:1d2f2f17d823a677ec928badf832ed338f665d7cb27377704b9d526f1c176745`  
		Last Modified: Mon, 30 Nov 2026 21:32:31 GMT  
		Size: 207.8 KB (207783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30171ef3a24f01b6f946622d499c48cac4b50aaa224b83eac72a6abe544345b6`  
		Last Modified: Mon, 30 Nov 2026 21:32:31 GMT  
		Size: 21.9 KB (21931 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:1f49883b9eb458ef2f31ec019960df1c0de98c4b916ed9bd0da3ad870df8bda0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.6 MB (23602575 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76269e81693d8ffefcc9b16dd55d7a7cc9c8f8b03a63821dfd9c1b64985ecead`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 22:30:16 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 22:30:17 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 22:31:00 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 22:31:00 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 22:31:00 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 22:31:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 22:31:00 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 22:31:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 22:31:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 22:31:00 GMT
USER haproxy
# Mon, 30 Nov 2026 22:31:00 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 22:31:00 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f2bdaea125afc818138d6fc9849b1ad3b1bcf71d6c9ee080ddcc6d89a8639b6`  
		Last Modified: Mon, 30 Nov 2026 22:31:07 GMT  
		Size: 798.5 KB (798474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d986e0ea9dfe355e064dcaba17b53af803746474d6071e43b370282265066f7`  
		Last Modified: Mon, 30 Nov 2026 22:31:07 GMT  
		Size: 965.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a82e503dd5c70a8d3338a182593506bdcef00522571f6d384d8a1943fcfb18`  
		Last Modified: Mon, 30 Nov 2026 22:31:08 GMT  
		Size: 18.6 MB (18612061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab11744d0a9ba1b47cbcf57ad22b62f0c064f500a80e2492bd39916267ccaeee`  
		Last Modified: Mon, 30 Nov 2026 22:31:07 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:c1c02851e6da9c3667e2a767b801f91b44c7a18fb15457168f0a0583b4c2d8ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.8 KB (229792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:795eb705a15dcfbfa6313250cb63b3a340d7b76ebd6446bd26a614125bf70882`

```dockerfile
```

-	Layers:
	-	`sha256:c472fe3084f77c051e5d54d904cc268f1e41cf86ae777d7d078ff2337b3348ad`  
		Last Modified: Mon, 30 Nov 2026 22:31:07 GMT  
		Size: 207.8 KB (207819 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41ea343c63e51448a2efb7a505ceed27dcc7daba88832fa3920ae4f100bba8bc`  
		Last Modified: Mon, 30 Nov 2026 22:31:07 GMT  
		Size: 22.0 KB (21973 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; 386

```console
$ docker pull haproxy@sha256:30fc3ce83d71d4d9e203333f29d883128f23c9466999c7f5723b22577a1f9f50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.6 MB (22629600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6953c2b89c4eebf9559caaac3c7a048aca2671867994391267ffb99e33c1bd4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:30:11 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Mon, 30 Nov 2026 21:30:11 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:31:02 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:31:02 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:31:02 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:31:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:31:02 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:31:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:31:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:31:02 GMT
USER haproxy
# Mon, 30 Nov 2026 21:31:02 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:31:02 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5d5fdb3015c95106cb465802504fb3f7c89ca4114c42a9e0577e5ebbebf3a2c`  
		Last Modified: Mon, 30 Nov 2026 21:31:09 GMT  
		Size: 790.3 KB (790338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48d28a1dfc79f650df270221b4020ca87974919b3008b062153e1b9ca9a9f17`  
		Last Modified: Mon, 30 Nov 2026 21:31:09 GMT  
		Size: 965.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e644eac310524fbcc144c5ebf0b8c1413de9d4b7d8840d9ef8e19e8891ed8dd`  
		Last Modified: Mon, 30 Nov 2026 21:31:09 GMT  
		Size: 18.2 MB (18157462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd433940b754e3de9756262399386eda7455f5e553248a1dd3c8f7f88d06f227`  
		Last Modified: Mon, 30 Nov 2026 21:31:09 GMT  
		Size: 442.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:e1ec3e9c51a6c8db06950a6dac9cf8efc22cd7392f1e4355d420eed568a61af3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **230.1 KB (230057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be42e1c929ceac7766b03fddeb4006957f9277c7609d44ccb5d9d953fe85044f`

```dockerfile
```

-	Layers:
	-	`sha256:17c508509e82db498c19879932af38ca125a646dc1f50ad8be7ecfe63365203a`  
		Last Modified: Mon, 30 Nov 2026 21:31:09 GMT  
		Size: 208.3 KB (208320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94c68d22c14b847ba8f3411ff5931f3777240eee6c5b8106b91ecdeed5a08ee4`  
		Last Modified: Mon, 30 Nov 2026 21:31:08 GMT  
		Size: 21.7 KB (21737 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; ppc64le

```console
$ docker pull haproxy@sha256:1056750e4ea714f700ac8ea7028bd7d046e1b99cdd388b0b904fd36e951dc438
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.9 MB (23924177 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7abaf8d7e55c5ef43e99da5e6eca74f4b692e8527191757173e079c5bfc19e1f`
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
# Tue, 01 Dec 2026 00:43:59 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 01 Dec 2026 00:43:59 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 01 Dec 2026 00:43:59 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 01 Dec 2026 00:43:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Tue, 01 Dec 2026 00:43:59 GMT
STOPSIGNAL SIGUSR1
# Tue, 01 Dec 2026 00:43:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:43:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:43:59 GMT
USER haproxy
# Tue, 01 Dec 2026 00:44:00 GMT
WORKDIR /var/lib/haproxy
# Tue, 01 Dec 2026 00:44:00 GMT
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
	-	`sha256:29e84859b4f62325d3c4d567e88b1de4d1078ba0fa3abb135f65ada0768335d5`  
		Last Modified: Tue, 01 Dec 2026 00:44:21 GMT  
		Size: 19.3 MB (19280685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40e69283f8ad837a4d617a8a1694e57dfb37f38b7ff12c26b3c6fa26e9a33f7c`  
		Last Modified: Tue, 01 Dec 2026 00:44:20 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:0e51e1db03c59918383c2af5bbcb0c318429d54026f4f25213e180f6a6a1ab49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 KB (229637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80c230a23ad4b0c1bef5a7ad3876d96cec44417d1925e821e77ecde75cf3c330`

```dockerfile
```

-	Layers:
	-	`sha256:37c3c1a27976d2623c57ea1aeab1dece013e1053fbc8c5229663b23254f17937`  
		Last Modified: Tue, 01 Dec 2026 00:44:20 GMT  
		Size: 207.8 KB (207772 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:353c6df3ee32a802c2c175f2c79e7c887fd6c07468f002449c23f181938e4ef4`  
		Last Modified: Tue, 01 Dec 2026 00:44:20 GMT  
		Size: 21.9 KB (21865 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; riscv64

```console
$ docker pull haproxy@sha256:572f9768bd263f4536766158a37d85ec14441e1c4c38e9480438bda56d6ace54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.8 MB (23800805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16419bbad34c344b5401f04d2587266d29204ea2d69a42beab6a6ee361d54cd1`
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
# Thu, 19 Nov 2026 15:51:40 GMT
ENV HAPROXY_VERSION=3.4.8
# Thu, 19 Nov 2026 15:51:40 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.8.tar.gz
# Thu, 19 Nov 2026 15:51:40 GMT
ENV HAPROXY_SHA256=024bd521a6cbbe32b426853147e6bbd6a89b107c5a34144846193fee5b7c6ed1
# Thu, 19 Nov 2026 15:51:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Thu, 19 Nov 2026 15:51:40 GMT
STOPSIGNAL SIGUSR1
# Thu, 19 Nov 2026 15:51:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 19 Nov 2026 15:51:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 19 Nov 2026 15:51:40 GMT
USER haproxy
# Thu, 19 Nov 2026 15:51:41 GMT
WORKDIR /var/lib/haproxy
# Thu, 19 Nov 2026 15:51:41 GMT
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
	-	`sha256:1aa2b214f393726bd42c70a49f049645750c25fc41be1dfcd7f2d4a1faaba271`  
		Last Modified: Thu, 19 Nov 2026 15:52:33 GMT  
		Size: 19.4 MB (19413722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cda70e53295d90e2cf1bcc7fab6b4b3ea6015f50b426a50d76f372d848cc97e`  
		Last Modified: Thu, 19 Nov 2026 15:52:30 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:1f6c49c36e28ffd499ca62af5b984c9101d07a412aba8ca0f63954622cc40b1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.6 KB (229633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3547ca008647e7891807d060e5ce1406b64e779bd112df90e02d4e7f68316f9d`

```dockerfile
```

-	Layers:
	-	`sha256:c22b368623ceff57057fdb1066538d62714b0716d147e388bf527f6d874040fd`  
		Last Modified: Thu, 19 Nov 2026 15:52:30 GMT  
		Size: 207.8 KB (207768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c74d731c948fe47e91c12007f9d209abdc21c8bbfab2be9bebd5b28cb67b2f4c`  
		Last Modified: Thu, 19 Nov 2026 15:52:30 GMT  
		Size: 21.9 KB (21865 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-alpine3.24` - linux; s390x

```console
$ docker pull haproxy@sha256:384175e9c80615d7de85dae4baadefa229ad9bbc30a962158d9748d05d15e818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.3 MB (23346537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfcf0e553215bb34847b752e09dceb9fc7e92c4f53551722b42a58b2a5db1c7c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:13:47 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		socat 	; # buildkit
# Thu, 05 Nov 2026 18:13:47 GMT
RUN set -eux; 	addgroup --gid 99 --system haproxy; 	adduser 		--disabled-password 		--home /var/lib/haproxy 		--ingroup haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:31:01 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:31:01 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:31:01 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:31:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		gcc 		libc-dev 		linux-headers 		lua5.4-dev 		make 		openssl 		openssl-dev 		pcre2-dev 		readline-dev 		tar 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-musl 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 LUA_LIB=/usr/lib/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 		nproc="$(getconf _NPROCESSORS_ONLN)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .haproxy-rundeps $runDeps; 	apk del --no-network .build-deps; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:31:01 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:31:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:31:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:31:01 GMT
USER haproxy
# Mon, 30 Nov 2026 21:31:01 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:31:01 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de6cde6afa3f6d5e49f4a88f89b3f75bed0b13c789efdab15a2ccadadac0a98e`  
		Last Modified: Thu, 05 Nov 2026 18:15:01 GMT  
		Size: 848.3 KB (848297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec95c7ea4d805b46b2b83db7846df63af72eda4335001eb25f5d0e36ccd70c94`  
		Last Modified: Thu, 05 Nov 2026 18:15:01 GMT  
		Size: 961.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4635996d1b8f39bf2a4e30a65e59c5617576040c147f9ba77f90068b023d8b8e`  
		Last Modified: Mon, 30 Nov 2026 21:31:17 GMT  
		Size: 18.8 MB (18776132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d001a2b40a4cd066bdeeda76a2059e271cac0be237c52b0d57889c8af548ea04`  
		Last Modified: Mon, 30 Nov 2026 21:31:17 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-alpine3.24` - unknown; unknown

```console
$ docker pull haproxy@sha256:b901372cfbf2c1c971e70578389edc29ffc8f0259bc8e3ce9f56c42a1f13ec7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.5 KB (229507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fd680d3ace2944097fad54cb09e3494172e183d7a38112e3ceb9896864af3ac`

```dockerfile
```

-	Layers:
	-	`sha256:bb85b86282b804cff22e5987c604f4ec6255c35ac89efe7e7373f0b5084a9630`  
		Last Modified: Mon, 30 Nov 2026 21:31:17 GMT  
		Size: 207.7 KB (207714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22bf7ec5aae9c3f0116892706b96bcddde525b1302f74666da16cc323742c6e6`  
		Last Modified: Mon, 30 Nov 2026 21:31:17 GMT  
		Size: 21.8 KB (21793 bytes)  
		MIME: application/vnd.in-toto+json
