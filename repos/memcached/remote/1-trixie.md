## `memcached:1-trixie`

```console
$ docker pull memcached@sha256:b02e0cc07fc3d07f3bb8649e1639ccd42abe22bf469f12f7bf17b6ae20eb4e0c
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
