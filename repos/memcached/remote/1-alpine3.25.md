## `memcached:1-alpine3.25`

```console
$ docker pull memcached@sha256:c69e64741ab52b79f10f6a616207b90b4f9e7d2197f7a542a4bf388d3498ae84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1-alpine3.25` - linux; amd64

```console
$ docker pull memcached@sha256:4c944bcaa0bb9b3462be90c840be51e2beba0c92a3626b251d2a1c263540f3a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6000991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e2b303c95df149c7e231b2c6d1cc40f75a59c7b419dfda2cdcec84d29ee34b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 22:59:23 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 22:59:23 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 23:01:59 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:01:59 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:01:59 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:01:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:01:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:01:59 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:01:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:01:59 GMT
USER memcache
# Fri, 04 Dec 2026 23:01:59 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:01:59 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:834273459349e4d375f49d675b102c2479d266d5fa6f4d1ce910d2330976a5c9`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6aaaa07a12de2f2ee29032b42918f3b3377a64d6e58e83672c258f100462fc9`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 106.0 KB (106029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a7b61aa9d45335bc720abc844bc13d10df2a92c7b558b18d713f6d21e2380c`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 2.0 MB (2023520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26d2696aab9de694d6399ed75888131f252f011a45ba3ede4b35a959ed3a7c20`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:278132555d816c11941f79efb3626c065367f9faa80e96e77eff1625cad8880a`  
		Last Modified: Fri, 04 Dec 2026 23:02:05 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:e820c615afc0992011235054ed6d5d07f39ff6b09969fa462dc9cbad2f491665
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.4 KB (115429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c00442891fbb2780d26607aaefc34d8f085a546c0a0ea16f5b684644bee6e4bd`

```dockerfile
```

-	Layers:
	-	`sha256:a47eb99893c28609ed7a25139f8278b9a1857d7e46f9e6b0f1295516ca0dd84f`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 94.9 KB (94899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed93fff801a502050014d146a7bd0b92b373fd8c17353ab323abeb35f3a010ca`  
		Last Modified: Fri, 04 Dec 2026 23:02:04 GMT  
		Size: 20.5 KB (20530 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; 386

```console
$ docker pull memcached@sha256:4c54c27234f964e82afa70ef233386bca175418fe11fa196d99a37fc20c000f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5786494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a1720005b47636bfc93370d04cb6b8a0d1e042b301961eaa7a974d079ea969a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 22:42:17 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 22:45:03 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:03 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:03 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:03 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6152d545ce3d238b08cbff4e83c89b86282e8fd1cab6a59cacae0050408446f4`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0cd67c9befb073a99e5b3a9bbd006bb706bda9bf85cdf04e69b8250e1c2971`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 110.7 KB (110748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f66f94c2ad7c9fd74a4bfa56d91435320da18b3264f19b2ec79ec0f5064faaae`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 2.0 MB (1980435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dceacb214e9ba3ba1fb4981c9fff7838d81267a09085756f6990213f2cae7708`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c983198fd23baea2abac4f750f6f7e38dbc3eeedfcd9be8113a621afa25aa7d9`  
		Last Modified: Fri, 04 Dec 2026 22:45:09 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:6cc0e22fa98461ae963edc998dcb8bed9bc90286e46090ec50d5d103661f5acd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.3 KB (115327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:368b3084b9f770b509a4bd17849192c9e82c6f1fad243da82f0fc5a62932b453`

```dockerfile
```

-	Layers:
	-	`sha256:afe59f4fe38cea137b6116ef2e27fb2a2b5c9ecdc3ddd7189ea2cea535c370fb`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 94.9 KB (94854 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:738def2a39e11b812d44d09e116700e5ee29721b46467eeadc147b7b342afd50`  
		Last Modified: Fri, 04 Dec 2026 22:45:08 GMT  
		Size: 20.5 KB (20473 bytes)  
		MIME: application/vnd.in-toto+json
