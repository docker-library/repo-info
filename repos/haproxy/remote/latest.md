## `haproxy:latest`

```console
$ docker pull haproxy@sha256:8e9182bf83d4041bf75e9903935b82df810cc63ab2565621349506aa9f5cba38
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

### `haproxy:latest` - linux; amd64

```console
$ docker pull haproxy@sha256:550ce648be70eba82d0633adaf0554618abb4c4e61cab750592bd24035d247de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.5 MB (57466874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a772d21cf344f699317ea2c13f16aee36cb3c0c5cb8eda249b71a1c46f13734`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:40:58 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:40:58 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:41:49 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:41:49 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:41:49 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:41:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:41:49 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:41:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:41:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:41:49 GMT
USER haproxy
# Fri, 18 Dec 2026 21:41:49 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:41:49 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72dded71043197f64dbf3dc612a6e2897c674ec86d3ddd856d9b1832396513cf`  
		Last Modified: Fri, 18 Dec 2026 21:41:57 GMT  
		Size: 4.6 MB (4554892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666a40c36f3b4578874b1266a1863753a66e952893dc043b39fbb1c6fe52e268`  
		Last Modified: Fri, 18 Dec 2026 21:41:57 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a838a1b5e704ab1bc6826a8a8d4983891125403bac536e812bba743e4167ee5`  
		Last Modified: Fri, 18 Dec 2026 21:41:58 GMT  
		Size: 23.1 MB (23068159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52986cf0909e4d3310ac0e2f1504e6c102e52da0c1fe67ef9ad949701d941c1f`  
		Last Modified: Fri, 18 Dec 2026 21:41:57 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:297a757fffc970ed4e9df7d1efe09e89c9c51cddfd99964473a05f8e4ca4051d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2152583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98625a23045f084db435a5fc33e4396aaa7c102f75be3debf4751606b16e48a4`

```dockerfile
```

-	Layers:
	-	`sha256:aafbadbc66f4e4f354889889b229f6446d3c92352adb67fbe5f906708d8039ec`  
		Last Modified: Fri, 18 Dec 2026 21:41:57 GMT  
		Size: 2.1 MB (2130245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd76882c7b1d69858af49cefd901d7351e1157e16e593fd9ec61853cd3b7864d`  
		Last Modified: Fri, 18 Dec 2026 21:41:57 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm variant v5

```console
$ docker pull haproxy@sha256:73fcc140c8b7805ce908e6c2132b6dd2ec5af454e7b81caccbae17ce9fb08ae2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.0 MB (54987945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97ad4fac0cc20bf2afa5d9e5a08174d7ba3ef790edc3ab8b3fea5b5ab7ad63cd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:35:07 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:35:07 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:36:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:12 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:13 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:13 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:469826464a545c93726fea4357a90d94a14e90ffa308d8b4e2080531c48f7d4f`  
		Last Modified: Fri, 18 Dec 2026 21:36:21 GMT  
		Size: 3.9 MB (3925070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70fe5da903938df78218e5773cc59e6f20c3945491b198af827ccb1c68cc623f`  
		Last Modified: Fri, 18 Dec 2026 21:36:21 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d4b3c3722eed4ed53c199e02bbd07bb80e22103422dd48f35e1e5262741c116`  
		Last Modified: Fri, 18 Dec 2026 21:36:22 GMT  
		Size: 23.1 MB (23052450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ff7dbfeb3f8fc5737b7b801e161fd65354e508cf357f9db1dc502a88b02ede`  
		Last Modified: Fri, 18 Dec 2026 21:36:21 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:13601b6b25d12417e5b388b5217b6cd6edf7d41febc228338c04a1a44c9f2007
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:418b57392c89c61ebaec50bf114554444eaa53b33a6f138b77175626c84afa25`

```dockerfile
```

-	Layers:
	-	`sha256:49445d237eec771da7e484b25aa026d5eb73ba52685b5be052eb4e14c55619f1`  
		Last Modified: Fri, 18 Dec 2026 21:36:21 GMT  
		Size: 2.1 MB (2134686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:083c00c5d819e95c70e5a1f2f4bedbe53d2c8a1e575024a2ea916530d05e46b7`  
		Last Modified: Fri, 18 Dec 2026 21:36:21 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm variant v7

```console
$ docker pull haproxy@sha256:c037cfbda7470e70d9d5d64419e7ccc2ca0bb9d93050fbe9338a009d8b22f486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.5 MB (52474861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67a92111f39234ab3542b25911c0c50390f38a9e08f3c2eb7fa9b8c52b8b5702`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:34:58 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:34:58 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:35:56 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:35:56 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:35:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:35:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:35:56 GMT
USER haproxy
# Fri, 18 Dec 2026 21:35:56 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:35:56 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b19109290b26403dcb9d1cef4176e9ca55d7e924848732e10efc62a715957f`  
		Last Modified: Fri, 18 Dec 2026 21:36:04 GMT  
		Size: 3.7 MB (3706861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a06dca1e6b5eced2e97af694b988f092869c00599e078eaa79306f44c3d2b38f`  
		Last Modified: Fri, 18 Dec 2026 21:36:04 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0d60713a1c5891db217d98e4795df6188e36af371ce9f46572254d50fc6309`  
		Last Modified: Fri, 18 Dec 2026 21:36:05 GMT  
		Size: 22.5 MB (22503899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4134b6c49ad12914d034b6473d1ee3e7ad0e8b65d31b493f2546af4ce03c61a`  
		Last Modified: Fri, 18 Dec 2026 21:36:04 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:56fd6868da3baf05f2d94a8052b2b7055add7726d07c38a67cd84b539cfea989
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c7abc7d9c55f5d44fc711bd09c05f1d8f6693603fd704ae452e1c6d6e4cea82`

```dockerfile
```

-	Layers:
	-	`sha256:c7137cc9215f6c9168e7f25971f3dfb527338e5ad8c3e009726c73f898b0c8de`  
		Last Modified: Fri, 18 Dec 2026 21:36:04 GMT  
		Size: 2.1 MB (2131668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6eb94fa9859502aadfd1e7551492d21d3e90eaf11691b95c487f229421230f19`  
		Last Modified: Fri, 18 Dec 2026 21:36:04 GMT  
		Size: 22.5 KB (22460 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:6abf69ab344bd7415468870115d1820e23258ec4eb62484417b843018c347acf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.1 MB (58089750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b522322adb45f1ef7d71c823d4388be94de3331cf7c0c00bdbed19c424eb38c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:38:32 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:38:33 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:39:23 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:39:23 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:39:23 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:39:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:39:23 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:39:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:39:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:39:23 GMT
USER haproxy
# Fri, 18 Dec 2026 21:39:23 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:39:23 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb5d517fb789a96168e90ae45a9988d2c454f982fe6b7d7386386f6c07247ba`  
		Last Modified: Fri, 18 Dec 2026 21:39:32 GMT  
		Size: 4.9 MB (4899046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01ffeebceefc37e9155139705570536810b88f71ac9aaf3a581fbc34572a40c0`  
		Last Modified: Fri, 18 Dec 2026 21:39:31 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb5451a66f1791efd5a9adc9662870b65110428fdf4b6f7f3c46ccd772c726d7`  
		Last Modified: Fri, 18 Dec 2026 21:39:32 GMT  
		Size: 23.0 MB (22991028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4cb07ec46dcb850bf735ddfabeffa4cfe9bfb5eacf01da0f3170d5eca112334`  
		Last Modified: Fri, 18 Dec 2026 21:39:31 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:eeac9c552450a8d51cc74dc1348f48ad0193c672d2da0305c723220498733ad9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153045 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27a201884f29a67514f2932eba0f105580d18a31562179f4cb46adc47a59eac5`

```dockerfile
```

-	Layers:
	-	`sha256:4940024d5febbb8b221b039a35325b671783d538f7cf1c0814477741f302a717`  
		Last Modified: Fri, 18 Dec 2026 21:39:32 GMT  
		Size: 2.1 MB (2130550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fbd051f40786fa66cc4e199c7140578ef2bf0269842ea356c11577b23b2398a`  
		Last Modified: Fri, 18 Dec 2026 21:39:31 GMT  
		Size: 22.5 KB (22495 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; 386

```console
$ docker pull haproxy@sha256:da7d6600caa965b009c4965555805541a161132afb180cebf59171b6e5e6be87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.3 MB (58301988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce4d9e4146da6d311f26b121a46195d5730d978ab7d030a6444c5377c7968494`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:35:11 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:35:12 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:36:12 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:36:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:12 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:12 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:12 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15cf01939b7c171cb7a8541ec5468237229f6ca1647197224d6d539354906350`  
		Last Modified: Fri, 18 Dec 2026 21:36:20 GMT  
		Size: 4.5 MB (4511599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2260d0081d8352419d34f38e7adaca795103aaeea0a0ceb309d57f7eb060076e`  
		Last Modified: Fri, 18 Dec 2026 21:36:20 GMT  
		Size: 1.2 KB (1164 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67029955ddab3bfde7f00825b4819f8c0d4ef49efeb5a6d5fe29f8cfe47472da`  
		Last Modified: Fri, 18 Dec 2026 21:36:20 GMT  
		Size: 22.4 MB (22430826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da7c1a5e779e0e24cd0393fcec157e934858069d18cc42c25b9ebaef58ea5dd9`  
		Last Modified: Fri, 18 Dec 2026 21:36:20 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:8f573ed8ffd6d0a3538ae07793d21f5052f730e42f72255bdd22d78979b0ae2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2149634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:713467fb4d9172dd1cb65535a41c4899272202c821e668255a748407b1e84db9`

```dockerfile
```

-	Layers:
	-	`sha256:b252b6f5e8ffd505ae301e229990e1fa0dc27fb97fc6804b554efe1a6cf3211b`  
		Last Modified: Fri, 18 Dec 2026 21:36:20 GMT  
		Size: 2.1 MB (2127342 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c72cb1f7b06b66b837e82a0196c5975189989008b2216f9a3472a29403e7efe2`  
		Last Modified: Fri, 18 Dec 2026 21:36:19 GMT  
		Size: 22.3 KB (22292 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; ppc64le

```console
$ docker pull haproxy@sha256:016583c842a6344b51901eaea7eaba49bcc8ca9c1286b8b57b6660e5da493651
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63246302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca81425b0d034b31aab4f0ec2c271aed892610b98b3c23ec91064ab5993d4a74`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:45:13 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:45:15 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:47:42 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:47:42 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:47:42 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:47:42 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:47:42 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:47:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:47:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:47:43 GMT
USER haproxy
# Fri, 18 Dec 2026 21:47:43 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:47:43 GMT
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
	-	`sha256:35daab98ab851063483b23c66fa8bb5152b77543871c7ae7f1db13c88b16c396`  
		Last Modified: Fri, 18 Dec 2026 21:48:01 GMT  
		Size: 24.7 MB (24738080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aebddce499dd2a94869adee4698782ddac44f1b3d88cf4dafe0e8e1f16358f2d`  
		Last Modified: Fri, 18 Dec 2026 21:48:00 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:93997d339910278a7087e9716a8620abe74f033b308d9b6a78e2500a5266cdd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2156357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c42b4f8128623d12b02c79d5314cdaa51578f54ad5d37cbf2aee67766056338d`

```dockerfile
```

-	Layers:
	-	`sha256:02cb68f364c1fddb5f16a9643fdfa23181b50beaec22a85fbfad990aa67aa95b`  
		Last Modified: Fri, 18 Dec 2026 21:48:00 GMT  
		Size: 2.1 MB (2133959 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c64d2b789a7fed0b7abb7886bfa219b6f7047f50528364dba09079c27a81a4cf`  
		Last Modified: Fri, 18 Dec 2026 21:48:00 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; riscv64

```console
$ docker pull haproxy@sha256:aaf3928ad4091621c7fe88870d9ec6ceecb0a3d2ad7392975a5abcaae645d511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.0 MB (46046898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2a654c9b100b7d36de2e06da999b0aae2cd72a92d9302ba0aedb3fea59b03c7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 23:36:31 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_VERSION=3.5.0
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.0.tar.gz
# Thu, 03 Dec 2026 02:28:12 GMT
ENV HAPROXY_SHA256=0b020ef39f9dc4eaa1e27bbb66c857666bbf0564530153fe4adf66fd62924d6c
# Thu, 03 Dec 2026 02:28:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
STOPSIGNAL SIGUSR1
# Thu, 03 Dec 2026 02:28:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 03 Dec 2026 02:28:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 03 Dec 2026 02:28:12 GMT
USER haproxy
# Thu, 03 Dec 2026 02:28:12 GMT
WORKDIR /var/lib/haproxy
# Thu, 03 Dec 2026 02:28:12 GMT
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
	-	`sha256:288c080f5eaaa57d7cd95433eca40db62e54c9fe6b18d2329da25cd278be27a1`  
		Last Modified: Thu, 03 Dec 2026 02:29:35 GMT  
		Size: 16.2 MB (16178356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a83dd1f413a86325dce3a761ab2a41b8501bc01cfb1509f450880ac33513b4f6`  
		Last Modified: Thu, 03 Dec 2026 02:29:33 GMT  
		Size: 450.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:88a08fa36e3159f60d2f9ee67dfc481946d20272861e231641355d69fce74eb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2134888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d3f91ea69acebbb55c3abf16e2232f628bf8d358e8c139ae96b29b49c8e671c`

```dockerfile
```

-	Layers:
	-	`sha256:5b385580642a0be4f436082cfd8b1035c4d055b1160efdbc3d77d73eaa8462f4`  
		Last Modified: Thu, 03 Dec 2026 02:29:33 GMT  
		Size: 2.1 MB (2112490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c81fe0037512e12a11ba0b3e22e7b668e56fa4bf155b96837bc063f91889b569`  
		Last Modified: Thu, 03 Dec 2026 02:29:32 GMT  
		Size: 22.4 KB (22398 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:latest` - linux; s390x

```console
$ docker pull haproxy@sha256:63569a9538084bb20a89758cafbf659312d1ee5730dc1ce5a000241dc98d5d47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.0 MB (56977968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c66cc8ebacca4579f65879b550e4aac2baa15deb97639105873a1a261fca76db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 21:35:29 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 21:35:29 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Fri, 18 Dec 2026 21:36:45 GMT
ENV HAPROXY_VERSION=3.5.1
# Fri, 18 Dec 2026 21:36:45 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Fri, 18 Dec 2026 21:36:45 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Fri, 18 Dec 2026 21:36:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Fri, 18 Dec 2026 21:36:45 GMT
STOPSIGNAL SIGUSR1
# Fri, 18 Dec 2026 21:36:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 21:36:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:45 GMT
USER haproxy
# Fri, 18 Dec 2026 21:36:45 GMT
WORKDIR /var/lib/haproxy
# Fri, 18 Dec 2026 21:36:45 GMT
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
	-	`sha256:dd75b8d50dd7cdfcb8e607a5de29a76515fe60257d6c8414ba927024b2bcb0d7`  
		Last Modified: Fri, 18 Dec 2026 21:37:03 GMT  
		Size: 22.9 MB (22850425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43dedb51c4a4089e55023a86d7a969c79e17fc93aeb20bb4940b3320eaaf740c`  
		Last Modified: Fri, 18 Dec 2026 21:37:02 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:latest` - unknown; unknown

```console
$ docker pull haproxy@sha256:ab22bf1ed89838e8fc187022f9e139f779b5aef610c01123c596c665f25c14fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2154027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c1b7c896aca4fffebb1b902d98d4266686fcf500d61f337231df8e2932d199d`

```dockerfile
```

-	Layers:
	-	`sha256:801fef8e70eb7115da3e443acb46e1efc408e4073cabf242d968cf0046f9c1c3`  
		Last Modified: Fri, 18 Dec 2026 21:37:03 GMT  
		Size: 2.1 MB (2131689 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b1f2b984de930d3887a9654aa28f5293cbe34f59d818c2dbfc5eac3cd8898f8`  
		Last Modified: Fri, 18 Dec 2026 21:37:02 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json
