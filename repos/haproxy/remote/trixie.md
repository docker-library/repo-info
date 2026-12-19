## `haproxy:trixie`

```console
$ docker pull haproxy@sha256:e12b1a1f50b0be08ab685d9379fb23677bd02762f5b2833adfa89750ab01a88f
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

### `haproxy:trixie` - linux; amd64

```console
$ docker pull haproxy@sha256:f0ff7b0649c4723531b31dca5469594f9175b0d428a5594a4620f36ec416e552
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.2 MB (48199079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af142c6f4e3f1fced1d8aeac53ecac985af57cc8325257fca19403b0956081f4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:30 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:30 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:16 GMT
ENV HAPROXY_VERSION=3.5.1
# Sat, 19 Dec 2026 02:14:16 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Sat, 19 Dec 2026 02:14:16 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Sat, 19 Dec 2026 02:14:16 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:16 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:16 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:16 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:16 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63d5546760b751655654073c4d9a505e4e013ee38e11352142b8b7adf3cc9501`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 1.5 MB (1538839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f0d30450a1b9fc0aebb6018f658c0e2f77fc8c66f34e5df2a3cca92fd871980`  
		Last Modified: Sat, 19 Dec 2026 02:14:16 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b68c7a43fbe3dbfd85be754f666908f27baeee49f7485086cf107a092450fcb`  
		Last Modified: Sat, 19 Dec 2026 02:14:25 GMT  
		Size: 16.7 MB (16728786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:584ea75b8cde4db20e17b8b8d09a62ee7dae05de8a6d55a4eb594e4d80e46a2b`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:7a7f1a667969d547b86bd5321f77b17af9bec9bba0bb87ad5fdbfa68cb024edb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2152691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5ee9304920601eb89f2be312031f6bd02961cc48410229a222ef6dfcf919eac`

```dockerfile
```

-	Layers:
	-	`sha256:b67cbf677efbe942846ae212312fc31dd15bbf54297f3f9b37a5bfcc8597c8ee`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 2.1 MB (2130353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3bfaa7ff9d08fe0b1f87b5277625520157458e24c85429b99d4a37d73301742`  
		Last Modified: Sat, 19 Dec 2026 02:14:24 GMT  
		Size: 22.3 KB (22338 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; arm variant v5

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

### `haproxy:trixie` - unknown; unknown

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

### `haproxy:trixie` - linux; arm variant v7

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

### `haproxy:trixie` - unknown; unknown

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

### `haproxy:trixie` - linux; arm64 variant v8

```console
$ docker pull haproxy@sha256:5c57bbc6d8f5f48db7fd1ae92f15632c7f183060489f4b0a4345ea8c36e39ae7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.4 MB (48438131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b66019f9d5e2944d6f04c6340763d7c69196aa682752380c9d4c7cbadb881ae9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["haproxy","-f","\/usr\/local\/etc\/haproxy\/haproxy.cfg"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:14 GMT
RUN set -eux; 	apt-get install --update -y --no-install-recommends 		ca-certificates 		socat 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:14 GMT
RUN set -eux; 	groupadd --gid 99 --system haproxy; 	useradd 		--gid haproxy 		--home-dir /var/lib/haproxy 		--no-create-home 		--system 		--uid 99 		haproxy 	; 	mkdir /var/lib/haproxy; 	chown haproxy:haproxy /var/lib/haproxy # buildkit
# Sat, 19 Dec 2026 02:14:09 GMT
ENV HAPROXY_VERSION=3.5.1
# Sat, 19 Dec 2026 02:14:09 GMT
ENV HAPROXY_URL=https://www.haproxy.org/download/3.5/src/haproxy-3.5.1.tar.gz
# Sat, 19 Dec 2026 02:14:09 GMT
ENV HAPROXY_SHA256=a3913d802e364dfe6be7d4ccea4b52960167b5a7060933a262b904b39242ec9f
# Sat, 19 Dec 2026 02:14:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get install --update -y --no-install-recommends 		gcc 		libc6-dev 		liblua5.4-dev 		libpcre2-dev 		libssl-dev 		make 		wget 	; 		wget -O haproxy.tar.gz "$HAPROXY_URL"; 	echo "$HAPROXY_SHA256 *haproxy.tar.gz" | sha256sum -c; 	mkdir -p /usr/src/haproxy; 	tar -xzf haproxy.tar.gz -C /usr/src/haproxy --strip-components=1; 	rm haproxy.tar.gz; 		makeOpts=' 		TARGET=linux-glibc 		USE_GETADDRINFO=1 		USE_LUA=1 LUA_INC=/usr/include/lua5.4 		USE_OPENSSL=1 		USE_PCRE2=1 USE_PCRE2_JIT=1 		USE_PROMEX=1 		USE_PTHREAD_EMULATION=1 		USE_QUIC=1 	'; 	dpkgArch="$(dpkg --print-architecture)"; 	case "$dpkgArch" in 		armel) makeOpts="$makeOpts ADDLIB=-latomic" ;; 	esac; 		nproc="$(nproc)"; 	eval "make -C /usr/src/haproxy -j '$nproc' all $makeOpts"; 	eval "make -C /usr/src/haproxy install-bin $makeOpts"; 		mkdir -p /usr/local/etc/haproxy; 	cp -R /usr/src/haproxy/examples/errorfiles /usr/local/etc/haproxy/errors; 	rm -rf /usr/src/haproxy; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		haproxy -v # buildkit
# Sat, 19 Dec 2026 02:14:09 GMT
STOPSIGNAL SIGUSR1
# Sat, 19 Dec 2026 02:14:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:09 GMT
USER haproxy
# Sat, 19 Dec 2026 02:14:09 GMT
WORKDIR /var/lib/haproxy
# Sat, 19 Dec 2026 02:14:09 GMT
CMD ["haproxy" "-f" "/usr/local/etc/haproxy/haproxy.cfg"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1571c57641320c40b359dd665437d9bf68d3c7483a99a8f265e1e32d29b396f6`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 1.5 MB (1520560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db5eef7dc1dbb61b4abdfddddf2ab1a2a350de129e45bc01aba384354c900a62`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 1.2 KB (1159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7178b547a1a587c0c990cde726099941cd58783e7fe32e21dce9713c065ba8d6`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 16.6 MB (16631641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaef4f3b4ac6d8f12f9a2e4893c8fb4e15c4d0100df722ec068d0b57eaca81e9`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haproxy:trixie` - unknown; unknown

```console
$ docker pull haproxy@sha256:88f1bfb13dbd3a2756b5817f6fc6503d859b2b6b1d5f084f5f764bccccdc0ae3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2153154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:392d848e8957ff9b5bc1ee6a639c1cc6d7d1c3cd06e111e583b3c7480db82248`

```dockerfile
```

-	Layers:
	-	`sha256:9ebc300f895c55a661b5ad4d6ac026e3e2d6d53ded76fe13a314ff686e5746ff`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 2.1 MB (2130658 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:215cdadb716f0dfab6c202142fafdcc19ab6d4e080f07da139b29e42e0f13b8a`  
		Last Modified: Sat, 19 Dec 2026 02:14:17 GMT  
		Size: 22.5 KB (22496 bytes)  
		MIME: application/vnd.in-toto+json

### `haproxy:trixie` - linux; 386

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

### `haproxy:trixie` - unknown; unknown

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

### `haproxy:trixie` - linux; ppc64le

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

### `haproxy:trixie` - unknown; unknown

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

### `haproxy:trixie` - linux; riscv64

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

### `haproxy:trixie` - unknown; unknown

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

### `haproxy:trixie` - linux; s390x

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

### `haproxy:trixie` - unknown; unknown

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
