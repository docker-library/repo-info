## `haproxy:lts-trixie`

```console
$ docker pull haproxy@sha256:ba8e6737f8d29cd704d99261eb5fa6fbd1bb9d4f995099e415dd1676bfc2415b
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

### `haproxy:lts-trixie` - linux; amd64

```console
$ docker pull haproxy@sha256:a2b66321a528f40afe2a3c8a5e9348da6e4d665f224f263d0642b04e7eb441b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.3 MB (47340262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b5fde0c62b760ee7039de1e95af965e0a518aba2428fb0ebda179372666ccc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:31 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:19 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:14:19 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:14:19 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:14:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:19 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:19 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:19 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:19 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:641a19f1c44aaadd9b4ccb6fa071e9375cec9e826d7724af57b7428f0ebb4667`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 1.5 MB (1538863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10a2f602319383e66a9298595ac1f1a210b72fe8c1763166d78cb79cd688f648`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73dcee399c0d803a6dbafd1845115c5a0083ac48013afce056f371c4129bcf8e`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 15.9 MB (15869946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:363aec160dfe57e361dbdb46122253aa944faec84c9253f691fe7c6abb3aafbb`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:e73c2c30bb666839f9d48725cc407d82115c5e1a07741d74b63bfebf49d006e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2152711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25f6a72155c2889c31f4c18357be2eafdbe3e0ee8bb79627735c67f3494b2f80`

```dockerfile
```

-	Layers:
	-	`sha256:37736adf1507acb02f1f39aa394259508979f63963c628cfae878375015ba2ae`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 2.1 MB (2130361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e212ff89cb44efbc607a967d82a78711164e884ac11525b3378780f9151072c7`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:130b68c314d9d67cde64b4db4bd22780583259a6d5a41cd52ea2484e1275fdaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54102427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e14eaeb7af19c020e7fe4ccf040773fa108f4c61766760c472f43500e8f6760b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:36:07 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:36:08 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:37:10 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:37:10 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:37:10 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:37:10 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:37:10 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:37:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:37:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:37:10 GMT
USER haproxy
# Fri, 18 Dec 2026 21:37:10 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:37:10 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:008c50b3bde5115dd8cfde69a17e8fa2b9b7b6bb0ebe07c9337b16af0b72f25a`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 3.9 MB (3925025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:724af24b9e42922e59b82de3d88a46269d4d3c010600102e38a1665170cff8ec`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f01f66a6dbe090295c5e05e7ac301605ef3d1198b4c9c3a2a27ca0cb8accbee4`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 22.2 MB (22166976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f76dd449c623ead4644419553a38c8dfa9673a869b09bb946d87f755610c17b7`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:03434d50da2bb5c3268e82686c60f75850ec86679646b022939751157b2895a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feac0687fa38d8671a3df145c6b072fa9b3becaf44c6b2707aeb6436ea38caa5`

```dockerfile
```

-	Layers:
	-	`sha256:a76c1dd7c64ea99a903616a850486526d40dba1ae569dde8693af8be642e9524`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 2.1 MB (2134694 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9efdf882d25f78ed0d243e965f966a5bddbe38205800b2f09b49789fb95ecf1`  
		Last Modified: Fri, 18 Dec 2026 21:37:19 GMT  
		Size: 22.5 KB (22472 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:d8f85184e36c1fc6367ae6f8224b84b09387d872384993e25c3ee07766c02120
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.5 MB (51549656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff9e08773268eadea77140c64f7dcfb25ad99ba262db8e7c48d2bf5052618ee2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:36:05 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:36:05 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:36:59 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:36:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:59 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:59 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:59 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:59 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:59 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f051eae4b44f5319992f33941ece5699ad8984542b87b11b935680a5f9c7fa71`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 3.7 MB (3706826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba8f81e40a96aa0fad004d30c15edd230e752f14451f9c9a1a992a0ffd719115`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11dd555cd52aa714d3dccd5010c709a0208f3ccc768823219b57f65c8730bb7b`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 21.6 MB (21578731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d22e08c9c43a26b0a81521d805ceafb6cbcac9b16ca74c24ce8fb660b68ab9e`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:f07a4f4f53126020d07a29cf1f2b98f1e847e86de89983bf21db268c956a40f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:266787ec390ff25d97713d4373676faa7b9fc35d84a61be72cef2d1f167ecb56`

```dockerfile
```

-	Layers:
	-	`sha256:70a2cd5770f09bc521cf43d554dc6dd66d417ca13beb3394527e52f1b5a71af4`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 2.1 MB (2131676 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:adf22c8042a5bea21d5b6613ce25eb94f1dd97ee8f54576a638da67374413a36`  
		Last Modified: Fri, 18 Dec 2026 21:37:07 GMT  
		Size: 22.5 KB (22472 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:0c2d9b4d7031664b70567a1e6fd3aab9cc5068f3faf6c7b75cf771b9796d8d04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47529162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6046fe17fd16fc54aa579770f971ee4ab8fc09d76c61c25082a682a7c4fbbc45`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:18 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:19 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:04 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:14:04 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:14:04 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:14:04 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:04 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:04 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:04 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:04 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66bc5fba0a143573bcbc4b41d73e783d886b540abcf31bc680a7a9b9e472d4ff`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 1.5 MB (1520586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:931779cfa30603be25d6ca94158d5d5e382abf2b98ad833c445d34ebb37070e7`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fc38522268b49c179984dfaf4729df6fdce4e12dcd7dabeec32cabca88c380`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 15.7 MB (15722645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db341573b2683c1745eb67228fb1dad4c1f6efd5867ef529c99800a1fb4b342`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:43c2cc9866e8022ca2a8b48e74ace7b971302adf5d9a1a918bbcc96c68c348e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cef38a214612752db74725c452e24642406345b8dba857b1cf6f835d38eb747e`

```dockerfile
```

-	Layers:
	-	`sha256:8d23b7956d682d51141931dfaee5f7485c164960bef012d79be8b17e6e124b8f`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 2.1 MB (2130666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65e0a27f1565c586dbb9d0353eb8ac77d3f264c8354df027f0f4b46568148348`  
		Last Modified: Sat, 19 Dec 2026 02:14:12 GMT  
		Size: 22.5 KB (22508 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; 386

```console
$ docker pull haproxy@sha256:5ea5f0a0f8bc7275e183b31db28853475d9f1e5f79d2bc453eaea8e1f7f9ff24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.4 MB (57427643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f0843fc29371c9e5270b67a651397beb55fa5592053186fd29a8a2e4fc5cea2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:35:31 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:35:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:30 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:36:30 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:36:30 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:36:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:30 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:30 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:30 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:30 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f73e0592f7e8e13cd58b1c3a27521afa159c12fbc9945208311e84e7c5975c9`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 4.5 MB (4511599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a3875b706b869f834a7590b24c8323dc54047d895b69aa6d04be2f12b250e07`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84f50ad45ff7f75b65c938f45b15fdac27368d377375dacbc876c83b3dd49560`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 21.6 MB (21556488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76c566b3e094566ce43ba18cb1967fe0e37e2c7947ad7e966da346e8bc5bd77b`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:889289d8403150e527eeba9ed54731e4d591598e6a224159955fbb63e143a682
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bc5cee5ce6806f696116fc8361382dd78ab43aca8b8bd96b9c6751e96756a00`

```dockerfile
```

-	Layers:
	-	`sha256:8b5e9d5fe619385e3c7713f80481907a1b97eae2f8ebfab1876ca33eb97d6ea2`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 2.1 MB (2127350 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5bf6ca18e6a89d8a15d9f37dee01758d28381bc18ff3307f18cfc2181fbab31`  
		Last Modified: Fri, 18 Dec 2026 21:36:39 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; ppc64le

```console
$ docker pull haproxy@sha256:3ffd207129694edd41539738a434f8e32cb90ad80a65a08f4fd99ef353e26f17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.3 MB (62269472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d2a13b666015ef8503ffc48eafac88d48939a3b2afc6549c7acb9b94137050b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:45:13 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:45:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:49:56 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:49:56 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:49:56 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:49:56 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:49:56 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:49:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:49:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:49:57 GMT
USER haproxy
# Fri, 18 Dec 2026 21:49:57 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:49:57 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8052c63b415399402594c8cb694c885f0870104970c3638918385306193ee7e5`  
		Last Modified: Fri, 18 Dec 2026 21:47:03 GMT  
		Size: 4.9 MB (4853940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69175d139003dcdb7790bb93e426668a3fad0a7fa4b1a1e1d86e398428ca1962`  
		Last Modified: Fri, 18 Dec 2026 21:47:03 GMT  
		Size: 1.2 KB (1163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec238ce929d48784e0b3afcc9ce8fa7a3084f5ff6eb4b342482e52710f6d773e`  
		Last Modified: Fri, 18 Dec 2026 21:50:16 GMT  
		Size: 23.8 MB (23761250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9651107463fc1c2a9a6ff9b8d8079c38ade9caea83d0ce4f15f083d1a911d890`  
		Last Modified: Fri, 18 Dec 2026 21:50:15 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:cd5fc34020808392f0a636147aea98b8311f19c5b1432850a3bcf42d74fe394b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2156377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69d13b130c5dbac2751d0a0312d9b53932bc1725142cf5fd369c442d29c44431`

```dockerfile
```

-	Layers:
	-	`sha256:8b677c232a55ebd2c5e2c004c60ca6762912219f27531c0e4e36f3c1ce05ed67`  
		Last Modified: Fri, 18 Dec 2026 21:50:15 GMT  
		Size: 2.1 MB (2133967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b46190db102ecc3c1b2ee1697c6359c7988a3248da0f361cffc0af74d1c60752`  
		Last Modified: Fri, 18 Dec 2026 21:50:15 GMT  
		Size: 22.4 KB (22410 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; riscv64

```console
$ docker pull haproxy@sha256:fff153f6abaf08db7eb637f83c2666848ab61ab56da95a4b81becb407d89a8db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.1 MB (45128914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9071388560372d5b07e0fa9de429117723b592c26ffe675dfb74a933e191b3c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 01 Dec 2026 08:50:55 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 01 Dec 2026 08:50:55 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 01 Dec 2026 08:50:55 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 01 Dec 2026 08:50:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Tue, 01 Dec 2026 08:50:55 GMT
STOPSIGNAL SIGUSR1
# Tue, 01 Dec 2026 08:50:55 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 08:50:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 08:50:55 GMT
USER haproxy
# Tue, 01 Dec 2026 08:50:55 GMT
WORKDIR /var/lib/haproxy
# Tue, 01 Dec 2026 08:50:55 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de195a6c7651a3de240cf85a453e7c31654003332e9b60e6b5a77b1582ec407f`  
		Last Modified: Tue, 24 Nov 2026 23:54:28 GMT  
		Size: 1.5 MB (1533254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3cbcfb85941f4c3a7feb05e09401d3fcb70458a2f0c4f370ef096aa5ca17b72`  
		Last Modified: Tue, 24 Nov 2026 23:54:27 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8ba986b557f8e02b5ab0f7d6942f4f2d4e67c71af0ad02e4069f8a14e03b889`  
		Last Modified: Tue, 01 Dec 2026 08:52:17 GMT  
		Size: 15.3 MB (15260375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5827fca5dd5fa9a487e55252f32d15b655407c2bee089758a1c3b5ae86eff4`  
		Last Modified: Tue, 01 Dec 2026 08:52:14 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:35fb02db935a7372d2165d05a8752b7087337f3a93877f5282a1575b2285d0bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2136116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19d6329f4419e2aeaff9e3b7e1b3b9cb7ee3e2d9772ee867a2d17c3909e56c28`

```dockerfile
```

-	Layers:
	-	`sha256:eac605803e9f03ee336a01f1d9122ca62a9b6c6ebba6dc33e4f25bd703dadb28`  
		Last Modified: Tue, 01 Dec 2026 08:52:15 GMT  
		Size: 2.1 MB (2113104 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef6dec8c3157d0580d36bc8f269f7ac8226b8bb85540999f1c934d8beb7a48e1`  
		Last Modified: Tue, 01 Dec 2026 08:52:14 GMT  
		Size: 23.0 KB (23012 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; s390x

```console
$ docker pull haproxy@sha256:fd43db412b0e66657608b2e3761ddfa0974e34bfd22470907123f7a77019badd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.0 MB (56017950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0323a7ccadfce43bad8f2a4548a66b06a680a868038cb6f091e60b2edd834a72`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:35:29 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:35:29 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:38:25 GMT
ENV HAPROXY_VERSION=3.4.10
# Fri, 18 Dec 2026 21:38:25 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Fri, 18 Dec 2026 21:38:25 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Fri, 18 Dec 2026 21:38:25 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:38:25 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:38:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:38:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:38:25 GMT
USER haproxy
# Fri, 18 Dec 2026 21:38:25 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:38:25 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:280133592b096d2443a216e92db8011cf9d21784c04e33a042016a01d0573427`  
		Last Modified: Fri, 18 Dec 2026 21:37:03 GMT  
		Size: 4.2 MB (4215876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:335659995dcf3aab022ffdb5e088b2c6198d9b3402eb24199e09b74ec752c233`  
		Last Modified: Fri, 18 Dec 2026 21:37:02 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:461829e598ddb313e4878171652ece706753e025759650bd8c5b46ff30237bf6`  
		Last Modified: Fri, 18 Dec 2026 21:38:39 GMT  
		Size: 21.9 MB (21890408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:102e6923c1ab50b59cca8c9a3de4f6b95fe315f1bdcfca275f54f4018ce0f572`  
		Last Modified: Fri, 18 Dec 2026 21:38:38 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:c6b2d4ba9dda278d8ad1508cb27b091dc4fecfb37622209a8f53046827158e20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:991ef9a330d2bc3e0a9622a5dd593c251317ee230d341937f68b8d6cce1d97ff`

```dockerfile
```

-	Layers:
	-	`sha256:bd4b9d053dc14e9e740704d46b155b049090eddbc2c1d46453ad19f6c14cc6ec`  
		Last Modified: Fri, 18 Dec 2026 21:38:38 GMT  
		Size: 2.1 MB (2131697 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8b949f72a7df7c28a34486496807fa536a63f54e6c4543484a9c2af1f0b15dc`  
		Last Modified: Fri, 18 Dec 2026 21:38:38 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json
