## `memcached:1-alpine3.25`

```console
$ docker pull memcached@sha256:89a4d04b1499e7044fbbb39724853b43dfb877d6717135a5502481de2e50a355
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
$ docker pull memcached@sha256:5f3f3f561ab9afe2bc54d1276498fa75c1549a9ca372df3524ca1e77a5490d9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6003193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:304adeaa3dd302ba226c3ef8e8e52adfb3a3bba38c731316df4940700d06b956`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:40:57 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:40:57 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:43:25 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:25 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:25 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:25 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:968c56c5c53a1d0ade80d61e365c22f1039d5ab43a504141f65ae0de790b3547`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70d6877f8d559d5531b2ecd1145ba24369af41a7c024798605f2001af16afd20`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 106.0 KB (106032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37080631b37dd8464f15e5a065b5d83818a298b0c3f67e72415816889bd77bd6`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 2.0 MB (2025724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1fd1518e84f59357956a55a1247b2e9a14ebb8d98097e69279c67f81e068470`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7682b9d6f3e502da0fcd67de74c4a19d950ce3fe052be452b1051e1023115f2c`  
		Last Modified: Mon, 14 Dec 2026 21:43:31 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:3549746acf56b6e71df4e6b2b4e13269e63805e8ff2085f7321463ad8263a353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.4 KB (115430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04d894b83fb817d220cae669abe2d0d09ee320fef29f003569615b762592b94d`

```dockerfile
```

-	Layers:
	-	`sha256:1223bd56c83fe22bf93a9ab852dd8f3b06cce3482d8d1be4c036c865f24113f9`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 94.9 KB (94899 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:428c7500512b4459088366fe8717078f8a00df2feeb0e1d2402b52438a8ee912`  
		Last Modified: Mon, 14 Dec 2026 21:43:30 GMT  
		Size: 20.5 KB (20531 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm variant v6

```console
$ docker pull memcached@sha256:159e4bc3a6721fd63eee9be46f1a03029e991e86a7618e3a59a133257576b5a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5657062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d603319c13bb51d9727a5178b334f07c837ddf90a5b1767d95328ec55b839e9f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:37:12 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:40:14 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:14 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:14 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:14 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:14 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:14 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:14 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:14 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c76c884e196ea99d35e564582f19e92fca82748ebb1d1d8237a271fde4a6b1a`  
		Last Modified: Mon, 14 Dec 2026 21:40:18 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d1e01962f6d8458863bdf15883b9d91064050b2f0353e7b38c4317e2902d780`  
		Last Modified: Mon, 14 Dec 2026 21:40:18 GMT  
		Size: 102.6 KB (102628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b28c6b515fd8ea3d71d903f40fce374bb6173be4c217eedac370bc38a604e2e`  
		Last Modified: Mon, 14 Dec 2026 21:40:18 GMT  
		Size: 2.0 MB (1974874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a8f64799f264be69ea750b3fb75681b38399830d56ab5ab351f31af6cd4007b`  
		Last Modified: Mon, 14 Dec 2026 21:40:18 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb8e06412d1d00519c691eaf780ef6dc7f4ab15491cbf6f921b5f906d608963d`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:28720a29c51d8e23b26679fbf456b8b1a156dd4de97e579875658d36ada32550
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 KB (20466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00366501563c6350e2a81d5e1f6925fa0ddde46b295e5aa5e8c8aa54c90e038e`

```dockerfile
```

-	Layers:
	-	`sha256:3f4e3b80417edbc393fd66af58d8434b64a17c8bcbb9ad0e92c2aa83fec483a3`  
		Last Modified: Mon, 14 Dec 2026 21:40:18 GMT  
		Size: 20.5 KB (20466 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f9a762510b968e574ba3a537e9669d4227e62edd68e7dada4f55528a4579035b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5314751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb4f291860e3fccc7b2ba6b456c7aa38f0c96aa2efe83fd6d6b9457e7fe728ec`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:36:53 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:39:47 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:47 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:47 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:47 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:47 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:47 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:47 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83fbacb19923d13cc8fc43502bb88d8bace961adee8ceafaf763d70e815a01fa`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148b4f7c263c6ea1716d7c74ca1dce8ea79f0ccefd63f9dbf61344b5243d6bbb`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 92.4 KB (92400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b64aff912ff696d545e70dc5acd7deccaf2842e38e2beb2eccf507be7aba4a2`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 1.9 MB (1935475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a281324335fe4650fa1c80f27f451f4ab388821846cf44d49059ac69cbaad10b`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d814f291d32b267ea2a438be153362a7959c57bd1116181f53d6495fe962328a`  
		Last Modified: Mon, 14 Dec 2026 21:39:53 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:ab490a3b82946ef73adbcf6929ef14c192e3f16ba75dccc98326cee196d10e3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.0 KB (114995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e2c18c084277b1975cba6423f35752ff2e2e24bbe61f87a5aa537d434f4e70d`

```dockerfile
```

-	Layers:
	-	`sha256:28a33f5f4993e8965f1cf5890abea46de5c2fece70e37bc8df2811083001a823`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 94.3 KB (94317 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89bf38c6fa5d7c5f186152e814401c62fbd121d0f43030bc94b62bb88d3f8029`  
		Last Modified: Mon, 14 Dec 2026 21:39:52 GMT  
		Size: 20.7 KB (20678 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:19af553436ab164533e2f21108a38c9c63763b6671d43c1d13fbed170ddc642b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6341633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37c13d6faaf201167598223bcbd52efd39aaf61b27a5241827986674e8139b2e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:13:58 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 02:13:58 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 02:16:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 02:16:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 02:16:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 02:16:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 02:16:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:16:42 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 02:16:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:16:42 GMT
USER memcache
# Wed, 16 Dec 2026 02:16:42 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 02:16:42 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d84b9f8259c2958a08d156ee2bdd8d80fcd37fd1c499493363e36f5a0a196d8`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 961.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635081b8964830751fb7d7d702a1dc1d3a40f201c0d155e555cccc56380dec88`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 121.9 KB (121865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90fb42808a22e9058cf4becd22888ab9483fd2c7c84d83107366ec077c689d3c`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 2.0 MB (2009198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9b927cffcc3eb98610f641e389c2795c85f4295a6264a001d7603d33e67dfd6`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f03e20d91edc25fd13f770b1e580ed9efc2042bc4e89127869a38a35407b7e90`  
		Last Modified: Wed, 16 Dec 2026 02:16:48 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:cb6d6db50388d3e04e2769a65e4f6d697ca9a9f7c55ea2f098a801da6aa33657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.1 KB (124085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4d3d3d98383047ddaa020444e873c7434e367f0e929fe03c6b45e5fba56bba4`

```dockerfile
```

-	Layers:
	-	`sha256:958e6072cd02eec93e36837ac3304716696fe2f756e2e59ef7e84d1de40e36c9`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 103.4 KB (103357 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18bcf6d5a85f705e4a3f49ad0ff6fc97efc0f8e26c5b1972cd7182c1410fdd5b`  
		Last Modified: Wed, 16 Dec 2026 02:16:47 GMT  
		Size: 20.7 KB (20728 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; 386

```console
$ docker pull memcached@sha256:28751506e7f30d74161733333523c9df0ff712ee81436d8fc558f72501da3575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5792209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9068f45caf3dabf34c3d4cd465ea4a8483f7988daed2aa4ef3fa303fa62eb75`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:17:36 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 01:17:37 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 01:20:19 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 01:20:19 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 01:20:19 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 01:20:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 01:20:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:20:19 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 01:20:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:20:19 GMT
USER memcache
# Wed, 16 Dec 2026 01:20:19 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 01:20:19 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e44eccc134a5b8a1a09560c471b4c24d1cf34378e59fd15bd394bde9d9671ea`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b3bf7e1c6722dccd25ad711c98bf0ae3ecf333a10a36b5d8283590fa37568`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 110.7 KB (110745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e00e58d3df7ea15744bd4ef6c035fb0168f048a7f97e0e622a22e12a4f0148a`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 2.0 MB (1983881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2893ebbae94340646154231acffd19210c92ab1ef2611f5c7772c3f4b5900511`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05352134886ae188bac89f03889c8550f8edee4153ed60ad596386a328892012`  
		Last Modified: Wed, 16 Dec 2026 01:20:25 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:3286f678e6be81ecbb5d54020506312b2196ed583eaa79cee052f8e7b4d0140b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.2 KB (124235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58c6cba5dbb92b6799c04a2c329f6e66f40908dce59bf8ed5575f6cbce062006`

```dockerfile
```

-	Layers:
	-	`sha256:ce8acbcb3fdd6944a5d9b785fd8a46ce26463b8e0ac84b895ec9b3d331109737`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 103.8 KB (103762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d699a7934c69f7144b14b96f0e59f9a882f96ab02af7eea4a04e3a99e2aaafe2`  
		Last Modified: Wed, 16 Dec 2026 01:20:24 GMT  
		Size: 20.5 KB (20473 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; ppc64le

```console
$ docker pull memcached@sha256:c4e856ff24576ab258cba0ecfdd509857c6d8d26d0dd6aeaa27f1f4ab52843fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6085086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcc42c280960d414af340d6f3654cbd2f2d2bc98f7ec23b5313ae8fd179eff4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:40:02 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:40:04 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:42:47 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:42:47 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:42:47 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:42:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:42:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:42:47 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:42:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:42:47 GMT
USER memcache
# Mon, 14 Dec 2026 21:42:47 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:42:47 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59962a3c8a87dc4ca472c9e54d926a76c40d9f616f35cc2fbba1448c09d7291e`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15499a1baa484cd5579801d99e388c791c3c1e623c6bc60e09576122472375c9`  
		Last Modified: Mon, 14 Dec 2026 21:42:55 GMT  
		Size: 126.3 KB (126264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5fbb7f93c3ba0116fef17c39b2d65ac59b16410817548c9f216c6c66edac2a8`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 2.1 MB (2120245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fb7a37fdf6400f18efdc242c52290e1a3681fd589c0b5a4592834e367ca44e8`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88fcba1632228fbe342018f4157df0da8017f378a93d9f7e1dd8f974dddd0090`  
		Last Modified: Mon, 14 Dec 2026 21:42:57 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:cbe82c5d761ac476da493388741940e5f7c6de38a46861a219927eadb24ec89e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a65b0e9e7716a5b90f5f9905e4c1496f1a3bd77adee8c6b8f98525a3a6eaf93`

```dockerfile
```

-	Layers:
	-	`sha256:9b145cce93b56c6ffe349cc46dd2988d49b6e24765ccadb614c775b4f5b0c70a`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 94.3 KB (94306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18db4176c54edf72e089f68c059c4aefab0935e2f1977e6f24de6ce6485c47ad`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; riscv64

```console
$ docker pull memcached@sha256:fb45ca984188e3ac72a037780dec83830d5e6cd09b5def20934f8ff6791bb713
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5829752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf9a0185c46c86a207be981bd3244da9ca2aabb23e26dd135a70568f09f8cfd4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 04:22:08 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Tue, 15 Dec 2026 04:22:12 GMT
RUN apk add --no-cache libsasl # buildkit
# Tue, 15 Dec 2026 15:16:23 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 15:16:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 15:16:23 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 15:16:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Tue, 15 Dec 2026 15:16:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 15:16:24 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 15:16:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 15:16:24 GMT
USER memcache
# Tue, 15 Dec 2026 15:16:24 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 15:16:24 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:615bf4258992e8fc390465f42b54e4949d0ae46aa27384c1ca0f09e8177d7a1b`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67034b8a5439529de0ce086bb1af9a467f2ded3338b0d5ee91325cd29906de5b`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 108.9 KB (108910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af90e10a13bc8582f287147a58203f600c14be34a78d54244aba3c2195bdc581`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 2.1 MB (2123492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9084b599380d7f91a60601e03509c8e05f7447f5c0ba202c60670ef2ac0f562`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96f5f2754eb2262937166d4e63b7d7aa0a1920ccd562818f0453e2e9f28090d7`  
		Last Modified: Tue, 15 Dec 2026 15:16:49 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:9ba4fa6726d14d3e59910e7e891b71819befb901c3c6f7ae5a97b035be825236
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 KB (114907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b002be3f9917c3b87160eefa8034f5cd9c96cd468312187082bfed038e5a4cb`

```dockerfile
```

-	Layers:
	-	`sha256:3505b30e50540d798e13304fa466715df5af1a7bdfc9dbced3660850e26b0584`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 94.3 KB (94302 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b643f5fc377aa0b184fe20f8d05dc65c2f9fbb1e2e6e7d3c9691e84cd46cd4c`  
		Last Modified: Tue, 15 Dec 2026 15:16:48 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; s390x

```console
$ docker pull memcached@sha256:f94466d28046d2dc2509e747a0849182266e320e047978b4133f1d96d56b2ae7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5910086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80035051c4c87241e0d75df7c8f8e2bc678280f1ade0e35d11493de4bc1e1963`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:22:59 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 03:22:59 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 03:26:07 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 03:26:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 03:26:07 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 03:26:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 03:26:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:26:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 03:26:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:26:08 GMT
USER memcache
# Wed, 16 Dec 2026 03:26:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 03:26:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:538c0016809404cbea9963ec20a2a49cb97bf7a5e0757d758f45177d2d2cda7c`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b456ed8ae92c9b20e18890e28f12107b3cf54abbb27669c173f7e7e966371e1`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 114.3 KB (114310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3369674881d200b839d3fd956771051b3e4a2cc7b47662c220ca8e5020ac4a50`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 2.1 MB (2061370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c40ae918b7f80da3d949b87c00dff1bd6aa337f1ea2fbf94773136a2285b5c09`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d53f82261d8b9218290871b8d4ec913ab1706b1b223fe3586d0e3256c99f67e`  
		Last Modified: Wed, 16 Dec 2026 03:26:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:a85bedf58d3d1985176ff5c9a68387902b97c592c8cb7ba26ee199afeb3bb0a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.7 KB (123735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad9089a2dc178f6443dc14c6c5c9e8c91175956e7a747e8a31068cf47158a861`

```dockerfile
```

-	Layers:
	-	`sha256:6740fb2d23aa342114aeb1e4853a43c11dbc0b24306702b00c373d62ba3f82da`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 103.2 KB (103204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de65bc114397e053641ddefea2ea6c031681344f67608bd59a9d411da1b7b7bf`  
		Last Modified: Wed, 16 Dec 2026 03:26:19 GMT  
		Size: 20.5 KB (20531 bytes)  
		MIME: application/vnd.in-toto+json
