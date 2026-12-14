## `memcached:1-trixie`

```console
$ docker pull memcached@sha256:858f8ad5a79230112ded304aa29d2be9d6830a694c5a72c2f203ad5bc6444c99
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
$ docker pull memcached@sha256:cc25c12c75022d07dbe7b86f53aa09d650171b2a04008f4148d11c9de2b40f00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.4 MB (33362745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99ca546e432dfd4d7bbfbd7c02c6825ac1eb113def227b9fda60914fd6f41636`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Sat, 05 Dec 2026 04:03:28 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 05 Dec 2026 04:04:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 04:36:37 GMT
ENV MEMCACHED_VERSION=1.6.46
# Sat, 05 Dec 2026 04:36:37 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Sat, 05 Dec 2026 04:36:37 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Sat, 05 Dec 2026 04:36:37 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 05 Dec 2026 04:36:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 04:36:38 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 05 Dec 2026 04:36:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 04:36:38 GMT
USER memcache
# Sat, 05 Dec 2026 04:36:38 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 05 Dec 2026 04:36:38 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:caec8ff0d26ae86b39b2b65014a90eb26d60f8780c155ae13b52970b4e364edb`  
		Last Modified: Sat, 05 Dec 2026 04:37:38 GMT  
		Size: 1.1 KB (1108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b25eddf729b32848b10b59184901fb53050293d3836c56a81c678697a283e39`  
		Last Modified: Sat, 05 Dec 2026 04:37:38 GMT  
		Size: 133.2 KB (133168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab6c1cff29fbce415b19005848999b8de7e895d66c8d9cac3d1f0d1dbda419b7`  
		Last Modified: Sat, 05 Dec 2026 04:37:39 GMT  
		Size: 4.9 MB (4894417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61db29bbaebb8cfa67d9722ef1027c3fce5f6cc83d5050055414cedc369bbd90`  
		Last Modified: Sat, 05 Dec 2026 04:37:38 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df5b0d3fe6562157a3dd39ce6ba052db1e0eb7bc4844190d93300ea557e2a66f`  
		Last Modified: Sat, 05 Dec 2026 04:37:39 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:a529552a7197b631a07a0109116795d9155888764d4d1b8d3cbb397a17eb466f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2030625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:707e366330039dc976468055e765cc7069dd23bd6769008361f78da3784b2540`

```dockerfile
```

-	Layers:
	-	`sha256:3296585efc55c3acddada9026c09d6ad133d18d46f66bbf48b4f125326f55bca`  
		Last Modified: Sat, 05 Dec 2026 04:37:38 GMT  
		Size: 2.0 MB (2008330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2bb4389b1d089ea7794bafd84320ad2004ac7f41173e51815222119888dc239`  
		Last Modified: Sat, 05 Dec 2026 04:37:38 GMT  
		Size: 22.3 KB (22295 bytes)  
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
