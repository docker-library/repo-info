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
-	[`memcached:1.6.47`](#memcached1647)
-	[`memcached:1.6.47-alpine`](#memcached1647-alpine)
-	[`memcached:1.6.47-alpine3.25`](#memcached1647-alpine325)
-	[`memcached:1.6.47-trixie`](#memcached1647-trixie)
-	[`memcached:alpine`](#memcachedalpine)
-	[`memcached:alpine3.25`](#memcachedalpine325)
-	[`memcached:latest`](#memcachedlatest)
-	[`memcached:trixie`](#memcachedtrixie)

## `memcached:1`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1-alpine`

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

### `memcached:1-alpine` - linux; amd64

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; arm variant v6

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; arm variant v7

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; arm64 variant v8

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; 386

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; ppc64le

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; riscv64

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

### `memcached:1-alpine` - unknown; unknown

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

### `memcached:1-alpine` - linux; s390x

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

### `memcached:1-alpine` - unknown; unknown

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

## `memcached:1-trixie`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6-alpine`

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

### `memcached:1.6-alpine` - linux; amd64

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm variant v6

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm variant v7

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; arm64 variant v8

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; 386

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; ppc64le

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; riscv64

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

### `memcached:1.6-alpine` - unknown; unknown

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

### `memcached:1.6-alpine` - linux; s390x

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

### `memcached:1.6-alpine` - unknown; unknown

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

## `memcached:1.6-alpine3.25`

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

### `memcached:1.6-alpine3.25` - linux; amd64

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; arm variant v6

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; arm variant v7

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; arm64 variant v8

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; 386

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; ppc64le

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; riscv64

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

### `memcached:1.6-alpine3.25` - linux; s390x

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

### `memcached:1.6-alpine3.25` - unknown; unknown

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

## `memcached:1.6-trixie`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6.47`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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

### `memcached:1.6.47` - linux; amd64

```console
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6.47-alpine`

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

### `memcached:1.6.47-alpine` - linux; amd64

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; arm variant v6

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; arm variant v7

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; arm64 variant v8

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; 386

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; ppc64le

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; riscv64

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

### `memcached:1.6.47-alpine` - linux; s390x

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

### `memcached:1.6.47-alpine` - unknown; unknown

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

## `memcached:1.6.47-alpine3.25`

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

### `memcached:1.6.47-alpine3.25` - linux; amd64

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; arm variant v6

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; arm variant v7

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; arm64 variant v8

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; 386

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; ppc64le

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; riscv64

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

### `memcached:1.6.47-alpine3.25` - linux; s390x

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

### `memcached:1.6.47-alpine3.25` - unknown; unknown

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

## `memcached:1.6.47-trixie`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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

### `memcached:1.6.47-trixie` - linux; amd64

```console
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:alpine`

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

### `memcached:alpine` - linux; amd64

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm variant v6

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm variant v7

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; arm64 variant v8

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; 386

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; ppc64le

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; riscv64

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

### `memcached:alpine` - unknown; unknown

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

### `memcached:alpine` - linux; s390x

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

### `memcached:alpine` - unknown; unknown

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

## `memcached:alpine3.25`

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

### `memcached:alpine3.25` - linux; amd64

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; arm variant v6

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; arm variant v7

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; arm64 variant v8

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; 386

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; ppc64le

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; riscv64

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

### `memcached:alpine3.25` - unknown; unknown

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

### `memcached:alpine3.25` - linux; s390x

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

### `memcached:alpine3.25` - unknown; unknown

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

## `memcached:latest`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:trixie`

```console
$ docker pull memcached@sha256:7556bda7586467eb8af585e31bb15d105885ca3aab93e4f60c05178e3ca733ea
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
$ docker pull memcached@sha256:ffae7f8a1a946f8448a88f8a3ab0a77b847add81f9a3ecfffeaa553fff4a5078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.4 MB (32410455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543134d9fd949c79e4b1f69d1790093c00f76c51c35b81c8194efba4159f3c89`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:39 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:39 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:39 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:39 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b6820eccc61abc247e37e1534f35d265ad7f5de17ee111e314b5325c3e6f0f`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a809c80478fb287c5f7f625c57842249f79c10045656c718986fa0262cfe9a51`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 136.8 KB (136850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4792d32eab138c8fab805e9506f602ef2a3f7ea5d750e56365b1849bbe0e4`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.3 MB (2342278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84055ac373c3fd7555c88cc9b705e5f72e67cfc9dd038c193275c292c142a089`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa4a41e7f0fc93d14d9e2eb61966ed701f65b8814682bf9a8f02510b2f100fd`  
		Last Modified: Sat, 19 Dec 2026 02:19:45 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e9cc4abacb56a366438c066c13f591db7401f8f1c4d4d71c209bfe9ab7210195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2049972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89efd68ab8b715999c6e5e336457a5f485c0114a34d0ca8c3759ec3988ceaa41`

```dockerfile
```

-	Layers:
	-	`sha256:32c53127549e97da697e071b7ab1fef4573c0fadb365f3f28ab29f839e317c65`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 2.0 MB (2027751 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9dd27974543395662d5722fccd9be3d5dec2a55ef6132e4ebc7e15951896fed`  
		Last Modified: Sat, 19 Dec 2026 02:19:44 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:7721f3db467046e4fd4f35b91815e309d95e4fb75571fd5bb6d0f1dbd0e1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.5 MB (30523989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48c625a07ecec1c4c0cab2230c05cfce80660424b434c0081a719e5d95f7193a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:22 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:22 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c4417be37b4fe3b730ac87c458d7f1d1c683ce7c15b39ed512cb571643e676c`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f9e9e98ca2c5589d71468634b2a0092ce5bed6aaa8d1400e9a3640632d4c2e`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 144.3 KB (144318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:046ba2067b49286ff21028f259a77ee8134f8610dd6228f86b1d13159d056762`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.3 MB (2281761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4c2031dc82d78a69025e0cff7cb8b5bda76ac21ac640a6586ec300ea9eae25a`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7d81455df2e73f6d7c30dce6324e561de78a2f7715a0f4c003196aa64c92df`  
		Last Modified: Sat, 19 Dec 2026 02:18:29 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:20d71957feaa2f061bcb8450f7f27fc520801cfa64eccf47e00d1028742f56db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2054586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4ce5c57b9647f40d2c79230c46ce5f42f1507a98568fddda29733c2ce3dbfcc`

```dockerfile
```

-	Layers:
	-	`sha256:51af2f3d02c70c13a2e2853afd573781d6b93e7642f31ab9f27cc2f1c4e70c06`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 2.0 MB (2032215 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7bcc9d29ee840b4c7946edde7596b3dad3edfa43513b610b332f483b2b2d8d6`  
		Last Modified: Sat, 19 Dec 2026 02:18:28 GMT  
		Size: 22.4 KB (22371 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:f07c341e5bd62bfa906c4e07671653970d7d2fde5833028b391a220abe9c4c13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **28.7 MB (28719452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b0ebc325deba9aa35ca7df4e54e0504fd5206850f6297a0de40f35934944230`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:21:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:24:06 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:24:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:24:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:24:06 GMT
USER memcache
# Sat, 19 Dec 2026 02:24:06 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:24:06 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64cb2fd738437385af28b28879ed0ff38c9f275fe6fcaa90a8f0be00c9c22fec`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14f44b5aa627107f6c75eef52301d37832325ee013749f904a0b3df2b1909235`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 135.5 KB (135472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c85c0f6405e93b0b5d2f5e661f77aaf4e1d99705031cd3d6702c680df8d43f7`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.2 MB (2233728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a78b63f6d67a4d49c91a3a7f63e467771cd98b5f9afdfc2c59f5a74686cb17e0`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f04d0826f05f8da083c1cc312de831c5fbea803d7d5d493407760aed59c36b0`  
		Last Modified: Sat, 19 Dec 2026 02:24:13 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e73bcd73c7c48ebc56f6d70399e475138a6fdc8f62abc69e7a43c57926fd216f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c39b7eabf967c50fcc53c1fe9b3cc43ee96e5fe72dc2c7a3bd17ef5ed31eee`

```dockerfile
```

-	Layers:
	-	`sha256:e3b051005e211139a666ca50d03fd22822f75b07787d0aacffe64d5248f001cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 2.0 MB (2029211 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f02d5497584f17a2d71ae15adc648e00513959be86b7f09a4c37e9a388f0c203`  
		Last Modified: Sat, 19 Dec 2026 02:24:12 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:970ac371f281730883021c00a2ba8ab139a503ae903dd9ce4f86d36c81b6dac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32768559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ecbe140402dbd6e3430264c25afdaf2c3e74258368904e0e0a40e17137bbfe5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:17:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:17:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:20:16 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:20:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:20:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:20:16 GMT
USER memcache
# Sat, 19 Dec 2026 02:20:16 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:20:16 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d44ee8b73a2d70415b85d501b90dd0f0bdca9403e0a4d4449756b7fc03a1fa`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f96c5ece55b79c328c8edbba8d8c1d3d3ba127d61a0d76f9960c4a9299d42ac`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 153.7 KB (153666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cea295b90ec14a329a0db177a259a9fd2e1707a2056098daefa96da29155f`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.3 MB (2329089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:368447220193c571ca04fc6f135e9514470057f2eb923fba01f4ff945c3485ef`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c40baf754f31d55338bf5ee84c3e9ce39e0819167d9482dc70fb4f4e3ea56d`  
		Last Modified: Sat, 19 Dec 2026 02:20:23 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:8f2205db86163d2e512304cdaf4416e29e50aa82cfebd3b4d5a87eadb46da5d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2050505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db5a6eac223d943dcccaddbc7a1c001a7a7e3174e259c4318928a5cc24752f7`

```dockerfile
```

-	Layers:
	-	`sha256:f23d731d8df32e7d3445164c5e660a13dd9f9db604626c964943731dcfce618c`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 2.0 MB (2028087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3dfa7328489838173456ce5df81669d00d8fb1936e2c2ce4fd158247acb8cdb9`  
		Last Modified: Sat, 19 Dec 2026 02:20:22 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; 386

```console
$ docker pull memcached@sha256:e6c87529da5f662fa1450db177264be58e6e4a7c2d0cfb7d4c3df4f8f2cf398d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33882917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45d4711ea330d8ff39ace7aa0b821c60a9dcad090f783b8314cb12acd974538a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:20 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:15:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:18:17 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:18:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:18:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:18:17 GMT
USER memcache
# Sat, 19 Dec 2026 02:18:17 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:18:17 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7933a6b7e4780bafb7c291438e281d26965b4c0b765e87332de145393fdf3c`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc978ba7101ea1ae97e0003fe87ad0162561601205d890cc6954e9ee6fb47ed`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 147.6 KB (147632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb30d31e6b500211f73cd81245048b6febf13ea854653d2675981e3d4e98743`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.3 MB (2288709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684bf9e45a1089830b60f7315d21b095630032f571ac1a1b30b52200e802f666`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42048a015359d1b75228a792cda5c2b1be02418e76ac3dd7dd255e40dd1ca427`  
		Last Modified: Sat, 19 Dec 2026 02:18:24 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1b63bfa143815a661407a31af98815028ae39e98e6f807769e0049a64d3963de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2046989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a9db83c1581c34237b910614545867b9b0f3b72bc17373a4363c80032e394f`

```dockerfile
```

-	Layers:
	-	`sha256:0443bdd3f56c21d8c500e0786e57c9074526330a3c808f9959d877519c5cd65e`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 2.0 MB (2024826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53ac86f70d4b9172e6bad8c2a391a73deb24a6e421b4f660d735b8dc11c3c105`  
		Last Modified: Sat, 19 Dec 2026 02:18:23 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:e4e5d8bd282af499c98a55f29aaad74aa0ac7dc81ef9d0ed9af896ebafe0f05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.4 MB (36373135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ffe1e49f9efd10b26c678d5b504f4bdfc7d410a8a02b63e8a1ac8f215d2dd1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:24:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:24:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:28:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:28:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:28:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:28:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:28:33 GMT
USER memcache
# Sat, 19 Dec 2026 02:28:33 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:28:33 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8cf4fd791138332557d8910c20c91375ca3ac34bfec20c7e81c1a229fbb6b9e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f601302590b69f4f098cca6ed275b5f13440c7c92223ec18e7d824c689a0468e`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 170.5 KB (170525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ddf0c36ba1b99fab8e368be44a157596a7f685ead0920c47ee4c6fe0e80f46`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 2.5 MB (2462760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e26f2719a1c298f2968520e91b0ca433fb15399ba55dc60cb1a5262f623175`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9940a644b2b91f5808a2e8a10ed8ec2bd7bd030b636fda7704a55fb2bbadb3`  
		Last Modified: Sat, 19 Dec 2026 02:28:47 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c7f06fba57f1f10371697acfc37c4d8c16c4ac40194d493308f6be9d807caa45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2053811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3992354a48648a158cdebdd5ce8fe48c40517df73166b4ee0bc841c48ddd836`

```dockerfile
```

-	Layers:
	-	`sha256:6f6bbadc86b0c99a48c7111c4d014556602a6e46430902710e1333cc4a8e97ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 2.0 MB (2031516 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0db9ac86cfeb1fa8bcd15d862a6f38464f481743a464037f79bbeb9648f50571`  
		Last Modified: Sat, 19 Dec 2026 02:28:46 GMT  
		Size: 22.3 KB (22295 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:b23ab504c635c3f23bffd34908babeb9ef8f9bd5cbc8bf4d6b1975f67367e530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.8 MB (30827530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f240c2ea590ff62837f5a6d2c66c55372105cdf9f518d4e787a7f982d23ae4d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:12:56 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 21 Dec 2026 14:13:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 21 Dec 2026 14:46:53 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 21 Dec 2026 14:46:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 21 Dec 2026 14:46:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 14:46:53 GMT
USER memcache
# Mon, 21 Dec 2026 14:46:53 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 21 Dec 2026 14:46:53 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4b26dab668439bdde6897d7a51506e4624c11b4774f6bd19ba8bdd6eef31ea`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ccc78fb825b4b839d7dcde9d242607735dd371a0618a0044d6d1d6a167749a`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 133.3 KB (133268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a7ad77bf2e74e1bfd57c735701d5b1b35389598b96c18b8dbfa752880514e2`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.3 MB (2271662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae1a8d62f825c7f01069501147ed53dadd79260bf611c3c3f5b6d1d4d44b0f6`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b02354b09900bb1ceb17473f6474210a4705eb652125bb975eaba498eeb142`  
		Last Modified: Mon, 21 Dec 2026 14:47:41 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:7f028eff2a64187690291245ca7d4aadd167ac405c95f301f8d8ddd085879eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2044430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd39cba307a291b64d241b2103b5ecc7e1d0ed934067bd1d7b404a3baccf0861`

```dockerfile
```

-	Layers:
	-	`sha256:051c2b41a4339579b1a37ef56278927069d331d9b814f40550d77008cb40b4c3`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 2.0 MB (2022136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1cea9549e76245030e989832418812b31f4f9899b25470a73a5ddf7f88a88a5`  
		Last Modified: Mon, 21 Dec 2026 14:47:40 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; s390x

```console
$ docker pull memcached@sha256:584891bff6009fd028fd959827e05e9bcdd659806fb0392e3c7154073d12b622
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.5 MB (32502473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cb01deb81be041745ac39ed2414eb7a27a583709d0bd0ae828aad39b7e18b72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:59 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 19 Dec 2026 02:16:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_VERSION=1.6.47
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Sat, 19 Dec 2026 02:19:13 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:19:13 GMT
USER memcache
# Sat, 19 Dec 2026 02:19:13 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 19 Dec 2026 02:19:13 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fe565c68717915b9be82789e61975fd53f7ad28752493d1a6190bccdd061793`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37552c31ad05fbc248a0a96e221b7ef18db7ae51bbf979e71187c0214a501952`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 140.7 KB (140657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90358c1b70518b4db3c0b1b519eb4f09eea1292e83f1e9ce4c1f21fd45641d6c`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.4 MB (2366069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28080beb0648a4a52a1c6c6d96ce42d3862488a0a159d7fe69c2123032c1ed98`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48166e0b54baaba1c5760612e3dd897cf3fb56270df6ff6b509f30e16ab55c73`  
		Last Modified: Sat, 19 Dec 2026 02:19:27 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:a2f1ead9d390dbfc34a34013c8cb7c7938cbf52e5dc8704e01a742076f2df4ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2051408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e23b7e090bca43b8ca182beca268635d3a68bdefc5ec48f7100456f4d2597d65`

```dockerfile
```

-	Layers:
	-	`sha256:5366740756e1f2bb3a99134b6197b7c57a924fd06b892acbbeb125ea9c5d53df`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 2.0 MB (2029188 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e4ef3aaec64bd7ef3892bd2f73440f39385dc0f61c6dcb588eb910ee0eef649`  
		Last Modified: Sat, 19 Dec 2026 02:19:26 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json
