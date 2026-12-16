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
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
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
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6`

```console
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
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
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:1.6.47`

```console
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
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
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1.6.47-trixie` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1.6.47-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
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
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:latest` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:latest` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

## `memcached:trixie`

```console
$ docker pull memcached@sha256:bea64a1872e8837d55614f1d00d70b03b94e9a262315228d54bcaa33978ed91b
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
$ docker pull memcached@sha256:e63a71485b4e4c4f6fdca65cea34bbb1fb6f75a6508f1338f53643292d04211d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 MB (41223625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91cf61b195b7ba3da054f7945b1d244720a6016d89e21337c70c816c3a06456f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:57 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:42 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:43 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:43 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:43 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8da6c3de99792ec7e37e02f8eb2748eb1428fb4280f477741919f1b0a57b08`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:859f471be5830146c6c47e192bbe9ca95e294fa85213b38cee55f4c7ae552066`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 136.8 KB (136750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca505c58612a19845eee11484a101891552a2bcea8a95ae6767233c41c6d438c`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 11.2 MB (11243179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e3f4182c0586a55176d08ce9c0c88b43c6ed30b82506f0c81d0ceb8576dee8`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b3d9e00ae4f7b26e6bc65d32cffa251791997b05bf0d4581d497c4262f11444`  
		Last Modified: Mon, 14 Dec 2026 21:40:50 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:474beeed3b353a623e04708c6fe2627884767eb42f9353068e60139f5f8f59e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0340522c546f18a98cb57168b414975f7d38efd6f31f06453c47075a73baff`

```dockerfile
```

-	Layers:
	-	`sha256:afa04f7fc1d1b9f220266a920977dad0725092ff7d8c9ce44cd2be6ed9dafd02`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433a29fb338ae571feca72334c5324d701762e5ed69569475f67da5ca4ffa62d`  
		Last Modified: Mon, 14 Dec 2026 21:40:49 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:8bf145edcf5577bcedc3bdac21f707073506ed57b71db043e2b8fd1297eefce2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.5 MB (38501516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442afde75ddcc132fee088d405c44e9c6b8cb432a4df1756b05e612de3d3cc99`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:24 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:24 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:25 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:25 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:25 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a1ba0b41853eb3169347ad637bf3bc02705c504a013ccb9e29b36dbc640e97`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 1.1 KB (1111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5be9c41b3547b575e7a586bc98e1df14b7a6f41ab0b685a179cbdfa310c8519`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 144.2 KB (144214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b101bc55afc1daa04f88205238450d104749555ec0959e18841996cc123691b`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 10.3 MB (10347003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251ddb003d07e464d9acfff95a6a92589ef66b152fa11ad5134de78ee786ab0f`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a71516be3ce391133d2767a580e6602b134a3311aa3fa40905e9c6b2e65ac0`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:716f3f82070b0ac2afcb385bc32500e80445e664af4baa036e04229d1031cb63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9596534ab87617e039d8f0aef11cd3af6e446dcbd68ba837b2c6b2698b03738`

```dockerfile
```

-	Layers:
	-	`sha256:e44e21e56e2792971abdf1fd0ed78e0e34fb7b35d110b8d7a6ad049ba6b10dd2`  
		Last Modified: Mon, 14 Dec 2026 21:40:32 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb6d85121ee4920cde2023c9af96ebcf1eddf9310f95750d50b42379f090c294`  
		Last Modified: Mon, 14 Dec 2026 21:40:31 GMT  
		Size: 22.4 KB (22375 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:90c8c42f24700ba8032e9550466a3c6983fc47051e1d76ed45e3d9800fcd7347
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.2 MB (36153544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527c233da5d1279591cbd4bc4da30ffa7c0279e1266645a0b776de03db22445e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:03 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:03 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:03 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:03 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7510732d96c127fa3d2494da4baa31fd6bbcd1d649b4b2395d19279ddc9d2c1`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd56e469c5862d8c8ef769a22f37093ba63b62df258025830a5b75374af3145f`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 135.4 KB (135419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae5e0da3423fb08510d70a6086d316b35e3c2b6d7df9533d967682a64492023`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 9.8 MB (9754152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b917361cb26d4720e10d91f274340d46c14d3a8a1725ad8610e3f8b164f2b23`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15770f21806478a6eceb9b2d51cf2bd2908fc5457c8afa68c93e989fd6ca7660`  
		Last Modified: Mon, 14 Dec 2026 21:40:11 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:600386816491c3a951690cf73d74ebedaf1f900902cfdb5c565f80c30be493bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44e7922a64af00f380341f39af8f74fe01a59557453e5203ea67ede9fdf8f79c`

```dockerfile
```

-	Layers:
	-	`sha256:bf4a67440104ec90ee81626a4903bd1d1cee37974e4b0599b776a369d2a7c3bb`  
		Last Modified: Mon, 14 Dec 2026 21:40:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cc03ee7fa34fd3f6db466f82b4f8dc47965e24b34fe7465a7986360f44cd772`  
		Last Modified: Mon, 14 Dec 2026 21:40:09 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:ffed0d33079292c5dedc4b19ac695e53867cf4402bbe4e72757de287b994641a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 MB (41969832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d949a8ea4bd4c70b75977dd687df26c4e4a0d6445d9e6023ad1d50b2f881eea`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:11 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:12 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:12 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:12 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148879c1ccad9eadb1677c2fe52087b2a7da315ba0193c4228c3dcab9462813e`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05c7d9fe44e05d881023929b592ac9a6787f5445d8826e076b73d4887c6fcdcf`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 153.6 KB (153573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127176e32eddaa0facbc086a68529f8565bd814aa297ab20f71956a301c6a096`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 11.6 MB (11616714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2ad39cb66e37cb1ca613aa5b91a2bc56c710bfccff8708aca25c3e16e456bb5`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7945138c26bf9c5eb30f670ce4a10a654ad0138fcc360aa6d263cd82990f7708`  
		Last Modified: Mon, 14 Dec 2026 21:40:21 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:81ca7b173e0579f0f817925395612db4a1fc478942148451ce1f6b61f41e4ce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765f8e33a308a2a1895cc6c6648b2a5fa827baf3c40aa74b2c67c2d884f54fe9`

```dockerfile
```

-	Layers:
	-	`sha256:5be19698a608e0b81870791a5c33bb1380badb73c0fd2b1f89105e203bec1d0e`  
		Last Modified: Mon, 14 Dec 2026 21:40:20 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e986d1a9610bafd7ffa6bb0a03b3d9ab4a763f6870c9938f3c34d2867e1461d8`  
		Last Modified: Mon, 14 Dec 2026 21:40:19 GMT  
		Size: 22.4 KB (22421 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; 386

```console
$ docker pull memcached@sha256:17e49cf6965af7fb845cb31b80880d37bd40882d392d5d3bb0b9a9724e89baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 MB (42218468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dad24e6c2d838c691ad24209016d52c0e79b50363dbab8c98e23a0fa90ed3f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:36:48 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:36:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:39:51 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:39:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:39:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:51 GMT
USER memcache
# Mon, 14 Dec 2026 21:39:51 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:39:51 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c6c47b070b027593d837910b434668583571c5f6c4024647baeb960f66b6175`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49a4d27d734daddbf6934b8eb00dc42e7768976c16c1d09fa7639cd321b6d8bf`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 147.6 KB (147571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa064f7d0b1e2f72bb2c0d01f15599090bd404349da0c19353d3e748d0be8218`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 10.7 MB (10711466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1a07ecc4fbf62e79c66caf7040974f13ee205b5bbae7695487797231099199`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c38820109d57c41c74e4a68b8ffd80bf78fe4ab49c0d03885b060bfde4af56`  
		Last Modified: Mon, 14 Dec 2026 21:39:59 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:c374198933693dbef47b325c8be4a2587683e36055a791faa3e171e4f7d7ab54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34abaf382a96dd25d47007366765e3af63a27f355681f338d7692f332af1f54e`

```dockerfile
```

-	Layers:
	-	`sha256:75a1d1f48c0da1839aba433a475ec58fda0ff9371c290f841dbf57f2efea22da`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8fa9f4ad1fd7a090b3bc413056971c58bdc65e7e5cef05a2a1c875224386e0`  
		Last Modified: Mon, 14 Dec 2026 21:39:58 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:0cc35955dc06462ff135904ff491550ee15bafb33ecea437de24d23706f855d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.2 MB (46217089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6761afb15a2d39c9b2367065ad92baa9e2729be36bd393c62f980a60e8969e98`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:40:00 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:40:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:43:27 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:43:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:43:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:27 GMT
USER memcache
# Mon, 14 Dec 2026 21:43:27 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:43:27 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc26ccce06abe4d387830d1ba46fd396012c8f94f20f72aff81b7cc3a149989`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d987d4266d52db8a433af64c0a043dc6f16e59e370918bcafa3a9443615be99`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 170.4 KB (170449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3ff0129112c2b0fb27cda5b13928283728a34ed2578c13912233fd3f14ceedf`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 12.4 MB (12392493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99bd615aec3dd712c7a98957e480f4066674fbfbfcf4ccec76aea4c791fe6e8f`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 280.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85df2c5a3c6716f994958609fcafe8f56df4f952a9d2a6941693d39ad4a96ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:44 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:787029d0dd6ca585ff9da46cd18558420c93e340c921d3ecb671c2494ea08bd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ed60dd4ba303bf70816a50eb5b2686653fd9066aedd69d378b00b7aa314523f`

```dockerfile
```

-	Layers:
	-	`sha256:e73df1f8065f1202e63a6e2f1fbf2772d2b604e328e780628fb6b61717c581bd`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b242f0ce830eb48d25dc14214f080e875783d3384f319bbb40f8c214bd6b7b58`  
		Last Modified: Mon, 14 Dec 2026 21:43:43 GMT  
		Size: 22.3 KB (22298 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; riscv64

```console
$ docker pull memcached@sha256:85c2014eb6fd0e85a7a3e58979d0c91dfc5d72a9adba21d5157635e99a7e4594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.2 MB (38237997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:799965f16acfc3e3e9eeed1593c28f4c9519ec90e207319a8c47c313c2479bc3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 03:48:08 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Tue, 15 Dec 2026 03:48:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_VERSION=1.6.47
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Tue, 15 Dec 2026 14:40:22 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Tue, 15 Dec 2026 14:40:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Tue, 15 Dec 2026 14:40:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 14:40:22 GMT
USER memcache
# Tue, 15 Dec 2026 14:40:22 GMT
EXPOSE map[11211/tcp:{}]
# Tue, 15 Dec 2026 14:40:22 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855b542d9fd06ea3f2794b57af1cb43294f94e5788e57379d3be4a35854b3576`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c0bb2e6fa6066fd363c5c4bb96066eca302286861e040a3ac2983cb3aede8ff`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 133.2 KB (133172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8846f2d8242d940e756b35ea251c2e346cd41b016ff3d38a9f39135f8be3849c`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 9.8 MB (9769660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c28af34b999a53fa9811ce6cebb05955dbc1bc2f91d72514e4a225fdb16158`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 285.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc59d23a68a4c3b16235f11f25ccd828c5dce55d60fd4c67878115d8891181d`  
		Last Modified: Tue, 15 Dec 2026 14:41:20 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:88a343232d00841204763bc7afe14f01c9ac48d529c4305ce861311c6eeefd9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1434adb0e07d172663cf615d229261cbc70432ed49642acdb65f281de97392e9`

```dockerfile
```

-	Layers:
	-	`sha256:a3edd754e95f8aa346a50305a3943fd6a17e5b0bd7769a2ad427c145c72d9864`  
		Last Modified: Tue, 15 Dec 2026 14:41:19 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:218f1f708245dad9d28c9577aea8059fe97cc3225df853dc6588ec790a9411b0`  
		Last Modified: Tue, 15 Dec 2026 14:41:18 GMT  
		Size: 22.3 KB (22294 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:trixie` - linux; s390x

```console
$ docker pull memcached@sha256:2ad209f6800ed91e114ef4d77a7ece36f6f8d4bb3793d7101eb24553f03a39d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.2 MB (40239980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7b900d29080b448c1e281338c735bf185b6df9240491f7424ba8903886e79f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Mon, 14 Dec 2026 21:37:16 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Mon, 14 Dec 2026 21:37:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_VERSION=1.6.47
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.47.tar.gz
# Mon, 14 Dec 2026 21:40:32 GMT
ENV MEMCACHED_SHA1=e1984c72dc641ababf811534919964beae55e56e
# Mon, 14 Dec 2026 21:40:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Mon, 14 Dec 2026 21:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 14 Dec 2026 21:40:32 GMT
USER memcache
# Mon, 14 Dec 2026 21:40:32 GMT
EXPOSE map[11211/tcp:{}]
# Mon, 14 Dec 2026 21:40:32 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae507777868d77ac6f6ade190b0d9611d8548cf7a75f2ebcc55d62a310da6485`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5474182c9b4f118125cf5adba75b79007a82520d16d0692df48dd9d913fa6ef8`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 140.6 KB (140580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08c01a26195ef960d55ce8ca640129e89cf0d83b4d92ca7877d0291a14a4e599`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 10.2 MB (10187862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d24b2223b209789844ed4472919c909de5e84049ab4cd85142f4026cac93e4e2`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5a4ab0632a003ad3d42f9376df2f8cb47d1f339d8e8294c1b1d2dbe3795f7ad`  
		Last Modified: Mon, 14 Dec 2026 21:40:44 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:e2c69a97485830352ff7e1ce99411a1b00fbc8d8b76d399b1dd0ada48512c584
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc0237395968674cfb004385eae61a55496154da17e9327f172f002fa6f2e457`

```dockerfile
```

-	Layers:
	-	`sha256:6125ea78a38a6d7449180ef1e16bc66c408b115e1a90dca4df52d2145fa16be5`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:291b71b79f8e205d20d3fcebd2a5f709fae7ef9e502af43f84997efb48d1760c`  
		Last Modified: Mon, 14 Dec 2026 21:40:43 GMT  
		Size: 22.2 KB (22224 bytes)  
		MIME: application/vnd.in-toto+json
