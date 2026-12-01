## `haproxy:lts-trixie`

```console
$ docker pull haproxy@sha256:39bdd1c7c84c0ecdf74a3c72163195d2debbb6aeb0518059cb9bd88763fa38ac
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
$ docker pull haproxy@sha256:78e7c2400c9b8029f50b24dc531b601f0ac9aefdda82d62a44e23e1bca229306
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.3 MB (47260029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:489b8c61891d75c9dd0e570c78ae5f1cb76bd57bca868409bcc4d4cae773f712`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:36:24 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 21:36:24 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:37:09 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:37:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:37:09 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:37:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:37:09 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:37:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:37:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:37:09 GMT
USER haproxy
# Mon, 30 Nov 2026 21:37:09 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:37:09 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7f6079b69de5e1861091c7e04eb5bd03d76197b72a62950fb84eb13efe9e67`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 1.6 MB (1578406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7a807b44bcdf747baee6f0ea11419cf50257c68f55b605e2bbdf03af4012174`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:689a76c3d9d029222cd252697411a874c83450ce6a67381765ed24bcc07905b8`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 15.8 MB (15837803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d2eff09c498ec7b0e6400b99d1fc33d961a540ccf225e02edf9e8b15c14306`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:3f6b7b3f33b639f72452d67af8a4f9972454b7929092d145d3111364897556a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed1f11fd56a58ce3ad245d2c66ecb681eddc2571e3915eea7779a77f145e44aa`

```dockerfile
```

-	Layers:
	-	`sha256:832295ede8b8dc33843d373d9f609a1f972583f288399354495e7c79043b7327`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 2.1 MB (2119155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:607f5e88002425fbe6028c17f617a4b2540010b16cab3d080ef0e1f73f430a2f`  
		Last Modified: Mon, 30 Nov 2026 21:37:17 GMT  
		Size: 22.9 KB (22940 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:a3662417ed3c4b238aedc8b5cc1bcf2bd4914ca002c1a887ea70fc249be360db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.6 MB (45592464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e54dba6707e35e58a8e9e79dff4b8da4696fa6634306bd4b5b48a68a0ba1e5e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:33:15 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 21:33:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:34:18 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:34:18 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:34:18 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:34:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:34:18 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:34:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:34:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:34:18 GMT
USER haproxy
# Mon, 30 Nov 2026 21:34:18 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:34:18 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cd07dd500c70a6045e60e48ffd7f0588defc6d10995c2f1d2ac6b8eff2864c9`  
		Last Modified: Mon, 30 Nov 2026 21:34:26 GMT  
		Size: 1.5 MB (1532960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4b11560f12ceac0ef872056cf490cefd4f0ebb4cad3daaa521c578e3f86101`  
		Last Modified: Mon, 30 Nov 2026 21:34:26 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1da40fd1f33e3e974bed3117266cf5aaf128111904f2550357c90db9cb97e535`  
		Last Modified: Mon, 30 Nov 2026 21:34:26 GMT  
		Size: 16.0 MB (16049082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a19f47bdb0b681c61aa58d377d8990487b00ab4026914b86adce9cc492d46a90`  
		Last Modified: Mon, 30 Nov 2026 21:34:26 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:20d99b39743ebf921ff76993b0481d12f08366371bfa24fda643dfb6e46c0a6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2145228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3433e6f0bcbb82259aa5319bae5546a7b2454a6e20ec39b8124805a5d75821e`

```dockerfile
```

-	Layers:
	-	`sha256:7cfaa9a72141094834d56b2a017edf5692cf88379e1b488aa92dee5d0ef6f1e4`  
		Last Modified: Mon, 30 Nov 2026 21:34:26 GMT  
		Size: 2.1 MB (2122151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1e126646d671e465bc441db1a0048ea20d55021369f4d122ecfb7f97485497e`  
		Last Modified: Mon, 30 Nov 2026 21:34:25 GMT  
		Size: 23.1 KB (23077 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:581bd6e2b69714559de99889333e33253cde92498dac19c7ecbd5f4f91dc2e6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.6 MB (43581857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b94aba716a1270138d5dfd35b4127289869baa02082b849b3968d6b579e22371`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:31:40 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 21:31:40 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:32:34 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:32:34 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:32:34 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:32:34 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:32:34 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:32:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:32:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:32:34 GMT
USER haproxy
# Mon, 30 Nov 2026 21:32:35 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:32:35 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0cc274a0d4decf73b0ed1bf0f67db7d93755b2bbf557a2495d14f0503c20d53`  
		Last Modified: Mon, 30 Nov 2026 21:32:42 GMT  
		Size: 1.5 MB (1487534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00c4475c693053223513c863cebd220a155b4bf17adec64a96d4eb71ea9117a7`  
		Last Modified: Mon, 30 Nov 2026 21:32:42 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b5bc56f591f10809aa25279d5e5b775b04ed7849105b2c88d9e7e88bcfaab1f`  
		Last Modified: Mon, 30 Nov 2026 21:32:43 GMT  
		Size: 15.8 MB (15830225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a99077d289ccf1f66b1da9b50839ae68c97aa42fb6041a627298fc6c61feefc`  
		Last Modified: Mon, 30 Nov 2026 21:32:42 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:b9307a70561630b41c4a22837303a01d8da9d64bc551b9eb667f2047b99b4a39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2143672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18663b247371ceabab7770f6c49dbed559fe36e05d3d59b6b6cc3c2a61ca6d06`

```dockerfile
```

-	Layers:
	-	`sha256:6e776e4f9c8949ad4c6703d67de6f2f905bec973be73a07ac7c961b48149f561`  
		Last Modified: Mon, 30 Nov 2026 21:32:43 GMT  
		Size: 2.1 MB (2120594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ee1de3e4215e3caabcac32cce202fd853d4801a50f1b53bf9245c52fa7481c49`  
		Last Modified: Mon, 30 Nov 2026 21:32:42 GMT  
		Size: 23.1 KB (23078 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:2f820fc66d36132bbaeba5e18eaf5ec9c8606eb810a157f2c6762afe6c69d9cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47456581 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ba71e8f2c23f1f4ce40eb9219e2f6ec935b7dfa7731f1f922a83e2327c33da0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:28:53 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 22:28:53 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 22:29:43 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 22:29:43 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 22:29:43 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 22:29:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 22:29:43 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 22:29:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 22:29:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 22:29:43 GMT
USER haproxy
# Mon, 30 Nov 2026 22:29:43 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 22:29:43 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43591cc9628048e2faa206808435836848a2a8745f0b8d06917c0bf74d3aa185`  
		Last Modified: Mon, 30 Nov 2026 22:29:52 GMT  
		Size: 1.6 MB (1560480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5145d12c8cd296cffd7dbd62ba028a2365e15ef6eb6fa599d3bd4ddbb10ee4b`  
		Last Modified: Mon, 30 Nov 2026 22:29:52 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:655adbc796c81e8f665f2d14394c26633ceadda28ab443fd16bdff3fe2fdeb8f`  
		Last Modified: Mon, 30 Nov 2026 22:29:52 GMT  
		Size: 15.7 MB (15696432 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79e6a42cc3671de1d4538959d9840e4adfd199e14c85afaf860c34e1aabf4657`  
		Last Modified: Mon, 30 Nov 2026 22:29:52 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:82cbdaf853b978d3fcde4893cb1b74348c1d48946200139d43fe207ba7bc5940
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2142578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1ea6ff14fb2165129a29b5657f12c55be0691422e6142140126d01924ecb156`

```dockerfile
```

-	Layers:
	-	`sha256:528af57fc4ed369015010f67496bd2be2d090bcefb45a39eaa5410f0b3f258b2`  
		Last Modified: Mon, 30 Nov 2026 22:29:52 GMT  
		Size: 2.1 MB (2119456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ca587e9ab2400d4291684ec124e2e3681bd56f2877d39adcd929f491ffaca26`  
		Last Modified: Mon, 30 Nov 2026 22:29:51 GMT  
		Size: 23.1 KB (23122 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; 386

```console
$ docker pull haproxy@sha256:0004314e65eb101c0d23c304ce7b45301512a4c26cfe96c48874a33d90d1d4a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48555902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957cc38c308da8ca32bb85e8a02583a38ac90fc71fa91b2584585610336bf29d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 21:30:14 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 21:30:14 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:31:13 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:31:13 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:31:13 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:31:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:31:13 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:31:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:31:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:31:14 GMT
USER haproxy
# Mon, 30 Nov 2026 21:31:14 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:31:14 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aaa64ce9900aa08b9cfecdb75444442108741cbb496ca3d6983bf147ac4cef0`  
		Last Modified: Mon, 30 Nov 2026 21:31:22 GMT  
		Size: 1.6 MB (1602265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf97ffa6bf6fb2200536d9f8820c9d2d26b8f298c55ce1806dcf92903381b955`  
		Last Modified: Mon, 30 Nov 2026 21:31:21 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40ae38494b079af5dc57c4cf232949a47ef51c7bb06750ba316caf8ffa8d180`  
		Last Modified: Mon, 30 Nov 2026 21:31:22 GMT  
		Size: 15.6 MB (15594079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b89bec3050ab6beca95a5ca690f302835880eeba7ed7176e0c6a8f04e51f039`  
		Last Modified: Mon, 30 Nov 2026 21:31:21 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:68b3a90e9c3bdedd843fbff1e2faa9f3001e848a8730388dfaa7510f07c1541f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2139210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adf95d4cf06168b5565d44f95dec1b3444bd71dfaf175bbcc8e0f077d3ffee95`

```dockerfile
```

-	Layers:
	-	`sha256:e9efc91988fa946f900f95529a177218852c04bd934ebc6d9846a59285441e1e`  
		Last Modified: Mon, 30 Nov 2026 21:31:21 GMT  
		Size: 2.1 MB (2116326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e836c31752132cac24e22c08a0cd63d4e497139f060a2820d6b2800f03f351f8`  
		Last Modified: Mon, 30 Nov 2026 21:31:21 GMT  
		Size: 22.9 KB (22884 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:lts-trixie` - linux; ppc64le

```console
$ docker pull haproxy@sha256:9f7ec0d7145a7478104675f00ab8080922fdbdb12db7a597aa4b5f683f4ba931
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51904111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea5286d6a5dc1d240c2f1085f22d3404324683699851e0547218a162e41ff790`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 02:29:49 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 26 Nov 2026 02:29:50 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Tue, 01 Dec 2026 00:44:21 GMT
ENV HAPROXY_VERSION=3.4.9
# Tue, 01 Dec 2026 00:44:21 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Tue, 01 Dec 2026 00:44:21 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Tue, 01 Dec 2026 00:44:21 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Tue, 01 Dec 2026 00:44:21 GMT
STOPSIGNAL SIGUSR1
# Tue, 01 Dec 2026 00:44:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 00:44:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 00:44:21 GMT
USER haproxy
# Tue, 01 Dec 2026 00:44:22 GMT
WORKDIR /var/lib/haproxy
# Tue, 01 Dec 2026 00:44:22 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:168a0d511971bb818db5b1c46698412a6176b0a55b30be1774fae6993a459011`  
		Last Modified: Thu, 26 Nov 2026 02:31:33 GMT  
		Size: 1.6 MB (1635970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b88657e533762914bc9a0236a225504e24e0a7564c294625a131e9e1a8d489fc`  
		Last Modified: Thu, 26 Nov 2026 02:31:33 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c74c2456741ffa559f6a18eb88c5e34a51155f6862ee45bd5403583216c1f34`  
		Last Modified: Tue, 01 Dec 2026 00:44:38 GMT  
		Size: 16.6 MB (16613863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a05cfa3a40f51233c35fee83de3d081f7600f48c00b5b46bd21aeeffbcf3b77f`  
		Last Modified: Tue, 01 Dec 2026 00:44:38 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:fdb8674c75a4af6f1814489d9bd10a856c8e825cc05c977abe1109df73f4f51c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2145725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdd54c24c47a4d0d58ccc44e4329b366b80d52d55fbd75085a8a2d3f4820fb2d`

```dockerfile
```

-	Layers:
	-	`sha256:33f3f079bbaef22c45c094653b8ecd47a2484ee93d47b29e16996ffbfd3309a7`  
		Last Modified: Tue, 01 Dec 2026 00:44:38 GMT  
		Size: 2.1 MB (2122713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:199ab24b75cbeede2181617990566c0e142205336479c54cfcd53f481747377c`  
		Last Modified: Tue, 01 Dec 2026 00:44:38 GMT  
		Size: 23.0 KB (23012 bytes)  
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
$ docker pull haproxy@sha256:4c3c95ef66417565d68ce1871658549795bb62b7f9ec49941ea1f7aee31fa58d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.8 MB (47768603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f82976e771bd07e1ac7515a2f6e846f86b02ef6623cc90a8934ce8639c6440e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 02:11:21 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Thu, 26 Nov 2026 02:11:21 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Mon, 30 Nov 2026 21:31:30 GMT
ENV HAPROXY_VERSION=3.4.9
# Mon, 30 Nov 2026 21:31:30 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.4/src/haproxy-3.4.9.tar.gz
# Mon, 30 Nov 2026 21:31:30 GMT
ENV HAPROXY_SHA256=896c55b6029ec2a841617e92a327a335f36a8968e7d51a47eada159673c2f320
# Mon, 30 Nov 2026 21:31:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Mon, 30 Nov 2026 21:31:30 GMT
STOPSIGNAL SIGUSR1
# Mon, 30 Nov 2026 21:31:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 30 Nov 2026 21:31:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 30 Nov 2026 21:31:30 GMT
USER haproxy
# Mon, 30 Nov 2026 21:31:30 GMT
WORKDIR /var/lib/haproxy
# Mon, 30 Nov 2026 21:31:30 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38e0ee9a9e505e4d6b7e6ade5532e60ad22a76c72db79d854454a91327d7f7b3`  
		Last Modified: Thu, 26 Nov 2026 02:12:16 GMT  
		Size: 1.6 MB (1597172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9654ebbdea833c35d4ecf29d69067532f3a31b5dc65f5bde40b006bb836326c`  
		Last Modified: Thu, 26 Nov 2026 02:12:16 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4dfd50eca438b61293670ef5060e91a3f6319d785ca09a083955055e0b710eb`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 16.3 MB (16259766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4bab262b236c269a51df414fa31b5268e752b4cef88b139eb14ef24bb5827ea`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:lts-trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:5ef6cb6782bd9a7cfe6df015366df2720895d539d5b2a41901d29fe26ca72974
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2143539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94f5833abd9cb4df49254553611bc02da6829346ae7a85d1c651b495dd1fe400`

```dockerfile
```

-	Layers:
	-	`sha256:43ccfe5504a2c9fa59c50a0cd97ff00059b9c1da6def2850763c542003337fab`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 2.1 MB (2120599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ff4e3df54499e601fd9f4000db0e15b5f05cbe86b88002eaffcca66d5b7b8e9`  
		Last Modified: Mon, 30 Nov 2026 21:31:44 GMT  
		Size: 22.9 KB (22940 bytes)  
		MIME: application/vnd.in-toto+json
