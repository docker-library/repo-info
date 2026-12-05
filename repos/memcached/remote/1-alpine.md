## `memcached:1-alpine`

```console
$ docker pull memcached@sha256:8518594c2e6c74c679bdc376d141ae152d0c8f0cb96b60b01bfd356a07895bc5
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

### `memcached:1-alpine` - linux; amd64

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; arm variant v6

```console
$ docker pull memcached@sha256:8771ad9d0b0b1282af55c73cdb24792e2c4dfea309529f9174ca9b257647cc22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5582065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fcd0b67e953e73f7de6d7e76d0d2f4845fbde3f6ea726b3a1e8441524bc7601`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Thu, 05 Nov 2026 18:19:03 GMT
RUN apk add --no-cache libsasl # buildkit
# Thu, 05 Nov 2026 18:23:37 GMT
ENV MEMCACHED_VERSION=1.6.45
# Thu, 05 Nov 2026 18:23:37 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Thu, 05 Nov 2026 18:23:37 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Thu, 05 Nov 2026 18:23:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Thu, 05 Nov 2026 18:23:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:23:37 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Thu, 05 Nov 2026 18:23:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:23:37 GMT
USER memcache
# Thu, 05 Nov 2026 18:23:37 GMT
EXPOSE map[11211/tcp:{}]
# Thu, 05 Nov 2026 18:23:37 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:870890e2c74ff8ff80c5b0f21758ce575600c626c0c6626141f4a2fc9bf632fd`  
		Last Modified: Thu, 05 Nov 2026 18:23:46 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dc33be60c478313b5635a88f0e56451d89689ec069eea928d0f97b35a934a80`  
		Last Modified: Thu, 05 Nov 2026 18:23:46 GMT  
		Size: 102.6 KB (102633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a22713f3ed9eda8d5060653df812c71b683c34d8745e11566b49133237fa9e5`  
		Last Modified: Thu, 05 Nov 2026 18:23:46 GMT  
		Size: 1.9 MB (1919682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef8b10a9557a3f11172d7905bdfa1910bdaa08691b761750753edf11cd982e4e`  
		Last Modified: Thu, 05 Nov 2026 18:23:46 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49800bf357011b644e4f4ff2b82726ba1c82c0af1775a673c3bd411302ad218f`  
		Last Modified: Thu, 05 Nov 2026 18:23:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:b6443730ce5ca6d3a992ed36603ca37a1f6c274e10e9a6275ab9f3c54b4d96c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 KB (20467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a19793bc746dd2bccb85048de1f8144f311aa2c4554854a885075f8d22154fa6`

```dockerfile
```

-	Layers:
	-	`sha256:a42e3f63308fb429e83fc9073f8674b6e4a33e5f35b38f8422091e2ac2543272`  
		Last Modified: Thu, 05 Nov 2026 18:23:46 GMT  
		Size: 20.5 KB (20467 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine` - linux; arm variant v7

```console
$ docker pull memcached@sha256:0ba0299fdd319d575114f105db32053a996f93c0311bf6567045ded0aa05b4f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5240629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84ea20ab1c229faa4e71bd5b674b24343f250f7bce30fee15b9b29bbf89377ba`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:42 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Thu, 05 Nov 2026 18:18:42 GMT
RUN apk add --no-cache libsasl # buildkit
# Thu, 05 Nov 2026 18:21:38 GMT
ENV MEMCACHED_VERSION=1.6.45
# Thu, 05 Nov 2026 18:21:38 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Thu, 05 Nov 2026 18:21:38 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Thu, 05 Nov 2026 18:21:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Thu, 05 Nov 2026 18:21:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:21:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Thu, 05 Nov 2026 18:21:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:21:39 GMT
USER memcache
# Thu, 05 Nov 2026 18:21:39 GMT
EXPOSE map[11211/tcp:{}]
# Thu, 05 Nov 2026 18:21:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c97f4a8e02b9d7b5990d350bd5a2b0f40bd4446e2890aef1c7cc0c62fafd92e3`  
		Last Modified: Thu, 05 Nov 2026 18:21:43 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a0dfafbf4732e30b0ab61496789bab99d47d6deabb6606cc4798c0b622c9292`  
		Last Modified: Thu, 05 Nov 2026 18:21:44 GMT  
		Size: 92.4 KB (92365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08bec4a2d9a37c3a7cf8d0b30db490fcf4f3d346f1f82031b80b8f85bce058d1`  
		Last Modified: Thu, 05 Nov 2026 18:21:43 GMT  
		Size: 1.9 MB (1879178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01732e17a3ff3a47e01cc3debd2b5ea81b4291e4f3c4acd0518ac48dff911483`  
		Last Modified: Thu, 05 Nov 2026 18:21:44 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1181954ea65bd8c1b55284bde24dfe78390dc3cbb77a73d55ee4910ef97e17d`  
		Last Modified: Thu, 05 Nov 2026 18:21:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:56566d1b6580ac560666e7e7e13ad034a1ce2f591164c9dd116d375b27b696b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.0 KB (114993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c5aa37fb45215cbf5c45437284b7ace5090af3984066983c6a8ff719eb5d62d`

```dockerfile
```

-	Layers:
	-	`sha256:6bdb1fb9f7af7c65c5d7408e02ebb4cf22d16613fbe56d32bdd0225b80c8c6a0`  
		Last Modified: Thu, 05 Nov 2026 18:21:43 GMT  
		Size: 94.3 KB (94315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a15555e1304f54c45ed7c63338c3bbe47f77f73e0cc2bb8971c57947e4c057aa`  
		Last Modified: Thu, 05 Nov 2026 18:21:43 GMT  
		Size: 20.7 KB (20678 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:b69954b3d77517d1091141b8a8f9c0abfe8f40dc1cad1390f368eddc64d84523
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:758255c704b523695dc5bca12e17a5f3b4b6132e57239c8e88d4dec1d050a272`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:52:08 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Thu, 05 Nov 2026 18:52:09 GMT
RUN apk add --no-cache libsasl # buildkit
# Thu, 05 Nov 2026 18:54:57 GMT
ENV MEMCACHED_VERSION=1.6.45
# Thu, 05 Nov 2026 18:54:57 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Thu, 05 Nov 2026 18:54:57 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Thu, 05 Nov 2026 18:54:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Thu, 05 Nov 2026 18:54:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:54:57 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Thu, 05 Nov 2026 18:54:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:54:57 GMT
USER memcache
# Thu, 05 Nov 2026 18:54:57 GMT
EXPOSE map[11211/tcp:{}]
# Thu, 05 Nov 2026 18:54:57 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7640bb3960a9b2a8711297911ff7cb5518a7d7d526ccc63a717169230b76c063`  
		Last Modified: Thu, 05 Nov 2026 18:55:02 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ea1ec15cae2510a1600aebc222560419e322ce90dcbc4b1d0dceafd4d4a07fd`  
		Last Modified: Thu, 05 Nov 2026 18:55:02 GMT  
		Size: 121.9 KB (121861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82877405646f763219848e76f07a6a362a4d35f9f6d210b4ddb600d45bb42cff`  
		Last Modified: Thu, 05 Nov 2026 18:55:02 GMT  
		Size: 1.9 MB (1948982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e041533b357345b59c3e391a563d4876e33ad32fecdcc0fb57f9dc14501aab`  
		Last Modified: Thu, 05 Nov 2026 18:55:02 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:734ac31a62a6978cb14c895c3b68f0aec58408f60b86674335c650a80c103349`  
		Last Modified: Thu, 05 Nov 2026 18:55:03 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:182c89df0c510817f4285509bb876e13659132cd0c4bb0f445286bd4abe111f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 KB (115079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:534b699241412fdf412909a91b470710a8360afbbd63d69ac014e071041460db`

```dockerfile
```

-	Layers:
	-	`sha256:4fb3cb9e445806496a24157e8ed65719156f967724c477b7efc4fe8170065ab5`  
		Last Modified: Thu, 05 Nov 2026 18:55:01 GMT  
		Size: 94.4 KB (94351 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f3d202e81dac3b7e6cac9d3212c1faed6fa45c88fb786bb5f79cc9daf15034b`  
		Last Modified: Thu, 05 Nov 2026 18:55:02 GMT  
		Size: 20.7 KB (20728 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine` - linux; 386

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; ppc64le

```console
$ docker pull memcached@sha256:8a2bc458dc90b9a052857c25d88c5b516599ff5e67d72239c33b7681761d4fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6013134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36682c2ca6810176b0e8d4159856a26599d6d0c10cc2a09b6b9231417e2aaffe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:33:36 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Thu, 05 Nov 2026 21:33:37 GMT
RUN apk add --no-cache libsasl # buildkit
# Thu, 05 Nov 2026 21:36:29 GMT
ENV MEMCACHED_VERSION=1.6.45
# Thu, 05 Nov 2026 21:36:29 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Thu, 05 Nov 2026 21:36:29 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Thu, 05 Nov 2026 21:36:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Thu, 05 Nov 2026 21:36:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 21:36:30 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Thu, 05 Nov 2026 21:36:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 21:36:30 GMT
USER memcache
# Thu, 05 Nov 2026 21:36:30 GMT
EXPOSE map[11211/tcp:{}]
# Thu, 05 Nov 2026 21:36:30 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:156126366920d60fd8a8106a96980f2ab2db8f951c53fbf8a1854dfaaaac4c0c`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ffb93e587b784ec833af11ebab3ac570e4402d47bb2abaae01d43186f4c3e7b`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 126.3 KB (126261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:333c1248c93b4e6b8a9de4fe416f334f86b86c3596f2ff74299e22e8cd4a1c5d`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 2.1 MB (2063597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:629a8440eb748bfaa01e51c02b3dc1e8ab1459aaf9db8ab6ebd453351f6d05bb`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aff77b814681dfa5dcb11c8abc31a14802ac7f74983c29390ec95486e99a086`  
		Last Modified: Thu, 05 Nov 2026 21:37:10 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:5d8c0e4a8f2e2e3e659d4308b93c5566dd8ae84633c35558c1db47ff2d1ca7b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdd19ce149dee775c2dcb51401df3e6e7fdc1806b220a09e5b2590357e85b5cd`

```dockerfile
```

-	Layers:
	-	`sha256:487d711e089796e51bac90b572a0b07bbf18e6a86352749cbb002c8b08c865ec`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 94.3 KB (94304 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4aa71a818694dda22327b106e1cd7adc9bb98bc237b37f25b58d697cc57233f`  
		Last Modified: Thu, 05 Nov 2026 21:37:09 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine` - linux; riscv64

```console
$ docker pull memcached@sha256:98a42a5b67ba520ecdfd3e8749c75c693bad2d4a0cbfa58d4522248a42e20ff8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5748682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfea736aafa376f59c9cab3b474fe59494d1b7bee63fb0c58392c357c28fc94b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:07:26 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Tue, 10 Nov 2026 01:07:29 GMT
RUN apk add --no-cache libsasl # buildkit
# Tue, 10 Nov 2026 01:21:19 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 10 Nov 2026 01:21:19 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 10 Nov 2026 01:21:19 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 10 Nov 2026 01:21:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Tue, 10 Nov 2026 01:21:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 10 Nov 2026 01:21:19 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 10 Nov 2026 01:21:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 10 Nov 2026 01:21:19 GMT
USER memcache
# Tue, 10 Nov 2026 01:21:19 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 10 Nov 2026 01:21:19 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1512d56528e93056675884d539ae4a19727b652bf5e65d9d88f44f31e6aa0031`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e11799dec9eb6bcf2c6644925e8b6412b5dff47219d189f2a8a834891f17ba`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 108.9 KB (108895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82e20390140d5397ee05543000d6214e93094ea434d83cd8405c9f63281ef8e1`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 2.1 MB (2057824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:963988115aaadd5cc7cc627936082449eebfd627d71c9b7a0e3e033beec3eb5c`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6752b6436ab530f1e5882cfb43502e638d6d7791740851abfb2f397dbb3a5f2c`  
		Last Modified: Tue, 10 Nov 2026 01:21:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:728da476752b13939d3ab21e33830e5b109ce6d52ddcc508c84bd9713aa89dd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a6e5048892dab4592de00a5df913071336d73336e8676ef5780422afadb611d`

```dockerfile
```

-	Layers:
	-	`sha256:8b7572676f693e82558d1338e6bda5018caa381bc3558321f6af9db8bd1cb6b5`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 94.3 KB (94300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3fe1f500c02e865336cff2990fc7eb7f8d58fbdae6b66c52d8b435995af8cb5e`  
		Last Modified: Tue, 10 Nov 2026 01:21:54 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine` - linux; s390x

```console
$ docker pull memcached@sha256:332fc8892950874f631936f1aefc9e065a3fef540503fd32e0a1b0f06680a9c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5840534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e548e34801de0d842ec2c5415444e77b23c8e44064b9f84cb20488c4078fd389`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Thu, 05 Nov 2026 18:16:37 GMT
RUN apk add --no-cache libsasl # buildkit
# Thu, 05 Nov 2026 18:19:42 GMT
ENV MEMCACHED_VERSION=1.6.45
# Thu, 05 Nov 2026 18:19:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Thu, 05 Nov 2026 18:19:42 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Thu, 05 Nov 2026 18:19:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Thu, 05 Nov 2026 18:19:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:19:42 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Thu, 05 Nov 2026 18:19:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:19:42 GMT
USER memcache
# Thu, 05 Nov 2026 18:19:42 GMT
EXPOSE map[11211/tcp:{}]
# Thu, 05 Nov 2026 18:19:42 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec5acd2c65007758f8daa8854827e8f1ee7de20f78c4cf91bff9021b8c2c480d`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:191ec38b883519d1d75ed4fbed544ca9837d6d269b786894e3a0f42e48f2ec6b`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 114.3 KB (114295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc16e45ae72ebf918c8b77882597a57f2cb860f8a63a2d6d06c8f8236baaed8b`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 2.0 MB (2004218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0f27d6ce65859941f838ac9a09524ff6981a0522d6ad1c618b739736c698120`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3452dfb107e1da19f81ecbb97210f5f70c355d02f77a24ca9a8363292548b028`  
		Last Modified: Thu, 05 Nov 2026 18:19:52 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine` - unknown; unknown

```console
$ docker pull memcached@sha256:b8452eafb8835ccc736e5d9c2a4320f629d75312023b368844e7fc93bf5fb07b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 KB (114777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c629d5528a2f229137bba4b294d4b616a253bdc7c6f74b0bcffc09ecf72cc6df`

```dockerfile
```

-	Layers:
	-	`sha256:b2e77d45a648424ee77149f83dea09e6c7c60d16c2c07de812112d6ab34040a8`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 94.2 KB (94246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5303052abb026f5dd4362670ea8b16adf463d868de6734a62241b451a35898b4`  
		Last Modified: Thu, 05 Nov 2026 18:19:51 GMT  
		Size: 20.5 KB (20531 bytes)  
		MIME: application/vnd.in-toto+json
