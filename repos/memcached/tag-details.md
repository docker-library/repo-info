<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `memcached`

-	[`memcached:1`](#memcached1)
-	[`memcached:1-alpine`](#memcached1-alpine)
-	[`memcached:1-alpine3.25`](#memcached1-alpine325)
-	[`memcached:1-trixie`](#memcached1-trixie)
-	[`memcached:1.6`](#memcached16)
-	[`memcached:1.6-alpine`](#memcached16-alpine)
-	[`memcached:1.6-alpine3.25`](#memcached16-alpine325)
-	[`memcached:1.6-trixie`](#memcached16-trixie)
-	[`memcached:1.6.46`](#memcached1646)
-	[`memcached:1.6.46-alpine`](#memcached1646-alpine)
-	[`memcached:1.6.46-alpine3.25`](#memcached1646-alpine325)
-	[`memcached:1.6.46-trixie`](#memcached1646-trixie)
-	[`memcached:alpine`](#memcachedalpine)
-	[`memcached:alpine3.25`](#memcachedalpine325)
-	[`memcached:latest`](#memcachedlatest)
-	[`memcached:trixie`](#memcachedtrixie)

## `memcached:1`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:1` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json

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

## `memcached:1-trixie`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:1-trixie` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:1.6` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6-alpine`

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

### `memcached:1.6-alpine` - linux; amd64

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm variant v6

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm variant v7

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm64 variant v8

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; 386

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; ppc64le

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; riscv64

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; s390x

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

### `memcached:1.6-alpine` - unknown; unknown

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

## `memcached:1.6-alpine3.25`

```console
$ docker pull memcached@sha256:c69e64741ab52b79f10f6a616207b90b4f9e7d2197f7a542a4bf388d3498ae84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1.6-alpine3.25` - linux; amd64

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; 386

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

## `memcached:1.6-trixie`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:1.6-trixie` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6.46`

```console
$ docker pull memcached@sha256:865a90fef2cf1ed1ddfe3c98bd4ac120b6d160a1c7ffaf35ee1ef2cd7c882947
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1.6.46` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.46` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.46` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.46` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6.46-alpine`

```console
$ docker pull memcached@sha256:c69e64741ab52b79f10f6a616207b90b4f9e7d2197f7a542a4bf388d3498ae84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1.6.46-alpine` - linux; amd64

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

### `memcached:1.6.46-alpine` - unknown; unknown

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

### `memcached:1.6.46-alpine` - linux; 386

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

### `memcached:1.6.46-alpine` - unknown; unknown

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

## `memcached:1.6.46-alpine3.25`

```console
$ docker pull memcached@sha256:c69e64741ab52b79f10f6a616207b90b4f9e7d2197f7a542a4bf388d3498ae84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1.6.46-alpine3.25` - linux; amd64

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

### `memcached:1.6.46-alpine3.25` - unknown; unknown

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

### `memcached:1.6.46-alpine3.25` - linux; 386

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

### `memcached:1.6.46-alpine3.25` - unknown; unknown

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

## `memcached:1.6.46-trixie`

```console
$ docker pull memcached@sha256:865a90fef2cf1ed1ddfe3c98bd4ac120b6d160a1c7ffaf35ee1ef2cd7c882947
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:1.6.46-trixie` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.46-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.46-trixie` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.46-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:alpine`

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

### `memcached:alpine` - linux; amd64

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm variant v6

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm variant v7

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm64 variant v8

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; 386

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; ppc64le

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; riscv64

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; s390x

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

### `memcached:alpine` - unknown; unknown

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

## `memcached:alpine3.25`

```console
$ docker pull memcached@sha256:c69e64741ab52b79f10f6a616207b90b4f9e7d2197f7a542a4bf388d3498ae84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `memcached:alpine3.25` - linux; amd64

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; 386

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

### `memcached:alpine3.25` - unknown; unknown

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

## `memcached:latest`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:latest` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:trixie`

```console
$ docker pull memcached@sha256:684b805993449b800d4a822c4998a72dee4f804861fbe3fa8fa67373b87d106a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `memcached:trixie` - linux; amd64

```console
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:4d226c82cfe815654edc4d354f7dc1f38873e292ed630c6eae1341ef14eb343e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.4 MB (30371831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26fd76db1983d5df871ab3582fd7fdf51d61f589fc4a8c6bdcf69b34bbc79f4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:27 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:19:23 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:19:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:19:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:19:23 GMT
USER memcache
# Tue, 24 Nov 2026 04:19:23 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:19:23 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de84ad85375fadbf262b34555c4c39d9bb50822a1ac1bb04cec119e121b6cc3`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39e45a430d0b5f27b5633114caf0bb83a80f2dfc7848782e7e43a008b68f47a`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 144.2 KB (144216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbf09efd4f198ee508ae029f1d5f09aeacd6c0962be1a8b5ea6fbd1d22a5731`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.2 MB (2217318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935c63fbe975a2d45a37e111bf38d5aa90af14c6301027cad7d3327371eaae67`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed24eaba3090623a0abf9b4ba38d0625cff30c303615b40ed4ce81e15f3f56a`  
		Last Modified: Tue, 24 Nov 2026 04:19:30 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cb2db107084a5a4e4ab6898e02bd5ba4e33270e9f6050ec08e68597cc7423a7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:450652d608ed0ebbf91af165b42ee98bc744da0886718640cfb74fd81baecdb5`

```dockerfile
```

-	Layers:
	-	`sha256:4c56bf882e3abe1bfd47cf51227311975dfc290a9e598c9ab74613748a981db7`  
		Last Modified: Tue, 24 Nov 2026 04:19:29 GMT  
		Size: 2.0 MB (2017363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0528874a81d19320859e6247b9008ee21f466901ae8210af9572200448fe535c`  
		Last Modified: Tue, 24 Nov 2026 04:19:28 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:a5fd6fd86c1707258994a0a07d8eeb10e88a26d95404ce755a4086514e8a46c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.6 MB (28571022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d9efb8ac63455bd86de6fca490cc9c51af22b922d575b52893008dc55ff68f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:23 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:20:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:23:34 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:23:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:23:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:23:34 GMT
USER memcache
# Tue, 24 Nov 2026 04:23:34 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:23:34 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d3d4939d505a4eb291e6eef8741d5e6d0aad1a5b2ec9082664a5c51eed5e4d2`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c217e4f7532ded47acf6f216b8147775b535ad23e673c7d0e7622c1dfbb6068`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5b8326956023a7158d34b9ff51b101ba64b8cc03ac5de98a7f6f606619af44`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.2 MB (2171635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2312ddcadb30db35a11cb7e7ffeacf410b5d65352b6279af98a84a25a6a505e8`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 279.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aaad43af101a34b97ccc6c28daed4f77ca21d6fab63aad46ed739fa2fe87cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:41 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:901c9b64b1ea4df1499fc53d6d38daab7de35f9c0174e27a98aeda8140ef9a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3347239ceb9172f456af63c3bacab9c26e435477cd09a014437f23c7ad9c2f83`

```dockerfile
```

-	Layers:
	-	`sha256:7683511c775cc01fae4a4d2ecd26029ffdb38ac25f41a164850edae6a2557d55`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 2.0 MB (2015820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3f224cf80aaa6029537bc9d2c738535717445297f11e10fd0a1670a12acf4cd`  
		Last Modified: Tue, 24 Nov 2026 04:23:40 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:7709768464d1cc6f0e479ec041f850bbe184fb2d370723279c6c4d8b402bc596
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32619979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee94eec995221f69917c2d228d4fcdaeb18b6a7d2213c39d345a38753fe576b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:17:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:17:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:20:50 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:20:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:20:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:20:50 GMT
USER memcache
# Tue, 24 Nov 2026 04:20:50 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:20:50 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7902eb59939e1f19c15d25fbb66645c804f883de9c87baf0d296a8495e65cd95`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9788e82f93faf159906b9ff1e3dee987cc6149f53f8d5e119c5a80f95a238b9d`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 153.6 KB (153566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6115c6225774ddb0011f2b48a26d62a10c0c3dd53a903cd886813782fc9e050`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.3 MB (2266865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51998e6e9845ade47961c0a76eb6410eb156fb5c58a7884f8b756efa4b8d2691`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7572149e7deb55a79454a5df6f78505cd8be9267da94e1fca06d425b2e663a49`  
		Last Modified: Tue, 24 Nov 2026 04:20:58 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:2e809e42f0c09a4bdeb85d9d5b398a155cab44871188f43d5111ae2b468ebb39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe8f00ef02677696fc40dd417939b36e2cb6b4a2a5b568e3722af4fb796fdb`

```dockerfile
```

-	Layers:
	-	`sha256:0b3ff4b198fb07f24a5fbe4e599ed6cb035d90d359a5f002db693c26ff57c364`  
		Last Modified: Tue, 24 Nov 2026 04:20:57 GMT  
		Size: 2.0 MB (2014668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a17a96496c44ec4e764a849e0e7d886d06356d2cc88fd89d5bc87882e1074452`  
		Last Modified: Tue, 24 Nov 2026 04:20:56 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:a602390d6aa03f00e8de8289d9ec867ab894d81996f26458eba0ea75b6cbcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36224406 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd6865b6573bafa76b53145da202779723af72cf6729aad843c116ab4a096d4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:28:44 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:28:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:32:00 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:32:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:32:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:32:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:32:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:32:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b988998d1b2874de4249dfedaddcd2c7162040443b9397ca859c2e9c5a944c7c`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c623467254ea58a849bdfbe68cd1e8ffc0ffbb5cd141f38b781982dbef0a9544`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 170.4 KB (170436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458076179cacbf351db857493f15543be474e6a515306f9e136c740f9403494b`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.4 MB (2399820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e22ddec44426a7040b184a662eefe70fa01bb710fd2aac11241bd723cbdb06`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29cc6f28b0dbc96b7925f467d55b572e512cd19c7fc74b02eaf4919cd102bdbe`  
		Last Modified: Tue, 24 Nov 2026 04:32:15 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:cc399a264ddebdcb81cba43c36356608e501d7faa5da95807473a1f51dbbc04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ef950347a24ea78081b2fa78b6ae0c3a8b563870b21da47c992c5eefc2ebc4d`

```dockerfile
```

-	Layers:
	-	`sha256:ffae7d1fd6c1477cccd326e8c8eb5b166a5638df50a7e9237c0366cb6447e2a9`  
		Last Modified: Tue, 24 Nov 2026 04:32:14 GMT  
		Size: 2.0 MB (2017961 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbe12c2390e8c6e01fdb916debdc7bb7d0e2ed7838f7eb690308bac4bce00492`  
		Last Modified: Tue, 24 Nov 2026 04:32:13 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:a72cdc16790776d51120b22dbffdc3886255ed56c0b90bc13eb9184c14310780
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.7 MB (30681702 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad65519ea29ed26ec822a0311c84b1de592af7c2a952c2e0685cd8ae1c1d15c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:45:34 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Wed, 25 Nov 2026 01:46:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_VERSION=1.6.45
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Wed, 25 Nov 2026 02:19:07 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Wed, 25 Nov 2026 02:19:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Wed, 25 Nov 2026 02:19:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 02:19:08 GMT
USER memcache
# Wed, 25 Nov 2026 02:19:08 GMT
EXPOSE map[11211/tcp:{}]
# Wed, 25 Nov 2026 02:19:08 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d82221534e39b0cd3ddea28c8982254cd5db77540dea35805149cc3e370ff31`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39173649c751debe7a16c7152d007020c222c533cd57fe3a821a4c344c490320`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 133.2 KB (133157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed70f7b7b5c56f63b2c0210cbcb0d58e6a0cc3633683ccf7b9fcb194958b6126`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 2.2 MB (2213382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451930ad5f9c210de25e35f4af1aed95fd4b12ba196abec22accaa73b9096fc1`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 284.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd6419dd06a1b6ffbb7b466732d9a9854342e23273dc8bf9661e027e77ce8c8`  
		Last Modified: Wed, 25 Nov 2026 02:19:56 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:28e061d6e836dccc1f0ba502b27bb128c51bb1ac12810aa7489d0001fc635e0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a2193466244e58106e3478b34c13f04f7490f7b4d255a6edb1911e59ea20a83`

```dockerfile
```

-	Layers:
	-	`sha256:362eec74f446f16459c6c323c9239ce89ea4c0d1b1b28504ac141fa8a5552f1a`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 2.0 MB (2008324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:603fd0f75820dea24c9ae4438a7f3b77311cad050c6cbf98ea814d5fbf858f10`  
		Last Modified: Wed, 25 Nov 2026 02:19:55 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; s390x

```console
$ docker pull memcached@sha256:c852c5c28658f370cf37ac10efba5c9b7047185e74f90246152e7b4c82a83aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32353544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a45ed8632134c8f6f86175931619773cdeeb9e2cea010d2128b881a6b027ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:50 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 24 Nov 2026 04:14:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_VERSION=1.6.45
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.45.tar.gz
# Tue, 24 Nov 2026 04:18:02 GMT
ENV MEMCACHED_SHA1=45038980ea7045a548b9b5b5125ef7116312a768
# Tue, 24 Nov 2026 04:18:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 24 Nov 2026 04:18:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:18:02 GMT
USER memcache
# Tue, 24 Nov 2026 04:18:02 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 24 Nov 2026 04:18:02 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efb5016c1afd5253a936969a911e3dbab7a821f675212d1c1c569f93023def21`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7da0937adaa4ab0c50c92e4b07e1a949e0655c13fb31e1e96245b35c5d2e375b`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6953046d4ff4e9ecbefca45a625454ed8b4f877e8f8b7a85611b18af91822bee`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.3 MB (2301435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ee6cd434db1da5b791317d28d6d9ab1d62dd6fdbbc2ffd869712e14f213bdc`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c46ef951baf02c8413ab6a048c4a93b506cfc35dff327b0f0387a6c3a85675`  
		Last Modified: Tue, 24 Nov 2026 04:18:14 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:4b5d733add0e62e1d90af1ec9a58d85fc7162edbf56b1f05d82ebcbac6a752ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06b71ce63543d6ac99be2a14331d132b3e99c1cad98d9b5ae05fb43b97a737c1`

```dockerfile
```

-	Layers:
	-	`sha256:90d804415da022e4e3d17368956b1ea941062af76442c10e385906539e31c940`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 2.0 MB (2015797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44773aca08302f9f9aa5a1d323c27c169116d9bf6134c6ebffbc0dd7d31fbb3e`  
		Last Modified: Tue, 24 Nov 2026 04:18:13 GMT  
		Size: 22.2 KB (22152 bytes)  
		MIME: application/vnd.in-toto+json
