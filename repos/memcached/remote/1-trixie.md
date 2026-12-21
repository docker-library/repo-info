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
