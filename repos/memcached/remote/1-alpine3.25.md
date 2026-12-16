## `memcached:1-alpine3.25`

```console
$ docker pull memcached@sha256:6cddaa7796e9322de7ca2778b48ed7878c51b6514acaa68773f3282a75c76f32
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
$ docker pull memcached@sha256:b1b75797dad91ff5b3b95b65e84886451a3433ddb28897ea7538dcb23d3919d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6006928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c3c68a35c75f00dec78fd583b9180fbe0df74c54ab1de54d3baaf7b2a49e398`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:11 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 02:14:11 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 02:16:45 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 02:16:45 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 02:16:45 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 02:16:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 02:16:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:16:45 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 02:16:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:16:45 GMT
USER memcache
# Wed, 16 Dec 2026 02:16:45 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 02:16:45 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8d1a106fbcfa38c9d695eb274721ea4c512671b9882e897f6058403a64f5b04`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 958.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15164b13415da5848ae025df7302425562e1ed8f7a984950e1d8373cf1c1862f`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 106.0 KB (106027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fcafd24c11e7c60d94ecbdfc03fd1f487357fb47f61fced748e6ba84f97e9ea`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 2.0 MB (2025726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7db2323aec26892a6b1d084ee7f3eace1fd8e33f8eb81b0e2b05a7172e54f19d`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 278.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d738c8ce14a90cda1fd45ff06a757b8f46cfb3e8db253871bd5c495d303b1d9`  
		Last Modified: Wed, 16 Dec 2026 02:16:51 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:c62a92049244fc5d54bdc1d15d848374f44b5eb6243f3427a0b1da5db9235a67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.4 KB (124409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a6a7a1de392b1951936f732a4d3c78c671b3d3c360d88975551fa782a9c072b`

```dockerfile
```

-	Layers:
	-	`sha256:542ddf0ed8d5d39b53048f8cbbe882a8fbedb70a23e7d057b53d39b26bf4fec7`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 103.9 KB (103879 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc2ec1ea4df676e4b8cb1bf766dd43e64cde9478fea396537657ec0114b83669`  
		Last Modified: Wed, 16 Dec 2026 02:16:50 GMT  
		Size: 20.5 KB (20530 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm variant v6

```console
$ docker pull memcached@sha256:498552b0fe0dd2a6ad3aa90802901360a479de87e10f3fb6d85b6dc312f0f958
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5658264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b424b9df7ec2bd478cef4ab7774f914680ade647a35e992a6b484ce45f180df8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:33 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 02:17:33 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 02:20:35 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 02:20:35 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 02:20:35 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 02:20:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 02:20:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:20:35 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 02:20:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:20:35 GMT
USER memcache
# Wed, 16 Dec 2026 02:20:35 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 02:20:35 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1d62ceb6a8f3300241a903a98d200804e5868e10a452ccc073e450d7723d2fe`  
		Last Modified: Wed, 16 Dec 2026 02:20:38 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:860de036dcaddcfba04d171eb255c731ad417a571e65e6b21bcc0aea4072aa8c`  
		Last Modified: Wed, 16 Dec 2026 02:20:38 GMT  
		Size: 102.6 KB (102608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89cf16463cde900f131086a05fd17766bf7aac712f3024114ba22dbd29b5eb74`  
		Last Modified: Wed, 16 Dec 2026 02:20:39 GMT  
		Size: 2.0 MB (1974862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:080aeea958a3068d8842b5a85c268a87d7bc6d72861012ad55cfbd8b80dc97e4`  
		Last Modified: Wed, 16 Dec 2026 02:20:39 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96ba82aceef85fa9c5cd96d856633a1113d51ee4bb5975773ef44f2187e0384`  
		Last Modified: Wed, 16 Dec 2026 02:20:40 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:f97bb85e2efcd5cfbf4eb8583ee1792440887e91c35f87785f67c5f2f5c67deb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 KB (20467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9022b25a74a3a5c634629253316b13a893a0c9344938dfc72fb7684d600b6c90`

```dockerfile
```

-	Layers:
	-	`sha256:af70c123773f862919178cbdd804d9fed7bda288710d7de904ff02d2aa4118b4`  
		Last Modified: Wed, 16 Dec 2026 02:20:38 GMT  
		Size: 20.5 KB (20467 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; arm variant v7

```console
$ docker pull memcached@sha256:b27be7593df0a89aa3cbc2ab0934440c9d0c512a73e8443a88334b0c4488e72a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5315751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ec8e29af32ec9e8e3a2b4a96a9978a0b85e4ee278c0d7ad1427983c75a10c55`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:16:57 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 02:16:58 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 02:19:50 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 02:19:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 02:19:50 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 02:19:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 02:19:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:19:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 02:19:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:19:50 GMT
USER memcache
# Wed, 16 Dec 2026 02:19:50 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 02:19:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c39e063f22a6b91f176d643e845afa177e837e3d3d00cd6fe482bb4d961fbd37`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
		Size: 957.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38517173ba7415e9de7f732d3b054608f4f2df15e1e265cd612b2a957715bc69`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
		Size: 92.4 KB (92402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:839d025678cc03fec623ed106fe2fbdbc04b3368ecebcdbc866c9d5062552735`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
		Size: 1.9 MB (1935467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc06cb5dd3fe844a173b97fd908fe8667c8421491e2fd6c2741ad4060a48248b`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0531ec9e622fcd6f0aaee9f043ef98be61e7183a51b16aee7da9ae1f068caa2`  
		Last Modified: Wed, 16 Dec 2026 02:19:57 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:af9c47e204a588efd739cfe21d14c6b0d3d434d83372fe0e99be115e772c91dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.0 KB (123951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ffa2e6c2e7f7f7975283fbc0db521c871fe67b8119fed153dd55468c2d9965d`

```dockerfile
```

-	Layers:
	-	`sha256:d0de36d6d9d71652a0fb1d3d23b7b8c424805420f802a573be470abddfebe56e`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
		Size: 103.3 KB (103273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c886c9706631dff6427fc6435f498580765e33d98f1e4fa293eaeddb3c2e1b37`  
		Last Modified: Wed, 16 Dec 2026 02:19:56 GMT  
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
$ docker pull memcached@sha256:a840c19ab0889c63e244b3fc99c78c4bb31c33531a2278971a1a024b65daf46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6086485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:520159299b6f1f7714d98947f728a7bf10703ed8fd0a37b859f72ff2727a25e2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:29:36 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 02:29:37 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 02:42:59 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 02:42:59 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 02:42:59 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 02:42:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 02:43:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:43:00 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 02:43:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:43:00 GMT
USER memcache
# Wed, 16 Dec 2026 02:43:00 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 02:43:00 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d23aa6c8fcd81142660bd865790c5c7370c07f559471fbca645660f00c2846`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 962.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19dba8af7efcd714ad6560ff091677a7504bcb75fc7d4d6e782c043e97020562`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 126.3 KB (126268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad81526a2ce1d197c24e5b59bf90c543723faa1caa3a02877163ae3d6a864950`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 2.1 MB (2120271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d5e335cb55ff007986466045d6d6a0c0774df94f535c265ce7e451f0c204595`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0944833afff88833dcb2c7e02a10e53dcf588ac282bcb81b24b282880e58fe9`  
		Last Modified: Wed, 16 Dec 2026 02:43:10 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:07205a974b14bfbb4c750f9105e71225711a1a5aa22c6445fc32a793245f31ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.9 KB (123915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0704ccf7a2ddafedf6e260286bd8f818aa78a95651e876435d9c894020c97e5b`

```dockerfile
```

-	Layers:
	-	`sha256:2361aa9cb1c67c53f6a20746a51ac9e9c1ca105def4653dc1a2505d8140ff3ab`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 103.3 KB (103310 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58ab946a638d5fd43b95e188c86a2ad7f4509ffc85b2fb34a8bccf04737ad02f`  
		Last Modified: Wed, 16 Dec 2026 02:43:09 GMT  
		Size: 20.6 KB (20605 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-alpine3.25` - linux; riscv64

```console
$ docker pull memcached@sha256:3ddd9486b98294eadeaa2f6442815ea1e10fd7641f69e5976134ec1bc49fa833
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5832982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b1279535d24b5c5829d53904c771e15430cd9e5367a976286431068577a3fb1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 15:56:27 GMT
RUN set -eux; 	addgroup -g 11211 memcache; 	adduser -D -u 11211 -G memcache memcache # buildkit
# Wed, 16 Dec 2026 15:56:30 GMT
RUN apk add --no-cache libsasl # buildkit
# Wed, 16 Dec 2026 16:10:20 GMT
ENV MEMCACHED_VERSION=1.6.47
# Wed, 16 Dec 2026 16:10:20 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Wed, 16 Dec 2026 16:10:20 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Wed, 16 Dec 2026 16:10:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		ca-certificates 		coreutils 		cyrus-sasl-dev 		dpkg-dev dpkg 		gcc 		libc-dev 		libevent-dev 		linux-headers 		make 		openssl 		openssl-dev 		perl 		perl-io-socket-ssl 		perl-utils 	; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		make test PARALLEL="$nproc" || make test; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .memcached-rundeps $runDeps; 	apk del --no-network .build-deps; 		memcached -V # buildkit
# Wed, 16 Dec 2026 16:10:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 16:10:20 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 16 Dec 2026 16:10:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 16:10:20 GMT
USER memcache
# Wed, 16 Dec 2026 16:10:20 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 16 Dec 2026 16:10:20 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db59050149227a6408e00bab1b1092bd6b9aad6e17d9c5528b38a13c6321403d`  
		Last Modified: Wed, 16 Dec 2026 16:10:46 GMT  
		Size: 959.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:946c894f45b36b80d90d9dc2df89960d577343d6d642d769049497fb8e293ee1`  
		Last Modified: Wed, 16 Dec 2026 16:10:46 GMT  
		Size: 108.9 KB (108904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd489d94d2776c0aba3d227e25613450db4a303c61c53be31200d148268b0be9`  
		Last Modified: Wed, 16 Dec 2026 16:10:47 GMT  
		Size: 2.1 MB (2123461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c554d9169727f29b087dfed60aadd593dfbc0ae55e666e96e93f2a037c68b1d`  
		Last Modified: Wed, 16 Dec 2026 16:10:47 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d45ec71b039219da40b5e7dd517bed7d37fbd9815ffec38557564ec36da749d5`  
		Last Modified: Wed, 16 Dec 2026 16:10:48 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-alpine3.25` - unknown; unknown

```console
$ docker pull memcached@sha256:2e4b37af66680c931cec55611a900e1771a05134976c34b70cb9aa4f3d6f0771
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.9 KB (123911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ba25c05aba3386d3b72f47592c8e7b80aa05921584b6c9ce2f1940f8506edf`

```dockerfile
```

-	Layers:
	-	`sha256:a0d8fbccedeac8e13707cb57633d0127f750fdccdeec1cc9260db14a4c5a008b`  
		Last Modified: Wed, 16 Dec 2026 16:10:47 GMT  
		Size: 103.3 KB (103306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:435a23eb7bbc9e5465d331aebcc68819a98cc74871f0206fe2d33180fc0e2211`  
		Last Modified: Wed, 16 Dec 2026 16:10:47 GMT  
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
