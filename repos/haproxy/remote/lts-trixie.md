## `haproxy:lts-trixie`

```console
$ docker pull haproxy@sha256:4eff623ebda98d7e7a456f2e6c416f29cb61db872cb726a2374aa34a03e0b8b6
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
$ docker pull haproxy@sha256:86c583be928bb6a6d9c524e70e610277a47029cfd2dfc7b8054f5775e9a12a48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.7 MB (45671401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfb4f6c9ecdbc9a5974e8e792690f185f33b4e023bf9da77304e3fbfcd6e98e4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:13 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:13 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:14 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:14:14 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:14:14 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:14:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:14 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:14 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:14 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:14 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e04298911aa374f22d74b013e7bd278ca27ccd93d34eef9d9766386f7ef6409d`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 1.5 MB (1492664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62a0ee42ea4e27a3039a780a3759fb40f7789534d9bab74239cb8bad46252f5b`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b26513ad9c78e091502c42c8e9fc3ef9c72cb45514a8ba5d37c9947f6e376d`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 16.1 MB (16080703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f9ebe3b22c3ab59e54b110dbcafacff135271b30f9a4591add90321fb1dc5ae`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:1f16c62753b07943c7ebcde00901151d72ea2f7d91eceb3861ef812d3a5a3d1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:078e9a4c45abe6ffaf32777c83fc2f36c6282834f145732603818f3dce7b4178`

```dockerfile
```

-	Layers:
	-	`sha256:ecf32aa9f5c5b48fae0381c5414b16922c315410607f23daa9e0631824243243`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 2.1 MB (2134802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1899672ef2d73642be9e48957d66dd4869e3a7d59783c114960d27d194c119`  
		Last Modified: Sat, 19 Dec 2026 02:14:22 GMT  
		Size: 22.5 KB (22472 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:ca95bfc75bd1a14c6abb7d08e8ccf46b769008f13cb459bcff68f7017ef6f04d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.7 MB (43661525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a1ffd033b3ffa175a1f3f6f3f816706b75e3b5e9a6791dfff0f959017ba6fa2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:50 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:15:50 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:16:45 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:16:45 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:16:45 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:16:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:16:45 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:16:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:16:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:16:45 GMT
USER haproxy
# Sat, 19 Dec 2026 02:16:45 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:16:45 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aef79c0b0426b32f6af3328d6896b9f82d7a5759be32160d4d17e18ddcdbd633`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
		Size: 1.4 MB (1447521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:135521b7d55a455cdab46a937e2d6ed91af48f163209f99c05e78fcbb45545d2`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b45be371a6be4762cf4183adcfd45ad9a49a37ea6acf659e4b66eae7cc6d74fb`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
		Size: 15.9 MB (15863625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c04fbe689e1b7426cba7ebbc39ec76c46c88a0f430f42beb9c96d23f23ab13ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:17c624aa79e30c348f1d4e22c3088cc0ad2641be60787434c39a890de4383c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfae12237d4c7eb965ac8442c8fc0822c2eb02162ec1184eb154acfc12daffbd`

```dockerfile
```

-	Layers:
	-	`sha256:4d01e3ce8ef31d705d49465918a5e1cbd4d637cfb18284c6f0ce0bc79bd57c89`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
		Size: 2.1 MB (2131784 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04159756d8a3b51fb8fa577e14a20db26f1049d521e9cf22155cd0c7c6717e32`  
		Last Modified: Sat, 19 Dec 2026 02:16:52 GMT  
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
$ docker pull haproxy@sha256:bb90e028aec9cf31836122a384e072a87cc511d6d5ecf0f55d0e2005c547c920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48636820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a83ae7fc59a8dd6dc963325400da2b43ab5685c2ecfb98078255e6b6fa4d7e79`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:41 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:41 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:36 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:36 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:36 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa2d23ea5bf040317ac3945f547fa1afe4109a9886a3e24ca9bf528233d87e3`  
		Last Modified: Sat, 19 Dec 2026 02:14:44 GMT  
		Size: 1.6 MB (1561964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e915db74e617ad70d0b259acc1472bdd11cafdc04e5db404d269bde817d78c4b`  
		Last Modified: Sat, 19 Dec 2026 02:14:25 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3f24fee977f59491d98af956ba8473d7a5d024a5dd5c6faf175b84b9e87f710`  
		Last Modified: Sat, 19 Dec 2026 02:14:44 GMT  
		Size: 15.6 MB (15628153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5319d202f19f45fb6c3d536abe63ba69bd45853007a160a03b3fafec31cd6ceb`  
		Last Modified: Sat, 19 Dec 2026 02:14:43 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:f63cdd1dad02c4259d54dff1fdd3aba9f85a99a7893c1f967837a2543a4ab01c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1869d91f0af17066191b9762347ab6ef2f4101729aaa4fe31ad4d4aa2549245`

```dockerfile
```

-	Layers:
	-	`sha256:76a6765a9ec4ff305745566e201953f6b89ab377ea556f939822e5ab06ee530d`  
		Last Modified: Sat, 19 Dec 2026 02:14:44 GMT  
		Size: 2.1 MB (2127458 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cab66cda2baebf51b4ef7c6562a78e0b46c412065f974904502cc883a5f711e6`  
		Last Modified: Sat, 19 Dec 2026 02:14:43 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; ppc64le

```console
$ docker pull haproxy@sha256:b6cedbe8439538a912c3cc89fb52b40e89b22dba8a337d9b3a0120352fbd4ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (51963134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5994e3897bf5a39e59a23fa2dbec5cc3366cfcf91f09adc9a0fe6b4448e4c229`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:17:01 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:17:01 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:17:01 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:17:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:01 GMT
USER haproxy
# Sat, 19 Dec 2026 02:17:02 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:17:02 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd4e39d58292e54053741beb8351ba66f0bac80d17678565e7b6c6c8d6272028`  
		Last Modified: Sat, 19 Dec 2026 02:15:16 GMT  
		Size: 1.6 MB (1595817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cd086001f80c90849683ddbc42155b03f686cb48a42db9c5f624950c7f4880f`  
		Last Modified: Sat, 19 Dec 2026 02:15:16 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adfe976ed9e48c860839db4820f2de53d81dc8243c617cec96bf983019d6020e`  
		Last Modified: Sat, 19 Dec 2026 02:17:18 GMT  
		Size: 16.6 MB (16627337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09f0aa93ebe437ec76c2b5c18b0e599e45ef98dce36fc5988b8fbadf191b504b`  
		Last Modified: Sat, 19 Dec 2026 02:17:17 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:7c367bee3cf245fccfc39db21400fd229fa46433eb75ec6bba45dac9590905e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2156484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7b2e45133a9df00ddf604fdab8fda321c4dc8ec202fd97ad96c08f3cca30e6a`

```dockerfile
```

-	Layers:
	-	`sha256:d9ae48175bf67d4dce1221f281cfda473b2252250da705b8c257ad4c3ad71687`  
		Last Modified: Sat, 19 Dec 2026 02:17:17 GMT  
		Size: 2.1 MB (2134075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69ce5801b8a1b4d05bdce26289c27e5999b80619ffc480be0b7caaf3f24cc316`  
		Last Modified: Sat, 19 Dec 2026 02:17:17 GMT  
		Size: 22.4 KB (22409 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; riscv64

```console
$ docker pull haproxy@sha256:a396ee442262d4934d02ac64b804995dfa7707055c86530ef57a29428528019b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.2 MB (45198142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52596e00b72c1d723e0c41e2a7e88fa44356dfeddd5c4a1c496dbf85909f4dac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 11:56:30 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 21 Dec 2026 11:56:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 26 Dec 2026 05:27:17 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 26 Dec 2026 05:27:17 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 26 Dec 2026 05:27:17 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 26 Dec 2026 05:27:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 26 Dec 2026 05:27:17 GMT
STOPSIGNAL SIGUSR1
# Sat, 26 Dec 2026 05:27:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 05:27:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 26 Dec 2026 05:27:17 GMT
USER haproxy
# Sat, 26 Dec 2026 05:27:18 GMT
WORKDIR /var/lib/haproxy
# Sat, 26 Dec 2026 05:27:18 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c679de3827249075b50197bc61033b8d03edc5dfc0539a2388006771506dee`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 1.5 MB (1493191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ef854b50e303b081838884b1eb684f1407e7c7e7aced22223317670e8e308c1`  
		Last Modified: Mon, 21 Dec 2026 12:19:58 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8fd37236931003712a06763251f50afa801b2ca8890aafec9f0056fe2336dc6`  
		Last Modified: Sat, 26 Dec 2026 05:28:53 GMT  
		Size: 15.3 MB (15282223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:040f5faa7e3a30765c38d8999cbed273e4dbc06c9bbcb3ad9a2e593dd071378e`  
		Last Modified: Sat, 26 Dec 2026 05:28:51 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:c77a39f9feea79806d1746713bd3cab7a51b5d26ad6fae40f9f9e11ebef46cf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2147132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f46c5b5d40b7f56b73b34ee87e077b5fccec2233ac1893b49355d2840493ef9`

```dockerfile
```

-	Layers:
	-	`sha256:74ba62af6bd30ba9eb631328ebe1754fbb07ca6b7865b0355052c98a92660b22`  
		Last Modified: Sat, 26 Dec 2026 05:28:51 GMT  
		Size: 2.1 MB (2124723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9610a52687061464bce23e61a20ca73d5b8e030f253726afd94a4de6558479e1`  
		Last Modified: Sat, 26 Dec 2026 05:28:51 GMT  
		Size: 22.4 KB (22409 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; s390x

```console
$ docker pull haproxy@sha256:da75b40c4384a8047e26c26af60051b53a7730d95b139f6fce4d3e90a206a06d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.8 MB (47831129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0248884b11184bbfae53d8cbaadf9a457f7cc71e645626a021ae3b0cfb799a00`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:50 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:12:50 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:15 GMT
ENV HAPROXY_VERSION=3.4.10
# Sat, 19 Dec 2026 02:14:15 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.10.tar.gz
# Sat, 19 Dec 2026 02:14:15 GMT
ENV HAPROXY_SHA256=ee156db85b0fb409453ba8aa0bcca2330dfede50e855e64a562dae4d35f17d06
# Sat, 19 Dec 2026 02:14:15 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:15 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:15 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:15 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:15 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b792bfaac220b720f3ccf6829d37b760ca5c6dc0f326948b1a4471c6d25ab51e`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 1.6 MB (1557140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be1345f2e884843c81c729bdcb6388665714bf1cda819895631842ec593f9f9c`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889e5d5aa63c919674802c9b0dbe1f76221bfe37c0cc5ad29e80c778e8b554c9`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 16.3 MB (16278114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d40d7e7f53295784544340be2d697b4dbd3935f230233528dfb870fba1609062`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:292abad2e4d1d98daec95f8514e12758de53d71ad8e0fbca30cd000d00769076
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7dfdf7343a5d9f27868234afdf8e8a072e76ff419c454d3752dc16c75b9406a`

```dockerfile
```

-	Layers:
	-	`sha256:5ff959446d9abe142f3af2b88195fb238c83f8caebfa7d8cc9cb831fc1f35c60`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 2.1 MB (2131805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e827e677f316968fe4d176cdcf1d04b2d6c816269c16162297f17e1fe5ce48b`  
		Last Modified: Sat, 19 Dec 2026 02:14:27 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json
