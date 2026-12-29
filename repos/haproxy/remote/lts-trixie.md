## `haproxy:lts-trixie`

```console
$ docker pull haproxy@sha256:98a9f77f292242ad3c2ba9b9b684bccc45adb55c8f79682adaa98f392bb2c0fd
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
$ docker pull haproxy@sha256:459d47a2bba9cc637857bc7b5dfc20406e24f7ca7459a51e072ee1645663f645
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.3 MB (47348537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0ff5b785c61a04b4f82d48ce0283128a0271189ea8074ce54a88bbd70b841f0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:03:02 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:03:02 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 22:03:45 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 22:03:45 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 22:03:45 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 22:03:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:03:45 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:03:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:03:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:45 GMT
USER haproxy
# Mon, 28 Dec 2026 22:03:45 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:03:45 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8647b1a7c76e3a77f023e0fa48f48a716259a9af9b536315afad966d0f7f45a`  
		Last Modified: Mon, 28 Dec 2026 22:03:53 GMT  
		Size: 1.5 MB (1538924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5843682ff66ee2fdcebaf4526ec5fb530453a2d8d61867c014435c2e15e46303`  
		Last Modified: Mon, 28 Dec 2026 22:03:52 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635a82ce89f5d39f534bfa78c0d9e90bdbf8f76ee799bebbe9b5aa6ba2aa7906`  
		Last Modified: Mon, 28 Dec 2026 22:03:53 GMT  
		Size: 15.9 MB (15878160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688d8173da417923b22e1fd9d1735048ada34645f26d92804a29bf6ae3a0e9f3`  
		Last Modified: Mon, 28 Dec 2026 22:03:53 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:1374c5aabeb7badaeb985e057965aae652b0ec82d56f665e4afa77d98f5dc1a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2152711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e6504af5695cad814eceb60ef6f8ce5d7f638407f68de3dbff3673c999a839e`

```dockerfile
```

-	Layers:
	-	`sha256:9597a52c46cfec8f6e55f10be5355c3e57ed305967f998db010955cc656ad78b`  
		Last Modified: Mon, 28 Dec 2026 22:03:53 GMT  
		Size: 2.1 MB (2130361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f63b3edcd1f3d3f75d46e26d6b887bffe925b24e4ec214824a28826eefcecd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:53 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:d8c1cdd0ee1222468282319f3db4305e941e2e775bec207fd22118e323e4e5d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.7 MB (45686241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29d1bb73b32adbcb5d44d2b258043b049393aeb4b87516503ad25b420fa4d4f1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:47 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:47 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:47 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:47 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:47 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:47 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:47 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:47 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:47 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18ff99503e4198b9c6bccd18eecea33b53048907921d1676645462320ad06ac8`  
		Last Modified: Mon, 28 Dec 2026 21:57:54 GMT  
		Size: 1.5 MB (1492677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3eca3aee0eacc495b4a738180b281c30126045bc856deea29592bc2fc0d51fa`  
		Last Modified: Mon, 28 Dec 2026 21:57:54 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e53f65b08a7cbd6dc962ebc187c61450287b5c86b0aa9160baa5af0c87003a7`  
		Last Modified: Mon, 28 Dec 2026 21:57:55 GMT  
		Size: 16.1 MB (16095527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc5d517f026d2cda280d3ff2d527ba98758288f45d481f6ecf69cfc0222608a8`  
		Last Modified: Mon, 28 Dec 2026 21:57:54 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:9e5683ae957c534e25767d3203ef1baa8352ae6449b7d0468fac16cdbe0aa67a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4858c1526e06af3ef0e90d50a81ac0c43fcd87092ab75efab3239f16c0f1e83f`

```dockerfile
```

-	Layers:
	-	`sha256:bd1074f27e662776cc80ef668f7860233c0f781769658c4e2e247ea5a3e5e1f5`  
		Last Modified: Mon, 28 Dec 2026 21:57:54 GMT  
		Size: 2.1 MB (2134802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b80a4b76bc889a83cfa78b88603e73e3adf5bcef0aeaa439f5b5e82c5160453`  
		Last Modified: Mon, 28 Dec 2026 21:57:54 GMT  
		Size: 22.5 KB (22472 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:d78ab006a58c04a2b7561f9da365622e743f742b9c77132829bbd173fed36543
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.7 MB (43673750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0ca01f8494d28e5616ac33f6af4cd619ea202fc0eda1377780381f7545a5e50`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:24 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:24 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:17 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:17 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:17 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:17 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:17 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:17 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:17 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972ace960ff237d32e80aa15ff7f1f0cb136fa250c706ad606961b214563926b`  
		Last Modified: Mon, 28 Dec 2026 21:57:24 GMT  
		Size: 1.4 MB (1447499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:687e0ddacdaaebac207a1b0d787204c50aa938d71eed61f423744ac5be2ee8ab`  
		Last Modified: Mon, 28 Dec 2026 21:57:24 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4878c7d64973c652799eba605612a7deca69b9e9808112900a6bf13e6d0cd207`  
		Last Modified: Mon, 28 Dec 2026 21:57:25 GMT  
		Size: 15.9 MB (15875870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b1e6fdb455e8d96c8ad1c0cd8ff9370496cf708aa85a67e5a94b7355b82aa89`  
		Last Modified: Mon, 28 Dec 2026 21:57:24 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:51bad36e48be6de5856d45b765c135f66e516e544451c393148bbdf6dfbd0324
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ba3c935e6d09d7a29bc01dec9b1f0acb76f5fdfc2642ed6706e17c231e82a5e`

```dockerfile
```

-	Layers:
	-	`sha256:47518dab53ed36633786b84b5b7c9201ebde39fc3741852e788d03bb2a6c0803`  
		Last Modified: Mon, 28 Dec 2026 21:57:24 GMT  
		Size: 2.1 MB (2131784 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fe504567bc811632ad5318747ba003976f2896500aa98dd32a5f986273bd22c`  
		Last Modified: Mon, 28 Dec 2026 21:57:24 GMT  
		Size: 22.5 KB (22472 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:38ba0143436060f9df5f4ae18a3fcb9d089bdc2675545a70cb459c9d88e6b5da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47542681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d910cde919e54db708bdb9d68a1f239e59a7b66557d3f79bc3e904286cc8c8df`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:12 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:13 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:59:57 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:59:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:59:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:59:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:59:57 GMT
USER haproxy
# Mon, 28 Dec 2026 21:59:57 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:59:57 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17b7d5d4e8d77d820d50d4ab579c76b80befabb45c375d43add7b5a4dea69685`  
		Last Modified: Mon, 28 Dec 2026 22:00:08 GMT  
		Size: 1.5 MB (1520614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0be72ec86a0f30bf9207819e1f1371a0e7fe2226144bc057224df5ec2ebf1765`  
		Last Modified: Mon, 28 Dec 2026 22:00:10 GMT  
		Size: 1.2 KB (1164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb32ae095d447ca969f1d246b2a016754d9f66883cb65f9714db348244141f04`  
		Last Modified: Mon, 28 Dec 2026 22:00:09 GMT  
		Size: 15.7 MB (15736131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:588d5070aebb4277bd1860ce964f8e5e14b24a188739417dffc5ebae30cc9187`  
		Last Modified: Mon, 28 Dec 2026 22:00:10 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:bb5266300958ec16d4be6103f00cc7c9d07a2a4ed2a49e79748217971b3654f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e004db34adfbb92aea35c2bf42f782fd7a7f30fb3a213ef93512e225aa655b1c`

```dockerfile
```

-	Layers:
	-	`sha256:5bed757e25053a8fd2fb5434c0935c76738a17a6657f90e5edee88070274dd22`  
		Last Modified: Mon, 28 Dec 2026 22:00:08 GMT  
		Size: 2.1 MB (2130666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29d6cfcb91e69a3cf713931ea8efdd351ce2437eefe899cb33b7542b34d7a1d6`  
		Last Modified: Mon, 28 Dec 2026 22:00:08 GMT  
		Size: 22.5 KB (22508 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; 386

```console
$ docker pull haproxy@sha256:94ddf28704693341d4e9934e3d58a8bedfa3c9bb50e4a56755ab7a9a4979316a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48649150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5aef673a4581ed169773f27cd95f14cf7a3b79228ad42dc061f4d1432d6ea38d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:56:55 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:56:55 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:53 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:53 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:53 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:53 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:53 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:53 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:53 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:53 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:53 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0010137a94f75c04d0f81d11cd3b12c8f444dfdab3883269dcb70e583bb895f7`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 1.6 MB (1562074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a705d5c4c744da54ff5cf128d09eaf732c0f08364d8b7a060a7d72ee97596a47`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 1.2 KB (1163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed66bcfb0c4dbf25cce5644b940c0cf139b83754a35402ef4e6bac194b862c90`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 15.6 MB (15640367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcdd563a140d97cd0f3495295ddc2484668ad90e44495f325b5a5539e584bf23`  
		Last Modified: Mon, 28 Dec 2026 21:58:00 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:bb761af3233e1c01d6326cb3531e71f7d4aae33973e208944fb1f5a64b4d1be6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c69b814a7f42f4d27fe137a68cc7b43febf2b1b50899d09385379b68506a65f0`

```dockerfile
```

-	Layers:
	-	`sha256:3286967ec78d2cddf4dab4ec37cb99a03bb72860ff525693aefdb6f9ff298342`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 2.1 MB (2127458 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15a5a30273a649b159593cd58f35861510fcdf36fc2ea4082989cbe82725d2e2`  
		Last Modified: Mon, 28 Dec 2026 21:58:01 GMT  
		Size: 22.3 KB (22304 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; ppc64le

```console
$ docker pull haproxy@sha256:1ba1b7e51cba776a85b2c462ce6c1ec359307882628f121308dac9ee2ac1dd42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (51996613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76b129b825f4ed82936dca2efba97b332ba7830a249d3c8b1e242dd1e7a326f2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 22:08:32 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 22:08:32 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 22:08:32 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 22:08:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 22:08:32 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 22:08:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 22:08:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:08:33 GMT
USER haproxy
# Mon, 28 Dec 2026 22:08:34 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 22:08:34 GMT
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
	-	`sha256:751cd50c35dc552c87eb6fae5dfda5a834fdf9695ce5f7a5b72a43dfd7b024fd`  
		Last Modified: Mon, 28 Dec 2026 22:08:52 GMT  
		Size: 16.7 MB (16660816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:652abc4ee1cfb5feda9ed119af50ea456062d409bc2d012967246ee5a7bf7d4d`  
		Last Modified: Mon, 28 Dec 2026 22:08:51 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:24dbcbad00ce8646dfb35024071cb0d08e0c40dff50bf66cf170db79f1a407cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2156485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e1b82fe8623bc87e3fb35bd7d6a94a8fd19499bef06330d2b09a79cf3355c37`

```dockerfile
```

-	Layers:
	-	`sha256:f5e88b5749ca366007fe3916abbfc04f50473249ffb1cef76498ea3e81a31e5d`  
		Last Modified: Mon, 28 Dec 2026 22:08:51 GMT  
		Size: 2.1 MB (2134075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:659b6cd68b229e10dfdec8e1cd110f8e200ca358db0edd1897eb1c43cd0a73c9`  
		Last Modified: Mon, 28 Dec 2026 22:08:51 GMT  
		Size: 22.4 KB (22410 bytes)  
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
$ docker pull haproxy@sha256:135e43df304b410ccff36167248b07941668150fc5af27b8f2238ee45140da65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.8 MB (47843344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36261af155ad347e15dcb0eaa2c73329ecb00b1b4ccaec7732eb94b56c00c7be`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:54:54 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:54:54 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 28 Dec 2026 21:57:38 GMT
ENV HAPROXY_VERSION=3.4.11
# Mon, 28 Dec 2026 21:57:38 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.11.tar.gz
# Mon, 28 Dec 2026 21:57:38 GMT
ENV HAPROXY_SHA256=1aa2b702e4a8a9ee59840cfc93ee267df0184b8d8405807c54795ef91972efb7
# Mon, 28 Dec 2026 21:57:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 28 Dec 2026 21:57:38 GMT
STOPSIGNAL SIGUSR1
# Mon, 28 Dec 2026 21:57:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 21:57:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 21:57:38 GMT
USER haproxy
# Mon, 28 Dec 2026 21:57:38 GMT
WORKDIR /var/lib/haproxy
# Mon, 28 Dec 2026 21:57:38 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c5420d9909004f05a75615d1d450baf3b97d8ff8f1034800caab8781f775675`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 1.6 MB (1557148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c05cd2612c957bea92fda811fb7b2712bddda6f50cebc45414dffb7957cf154`  
		Last Modified: Mon, 28 Dec 2026 21:56:20 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f00dcb5b0e9ab9120063726a08d64189dac3ebff112924bdfeaf0e8c897228b`  
		Last Modified: Mon, 28 Dec 2026 21:57:49 GMT  
		Size: 16.3 MB (16290318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ff8f4d94f3c421989d299b78f5dcac7b69e9d3933e18c8087a87477dbb8f63`  
		Last Modified: Mon, 28 Dec 2026 21:57:49 GMT  
		Size: 450.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:1b62879d047578d5b2bb4b31c01431bf7409179dd42cb1b2b7ecdfc0e08d569b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0eecd352fd5bf1d0c91fbda73c86efccf7e497a9a418b869e8f1c958231719a`

```dockerfile
```

-	Layers:
	-	`sha256:f378201c11d877eb42321eee42a8bfe19df7fd93ae97b08e59a20d0e133cf813`  
		Last Modified: Mon, 28 Dec 2026 21:57:49 GMT  
		Size: 2.1 MB (2131805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f19481edc019274558eee91d0c6327f73075ba435c25bb811318362c4abf501`  
		Last Modified: Mon, 28 Dec 2026 21:57:49 GMT  
		Size: 22.4 KB (22350 bytes)  
		MIME: application/vnd.in-toto+json
