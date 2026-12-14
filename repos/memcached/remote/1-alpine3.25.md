## `memcached:1-alpine3.25`

```console
$ docker pull memcached@sha256:2c7c135c460a28e92c5769ad7558d1a503f5c177dc8a3207f275ad0fb18e3599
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
$ docker pull memcached@sha256:060f8b8e41a75c11701a70c046806ae20b471406a996143891e2458f365d03f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6337758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de3d1bf9da1a630a11e5de8942b2298e290c0a51411a10dbcd02a4bd9f58d451`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:36:53 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:36:53 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:39:37 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:37 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:37 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:37 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:37 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:37 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:37 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:532a35e66cc04f3fa3e8dcc29536bf687c85f363bc9e2358c91e5be36dc3e283`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e23d3a44af3c20fb3ab227b4dba47cf0a16b7039c6fa750a2d3cc8a3cd969844`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 121.9 KB (121883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a6a39d4e1d242f4fb457bca72022ecc1c146625fb0a8d970e629b1250d608e`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 2.0 MB (2009199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5799803e92a29ed5960634b4f792a7e0fc01e6225a8bdc8c9c30f602092adce1`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75bb8888e156fdc9ac3d9b32f0cd88fd9f12899a0f1922364037aab99ce0dd7f`  
		Last Modified: Mon, 14 Dec 2026 21:39:43 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:8f52c90a0bb24e79f3ee089aa62a498a447b30ca669c231d75f18a023ea0a1cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 KB (115081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b9bd6387f957c9c1a724ea79538d17d32ea55373f7d1c13d90060ed4d88c8cf`

```dockerfile
```

-	Layers:
	-	`sha256:3a4a27d917adeeae42d7ed0bdc74ff9d7705a0622c79e6c21ee5e9e143a653da`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 94.4 KB (94353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c97328ffb4567dc2fe4e50904ae83b9b116dbe1a4f606a3afe9698a00a7a4495`  
		Last Modified: Mon, 14 Dec 2026 21:39:42 GMT  
		Size: 20.7 KB (20728 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; 386

```console
$ docker pull memcached@sha256:955e29c618a1d41961ec380938e4325ac0a420109ea00aca3c513fee7720957d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5789954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b84da5ffe864cea4972b54095c7ba463b9d370bfb6c6e1d958e5579a0eee9668`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:37:22 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:37:23 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:40:05 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:05 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:05 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:05 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:05 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:05 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:05 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:311af33759a2b9995624abb1ff8b9b29d7c17065eea58efa1883c4dd518cb83d`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 960.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85781446800c10c32a67ac3238adb6adfc3ee36f435362d5f32e72c360cd4326`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 110.8 KB (110751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91eabae8cb2294fba258b80e7d60a7323e18287fe9d079c623f811beb147dedd`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (1983890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de9fbf4e5b0652e6a0f8b53f5c5539f439a9e65f8d641eb8e7c122ee285bfcb3`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75778f42d105919d5772dcffc96e280be949e3e788de5534bfd9177b300d12dd`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:270a643d3e5222f3303fb5c33bd42049c5ba17d611517fc0a7f01533d68c3def
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.3 KB (115324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b19ca4325e2c70d56a675cc95029623c1639d1e71cb7e7f32b9f57bf094d700`

```dockerfile
```

-	Layers:
	-	`sha256:219418b32e922a4b5dbff0f6c0a78fb8aa1d56a787f4b71408f4071c24c2ea68`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 94.9 KB (94854 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06b50e3485ecc2391c93607961fa59e4ba80458d71183c6c3505b0ffa2040b04`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 20.5 KB (20470 bytes)  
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
$ docker pull memcached@sha256:eab5b6b5ef212f73b0d7d108fe42fee5bcee6e55b4d61e4f64435f7be58dca4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5906460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbc1977f2f2a07b86ca257168d2694e7c82fae12406640dc3994ccd20c720d18`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:37:17 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Mon, 14 Dec 2026 21:37:18 GMT
RUN apk add --no-cache libsasl # buildkit
# Mon, 14 Dec 2026 21:40:18 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:18 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:18 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:18 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:18 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:18 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:18 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:18 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0976d0d2447e85f4b8d33945e94ba8a1e4e3841d58d96be185843f286ce64fa4`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e8f23b43ab3ebfdbbe867666858939eaa63f6f04e5d295d7e7399a9bbc01795`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 114.3 KB (114328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b753200824dcfc5b1dafbe949ec4f70c089ac6ef49032507c3e9c26f9fd34ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 2.1 MB (2061368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7658dcef636c54cf6d1eba7207c1b255934859ea05b6898422bb540c23c4cbd`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:424f127d5de1762025c4d4cf6eef2e48a8d7f9c3b65a3532946544d5e01530c2`  
		Last Modified: Mon, 14 Dec 2026 21:40:27 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:001649b7c489f1845285093235db17c8365681abfedc7ee4c1a4dfdd9e4e8689
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.8 KB (114779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33c2f39b4c4a3720f046ee3337056802f1e372cb7d41e94eab5d76e39871a549`

```dockerfile
```

-	Layers:
	-	`sha256:5a8b04ad9a911d748bcd1b13dac9706dd27899331d54676a1196a1ef9f9e17bd`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 94.2 KB (94248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8273d1645b36efe7c11131e39fbf53ac20bdb51e0f553e2c7d1fd01873246ddb`  
		Last Modified: Mon, 14 Dec 2026 21:40:26 GMT  
		Size: 20.5 KB (20531 bytes)  
		MIME: application/vnd.in-toto+json
