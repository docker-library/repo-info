## `memcached:1-alpine3.25`

```console
$ docker pull memcached@sha256:9924dbe5afe16c70bec5e61ff080891a2d7717c4b8ff0326982d0c3639dfd673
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

### `memcached:1-alpine3.25` - linux; arm variant v6

```console
$ docker pull memcached@sha256:7502e4723afa080681acf2619c4302c7a142c2abe5023cb9cdff2f28d7dd38dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5653536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3010d96d061cd9d14a3c759e6d12d2931df1697d98fd1ee587b6f2f421043109`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:14:37 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 23:14:38 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 23:17:41 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:17:41 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:17:41 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:17:41 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:17:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:17:41 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:17:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:17:41 GMT
USER memcache
# Fri, 04 Dec 2026 23:17:41 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:17:41 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ae5ff2f4d8db0c4a02636eae0ee439aa8681874c44d32c1ae044efbdeb34a8b`  
		Last Modified: Fri, 04 Dec 2026 23:17:45 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d9c4c89a408aeabe9ee3cef2e62da253fffc1aebe2817bb36612b6132663a59`  
		Last Modified: Fri, 04 Dec 2026 23:17:45 GMT  
		Size: 102.6 KB (102623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fba948ed9c142ede50f0b85e5870b3912136f3fdffdbe9b44f32ea80c0fe03`  
		Last Modified: Fri, 04 Dec 2026 23:17:45 GMT  
		Size: 2.0 MB (1971354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcfaa09d942927bd09beae84b461e440ac29206ad11907936048eab17fc1cbf6`  
		Last Modified: Fri, 04 Dec 2026 23:17:46 GMT  
		Size: 277.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3048df7b544cdb9eaa28af440ee293bd98d7a45d5bab76d0d2983ee1d31961c`  
		Last Modified: Fri, 04 Dec 2026 23:17:46 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:5770476f8fe9835505d6ada283ca892406ddb2245f14c7bd2484af32117c8279
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 KB (20467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af6ac847d6bf4674e294bd2bad2fae78c2cedee5efdfd3d0373d76c895808b77`

```dockerfile
```

-	Layers:
	-	`sha256:94c72aaaa75c96720ccc2e90d44aabfc8807390ef5a178690b7c4bd5fd07ba43`  
		Last Modified: Fri, 04 Dec 2026 23:17:45 GMT  
		Size: 20.5 KB (20467 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm variant v7

```console
$ docker pull memcached@sha256:1244fd416849493896dce424a9f38b4f9268ad2ce29826303fc2866946c33886
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5312804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69a093eb2c7181c1397396a21334880441865f65fa5b62c959ce75bcdbc36598`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:19:19 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 23:19:20 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 23:22:15 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:22:15 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:22:15 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:22:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:22:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:22:15 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:22:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:22:15 GMT
USER memcache
# Fri, 04 Dec 2026 23:22:15 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:22:15 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a1c8a741eb415a999ba4d3d26da15863796c9fca637cd5c7ee6735f2f7138a5`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3819918d116e8e9f667c91a6cd69d4a712db00de70897d86aa0788f9fd2b7726`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 92.4 KB (92400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8f25c789b6968a9a8488f92440ab6bc82e9b113112ee22165819e22d705aee`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 1.9 MB (1933533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c640cc6b0a10af446bf945f2d04e0a556dc2110d5e7b87119be97ed8512bcd1`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e16f493948fd0a67643520bef2bd336f307c587ed303901d73a57a453f4b88a8`  
		Last Modified: Fri, 04 Dec 2026 23:22:21 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:dee05b3303fae7dd4b5e86752df676c6edb3f4099b70547f3d97d2cb41a84e9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.0 KB (114995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7933fe100209f5aa10ced953572ad18682b33aa330ff8276f78c3f8607838f71`

```dockerfile
```

-	Layers:
	-	`sha256:ff33dadcb4732e2d87a8c67d0a542f731c2c023d62bd5bc2d5e6dcd0626ca316`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 94.3 KB (94317 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf7da86095b0afee87d6e38693e46ee0062ad9f0635820718a308a33b570b6e7`  
		Last Modified: Fri, 04 Dec 2026 23:22:20 GMT  
		Size: 20.7 KB (20678 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:02841037d57f7461bcd7475d4ec76024b246c3d8c96ff4a36fa9b80c79ea0047
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6333216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:613c328f13dfd7d3ffb64ffac60117658bde62468f065b9012ee1ec0cf360fa7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:19:03 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 23:19:03 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 23:22:07 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:22:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:22:07 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:22:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:22:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:22:07 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:22:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:22:07 GMT
USER memcache
# Fri, 04 Dec 2026 23:22:07 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:22:07 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7157b761f52d367e980889b676e28f278a203b407c0ff31fb2f01ebe454028b2`  
		Last Modified: Fri, 04 Dec 2026 23:22:12 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33a5e301c9388f455592f21c1763e00b72318ce62cb4cc68b4cffc53ca496ae8`  
		Last Modified: Fri, 04 Dec 2026 23:22:12 GMT  
		Size: 121.9 KB (121876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1e536f514fcd3a1a99f32caa94c1c6ffcb9701c2ad8bec3417b5f7f16cdd6bf`  
		Last Modified: Fri, 04 Dec 2026 23:22:13 GMT  
		Size: 2.0 MB (2004664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a46f52e8e6e769d79636db7cd2a6233b41b3a00116658ceaba45e84bedaab72`  
		Last Modified: Fri, 04 Dec 2026 23:22:12 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:483d4e5f3947acd42ac1598070a2037ef4ed4b566792f51de6c7e0439fc4fbd7`  
		Last Modified: Fri, 04 Dec 2026 23:22:14 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:02fbf47297a500b5d4b0d8f032687845628917fb51de1c288c2275d085c4c4ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 KB (115081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99b461dd6ac815c157c897b6398304fafcf9bfb78f75e359af8c1cc21813ba70`

```dockerfile
```

-	Layers:
	-	`sha256:234f51324051c92a18fa0b89c2e74bdeed25adcb4f2c90d128d94f52fabf8071`  
		Last Modified: Fri, 04 Dec 2026 23:22:12 GMT  
		Size: 94.4 KB (94353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2cbeb494e39de7b57d2cca6d927e76357aa40f0a0d031c7cb9a85d3047703f4e`  
		Last Modified: Fri, 04 Dec 2026 23:22:12 GMT  
		Size: 20.7 KB (20728 bytes)  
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

### `memcached:1-alpine3.25` - linux; ppc64le

```console
$ docker pull memcached@sha256:5351d0ad023225757af33c92504f03346d0c6f2d1723314122ab1c4dbdc91759
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6082912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a8209b1fd71b051a4b68049539f3ae21cc9734edbc9343b6c0653d0d9bb3616`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 03:25:31 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Sat, 05 Dec 2026 03:25:38 GMT
RUN apk add --no-cache libsasl # buildkit
# Sat, 05 Dec 2026 03:48:48 GMT
ENV MEMCACHED_VERSION=1.6.46
# Sat, 05 Dec 2026 03:48:48 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Sat, 05 Dec 2026 03:48:48 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Sat, 05 Dec 2026 03:48:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Sat, 05 Dec 2026 03:48:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 03:48:49 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 05 Dec 2026 03:48:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 03:48:49 GMT
USER memcache
# Sat, 05 Dec 2026 03:48:49 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 05 Dec 2026 03:48:49 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d738c8a0768cbbd59f0fc8f30523e128256473b5a9d121499b502aa34232757f`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab47cf2f63c36142d17b40b2b6e0ccd6b07e0ca8b8e93e4ee073009877abacbb`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 126.3 KB (126267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5d7d343e440323caa25d3ee430865294efbed8a6ac830e58240e5d45acb7691`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 2.1 MB (2118067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f5923c55116209ba2b62969f13fd99c7c1cffdd76e737e923542d973749f17`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74d8e500a21889bf314afbaabe8d3e8f4be1be6b97e64c31196013cdfa0836e4`  
		Last Modified: Sat, 05 Dec 2026 03:49:04 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:d23d083eac7171b004e4eed0d432bcb4886d6a2736e75b98c2d7268f01a79212
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dd8544173803bd1c2a308e16450e1bb47f3d5450ad93deaeb9cec3db399f2f5`

```dockerfile
```

-	Layers:
	-	`sha256:2809a792f015fd3bb52b815c6bdfe01c570a0b4fde60b8d1090b3ea499a0819c`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 94.3 KB (94306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a48a2b4b00fba045893e669a1e13bd510179b29a3dac03529030d60f157d8bc`  
		Last Modified: Sat, 05 Dec 2026 03:49:03 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; riscv64

```console
$ docker pull memcached@sha256:f81785598ebe1f06f64e487e888653182e2953b56c4fb98b4aac63dee06e7928
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5827805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfe849169d44d07bdac21ee18ac10a70bf2f2c1fceb907c7fe4123e6ab5503df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 04:39:23 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Sat, 05 Dec 2026 04:39:27 GMT
RUN apk add --no-cache libsasl # buildkit
# Sat, 05 Dec 2026 05:14:06 GMT
ENV MEMCACHED_VERSION=1.6.46
# Sat, 05 Dec 2026 05:14:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Sat, 05 Dec 2026 05:14:06 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Sat, 05 Dec 2026 05:14:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Sat, 05 Dec 2026 05:14:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 05:14:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 05 Dec 2026 05:14:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 05:14:06 GMT
USER memcache
# Sat, 05 Dec 2026 05:14:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 05 Dec 2026 05:14:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0668c88d2048e2d82b9ea54fca852c6f1135c69f980fc87f96439d287981365`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4edcf2a7c0a455691cdae87f41d9d69f5fe10bba0e8f7e984397bd50ba1e92be`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 108.9 KB (108907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:932cd47522626e3ee0c6b3398d5a66b07218607172c860aa6c336b688be3ceb0`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 2.1 MB (2121548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb1318384aeadd2d5eefc629f9b1962c176e3c0b9035516ab136fb9fbd90cce6`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a2ea39ea7f07893460dd5ce956340cb6ad357d03a7816af5ce1d24b81b804a6`  
		Last Modified: Sat, 05 Dec 2026 05:14:42 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:8aa32809190f9e5f6a8708d93f8af0c4a5cb562954c8b72916a506050b00738e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c75683b080eb25a20a9ccc8045c577315d02fc7c212ffb44eef63058d082cfc3`

```dockerfile
```

-	Layers:
	-	`sha256:f7a232e4201877c2b70f7410b7c4f8aa3817f72d37d60949e781f4e9405b8487`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 94.3 KB (94302 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fed165a79d93004765ce23dc265e46de33563ad33fc5802d72ccdfc2f43eb079`  
		Last Modified: Sat, 05 Dec 2026 05:14:41 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; s390x

```console
$ docker pull memcached@sha256:42123d7db60920f16d1fb28d5355368b07c693e2b8e2942c3ca12643b0ac606d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5904000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bfcb3a1539fd6b3781a515af772ae5a08f4d58ea1db33966e99ee3ea55b8d2f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 23:40:06 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Fri, 04 Dec 2026 23:40:06 GMT
RUN apk add --no-cache libsasl # buildkit
# Fri, 04 Dec 2026 23:43:15 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:43:15 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:43:15 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:43:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:43:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:43:15 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:43:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:43:15 GMT
USER memcache
# Fri, 04 Dec 2026 23:43:15 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:43:15 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5019a221ac01870276d6bec0c275a858a0df250811a12bb35bd667b9fda10816`  
		Last Modified: Fri, 04 Dec 2026 23:43:22 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1b242d766bdff2ad32df0463ab28e70ac8d0f5016851611aaf8df82ab1a6db2`  
		Last Modified: Fri, 04 Dec 2026 23:43:22 GMT  
		Size: 114.3 KB (114322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d76ec7aa24411f432b2af70887f468de520181ef8714de3f1cade65d3f15fffc`  
		Last Modified: Fri, 04 Dec 2026 23:43:23 GMT  
		Size: 2.1 MB (2058909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f37f89238f981c4257c8745ebcadc5fa0740d94287b5b0e8b8b74b82fb7a8e86`  
		Last Modified: Fri, 04 Dec 2026 23:43:22 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:648dda9829b0f09ba93b68b18890d2b167d86486fdfce5b5c243798d8bf7563b`  
		Last Modified: Fri, 04 Dec 2026 23:43:23 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:04e0c7c448a5ba2b417da908cafc0ad98c56212df4590eba18414b2b22ce888b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 KB (114779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:852530313bb8a0ce3a824da429b9fcd73733320479a1bcee9773c742064e2bc4`

```dockerfile
```

-	Layers:
	-	`sha256:a2092871538ae6e7260a004cad5c4b7f83e99e72fa6af0b2bee8f121120b8461`  
		Last Modified: Fri, 04 Dec 2026 23:43:22 GMT  
		Size: 94.2 KB (94248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a672c4efa1f3f9d431bacd1d8b07a37d89df3674d9710259d3e3b19bc7441c6`  
		Last Modified: Fri, 04 Dec 2026 23:43:22 GMT  
		Size: 20.5 KB (20531 bytes)  
		MIME: application/vnd.in-toto+json
