## `memcached:1-trixie`

```console
$ docker pull memcached@sha256:bb8bea16b4cd536df6d0953ee213ab00efcc9a054b3119992a7f57ba13aa91ff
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
$ docker pull memcached@sha256:9685b0b082a391511f5a23fce944c97f1441a4d2d361b4766f7f7f2e1cdfe657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 MB (35291718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9927246f595cbef90f31d6a6462843a7219bb465b17cc7a3619a43dbab8d80b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:56:26 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:56:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:59:11 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:59:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:59:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:59:11 GMT
USER memcache
# Fri, 04 Dec 2026 22:59:11 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:59:11 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b80e1d1b67917fec3a7c355fdd41b641a069621d1a9242537696f6098fd4517a`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c314f314bd2aa076a078d8c12bab7baf7fde1dc2fbc22a3b3c4b8e8210a9b5`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 136.8 KB (136758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad208ac4fb9df97700d80b5648efe91efa8cf858807a7c9e2780088758d3b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 5.3 MB (5311266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4ec1aec365a85fb70b1cdbce5d17b1586fef7821098f6571d20ed3912ca4b`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513b868ab884073f0feccacf0ec5b362064478f0e13cfdec7a70f4be2987660b`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 120.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:de3dd55b6049e402407957b757e677509e9dc52ec24d1b7f1dabd095773fb02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2036587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08903f5d3c7d3ccefe4e55211ccf2e97c7571f6625c4ec3b6decddcb39469782`

```dockerfile
```

-	Layers:
	-	`sha256:eaf9e967fa268016c9d19d02aa07250470013b7a4a9d5c29baaf56b6466b5cb9`  
		Last Modified: Fri, 04 Dec 2026 22:59:20 GMT  
		Size: 2.0 MB (2014366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e705aa37629f8a2cbaae894ffbbff92a0fad26f22607349658701eccbc037dc`  
		Last Modified: Fri, 04 Dec 2026 22:59:19 GMT  
		Size: 22.2 KB (22221 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v5

```console
$ docker pull memcached@sha256:630b33d57388055e3eea81fc1a0a53357c5d2b65eee43c4b8fd92d35779c3694
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.8 MB (32825440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbe4f35e04939b498b34c575a8483bfdced4d79814550ea81ef16ef88e138194`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:14:33 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 23:14:40 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:18:00 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:18:00 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:18:00 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:18:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:18:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:18:00 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:18:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:18:00 GMT
USER memcache
# Fri, 04 Dec 2026 23:18:00 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:18:00 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69c3cf0aa0bbad9926372300cb0107e2be96ea007e54c70f96ed3b27cbdbd09d`  
		Last Modified: Fri, 04 Dec 2026 23:18:07 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e006db8b9ab7fe2c8e5b33c99d743c80cdca852f5d3be9ab9cd40c8e6089421`  
		Last Modified: Fri, 04 Dec 2026 23:18:06 GMT  
		Size: 144.2 KB (144224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6dfe478ae7565e1071a6ff2f4e96e1c56151bf5d5a25d1d4e12e7d53fdd961f3`  
		Last Modified: Fri, 04 Dec 2026 23:18:07 GMT  
		Size: 4.7 MB (4670920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d06f74f180b48e1bf41e1a19bdaa39e1962b49eeeab82672d085bdb2f6c9c8d`  
		Last Modified: Fri, 04 Dec 2026 23:18:07 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12919c6a31c05c575bdd4f19cd5ae056488a8e9d20e7a6f424641d006a8c0350`  
		Last Modified: Fri, 04 Dec 2026 23:18:08 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1ff3f3f5248a932f9cee6cef77f8829f32c9725190b2b0283b1392b550f4dfe9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2039741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36c70d3ecd26c3e89a6df7f6f4ae9af846a275ef89a5c0ac0a4886496d8fc546`

```dockerfile
```

-	Layers:
	-	`sha256:277dea73f75ff440560517b33c4715757c6d11842e8176ae0e4be5af8aa9e348`  
		Last Modified: Fri, 04 Dec 2026 23:18:06 GMT  
		Size: 2.0 MB (2017369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2ed3aa5bcb0924b341f27c6ea3ddbbed24a3d855f69712d18d22288bcb82caa`  
		Last Modified: Fri, 04 Dec 2026 23:18:06 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm variant v7

```console
$ docker pull memcached@sha256:1289a7fad3cf29f8da4cc8a09138f4b9ca27a5e1335e47d8820ad531a5791435
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.9 MB (30852694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:675c752878be1383e7c4c1506548e964bcd546489331c9c8ac7782e688880cd7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:18:47 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 23:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:22:04 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:22:04 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:22:04 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:22:04 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:22:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:22:04 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:22:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:22:04 GMT
USER memcache
# Fri, 04 Dec 2026 23:22:04 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:22:04 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e0186f6621ee1d2019de937efb13f6b702693e8f5587674be915d1814410911`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b070fc179fd8a4ee434b218cdda4e076fd0fd86aa24b5a6707a07118098efe84`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 135.4 KB (135420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fd302ffb4469ada464e85895ab092019296d1e1995d16b67063274542cae69b`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 4.5 MB (4453301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5ecb40516288f401a207309aee6425253116b935ec78f911f5e2f6c4123e99`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc0f17a6afd655cb8952590cb49b6fe603b66fb222ccfa592c2efd86a352260d`  
		Last Modified: Fri, 04 Dec 2026 23:22:11 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:8d267ba4b2f5004fe2edf90f694497a4cf5b916786584bd7d9c9d323634a99eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b729190cf9f76123de90078b6a4e673bf5248f4cc54d8c3d877d5c9e1d9116a8`

```dockerfile
```

-	Layers:
	-	`sha256:60cabd1274a5fc2924e614b3303f4e89406707167062a3bd5a9958f9a0ff0774`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 2.0 MB (2015826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01d342ee1f959105c29332a7e7f052b22be6e0bacc5ccb60ad12f74764117c12`  
		Last Modified: Fri, 04 Dec 2026 23:22:10 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; arm64 variant v8

```console
$ docker pull memcached@sha256:bc475e7988c6bb45d066a09fbc36432618586020ee0d107dc794b76f2723a3a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.0 MB (36014518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb2a88b6041f92a49270e0dd47b8966e3dff881ab457a7c4fda5015373702ab1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:19:01 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 23:19:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:22:09 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:22:09 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:22:09 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:22:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:22:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:22:09 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:22:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:22:09 GMT
USER memcache
# Fri, 04 Dec 2026 23:22:09 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:22:09 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d37062d88d440974764b71ef4022107fdf3b7fd86837fa6c8546179e1ad76b33`  
		Last Modified: Fri, 04 Dec 2026 23:22:16 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc5cae0353fa7d698a5b6c4aaff4975af9acff5747b0cf0b8425c0d4d1e9f571`  
		Last Modified: Fri, 04 Dec 2026 23:22:16 GMT  
		Size: 153.6 KB (153577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ab22eb9f177da5bcf79e2985f3b951c42dd2e949b9919cc5810494a99f890c`  
		Last Modified: Fri, 04 Dec 2026 23:22:17 GMT  
		Size: 5.7 MB (5661394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7b2ebdd0115e58d0ff23d3eb470cdb0d078f30546cf045681dec41322793558`  
		Last Modified: Fri, 04 Dec 2026 23:22:16 GMT  
		Size: 281.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:759c7c7faedd80f1c260d7dc987f775908490ceef1af692d625c55656f080ecb`  
		Last Modified: Fri, 04 Dec 2026 23:22:17 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:6fd25d73430ec700fd4c843378942d1ed57ec8d75a94356a59617979ea53415b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2037092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc276a38b376d0974a040c561ec296435a9e2e5f2ee47c8a20e3f356963b6f39`

```dockerfile
```

-	Layers:
	-	`sha256:b4b02c6462e6006b6a194691705f07e70f191e86db34f86385a1ec23a51c4cfe`  
		Last Modified: Fri, 04 Dec 2026 23:22:16 GMT  
		Size: 2.0 MB (2014674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c32abcf5d1bd4e3d4df2be2fc0f93326454c9b841ac2f0ce72e9abead759d2f`  
		Last Modified: Fri, 04 Dec 2026 23:22:16 GMT  
		Size: 22.4 KB (22418 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; 386

```console
$ docker pull memcached@sha256:05ef9e71f7abb344a669bbdb61a21368056f6759112c73c9a4f20503b2d1baa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.7 MB (36698409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89e6dc7ed2aa7c185707ca34e8868fb04f17909270efe28a10b7693e5eb5703`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 22:42:14 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 22:42:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 22:45:12 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 22:45:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 22:45:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 22:45:12 GMT
USER memcache
# Fri, 04 Dec 2026 22:45:12 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 22:45:12 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:980706a5202e2a11b1282173257f1b06dfb3426d770ddc55c4073dec964a2da8`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 1.1 KB (1109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c51a0dc50e05673699315a6fa5903164ab66d57be5b3027b26cd6ca8961e`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 147.6 KB (147575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67dbae3007ecfa85d358e337c3b73785093dc2aaf518607e38095b6cf1acac59`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 5.2 MB (5191403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aa99572c4d6774c81a80e7440e03774bd5ff365d113b93d52f29f8670fa6bd3`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d4a647d9213565c3b2842aee14be9917c352bafb5b99224bb254a1bd226a5ae`  
		Last Modified: Fri, 04 Dec 2026 22:45:19 GMT  
		Size: 121.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1e88083c5d621ff9042da043dada5ba02054fd7e4d9c589baadc75c7fba9fff1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2033686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1558d9453c55bac87b94b743092d3ee42538f645bfe24b9b74e5f7ca2c1a688`

```dockerfile
```

-	Layers:
	-	`sha256:f801c53c2a8cdbadb55b8268fb2edfdbb382afd86374fe0530271291e8ca7e3d`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 2.0 MB (2011523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96168ae47f25a14a5bc023600638383e916c3760da516b5e4279b5ed932a7036`  
		Last Modified: Fri, 04 Dec 2026 22:45:18 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.in-toto+json

### `memcached:1-trixie` - linux; ppc64le

```console
$ docker pull memcached@sha256:cd1f82e51f71e459a6674f41798cdb50e1f83cba2cd5cdbf75aa3200524c8073
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.4 MB (62394705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:049bc03d353856aad072f9038fcea3afce398357835cfedb0f09ed4e0c280dc7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Sat, 05 Dec 2026 03:25:18 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Sat, 05 Dec 2026 03:25:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 04:00:27 GMT
ENV MEMCACHED_VERSION=1.6.46
# Sat, 05 Dec 2026 04:00:27 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Sat, 05 Dec 2026 04:00:27 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Sat, 05 Dec 2026 04:00:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Sat, 05 Dec 2026 04:00:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 04:00:28 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Sat, 05 Dec 2026 04:00:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 04:00:28 GMT
USER memcache
# Sat, 05 Dec 2026 04:00:28 GMT
EXPOSE map[11211/tcp:{}]
# Sat, 05 Dec 2026 04:00:28 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5cbdc56841cd7c4ec7a1963a48fee38a8e2976867df8cfac03f1ee31958861`  
		Last Modified: Sat, 05 Dec 2026 04:00:50 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5e24384e8642c08299f2ffa254ede83323e4f25969f74c1745d18d501f3c6`  
		Last Modified: Sat, 05 Dec 2026 04:00:50 GMT  
		Size: 170.5 KB (170453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e112752072874bd5ef89ce2e0e241490fdef6c94995a9ddb0dc0876aaa2507e`  
		Last Modified: Sat, 05 Dec 2026 04:00:51 GMT  
		Size: 28.6 MB (28570099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b45daf1cedff15eddd63ac7df5d31399965031f20ee52b9a7419a29ef319088`  
		Last Modified: Sat, 05 Dec 2026 04:00:50 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca56dd7ae4ce5b96b0e45e7669b7a0030abc8622bccaab40ba752c12904ea0d`  
		Last Modified: Sat, 05 Dec 2026 04:00:52 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:1bde2fd7d08bf90742a7c424ea4062624727e07e2527894809af173e47bfeec9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2040264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b351ab3ed72b7f650440dc870df9dc5311013a8281bd912b4be90eccee67bc3`

```dockerfile
```

-	Layers:
	-	`sha256:03eeb890fca6fcbfa7c5dcabfaddfe8b8db3cb8e035d31da12331f59c7b44258`  
		Last Modified: Sat, 05 Dec 2026 04:00:50 GMT  
		Size: 2.0 MB (2017967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26a3298576834d5e94d2855c72eff730733ab19c90bd243cc8bf70817fab0bf9`  
		Last Modified: Sat, 05 Dec 2026 04:00:50 GMT  
		Size: 22.3 KB (22297 bytes)  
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
$ docker pull memcached@sha256:4eed279024f13bf83293a4efe03ba904beed9c3db0ff210ac3dc0ef47a318c2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.0 MB (35029238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac921d9cead9683cca69f25048c6ea210a63ec0177b46741baa02757c7059533`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["memcached"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:39:55 GMT
RUN set -eux; 	groupadd --system --gid 11211 memcache; 	useradd --system --gid memcache --uid 11211 memcache # buildkit
# Fri, 04 Dec 2026 23:39:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		libsasl2-modules 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:43:18 GMT
ENV MEMCACHED_VERSION=1.6.46
# Fri, 04 Dec 2026 23:43:18 GMT
ENV MEMCACHED_URL=https://memcached.org/files/memcached-1.6.46.tar.gz
# Fri, 04 Dec 2026 23:43:18 GMT
ENV MEMCACHED_SHA1=f13f92773e31d21bb5a30895bd9cb0542d1732ec
# Fri, 04 Dec 2026 23:43:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		dpkg-dev 		gcc 		libc6-dev 		libevent-dev 		libio-socket-ssl-perl 		libsasl2-dev 		libssl-dev 		make 		perl 		pkgconf 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget -O memcached.tar.gz "$MEMCACHED_URL"; 	echo "$MEMCACHED_SHA1  memcached.tar.gz" | sha1sum -c -; 	mkdir -p /usr/src/memcached; 	tar -xzf memcached.tar.gz -C /usr/src/memcached --strip-components=1; 	rm memcached.tar.gz; 		cd /usr/src/memcached; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		arm-*abihf) export ac_cv_c_alignment=need ;; 	esac; 	./configure 		--build="$gnuArch" 		--enable-extstore 		--enable-proxy 		--enable-sasl 		--enable-sasl-pwdb 		--enable-tls 	; 	nproc="$(nproc)"; 	make -j "$nproc"; 		sed -i.bak 's/SECLEVEL=2/SECLEVEL=1/g' /etc/ssl/openssl.cnf; 	make test PARALLEL="$nproc" || make test; 	mv /etc/ssl/openssl.cnf.bak /etc/ssl/openssl.cnf; 		make install; 		cd /; 	rm -rf /usr/src/memcached; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		memcached -V # buildkit
# Fri, 04 Dec 2026 23:43:18 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 23:43:18 GMT
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat # buildkit
# Fri, 04 Dec 2026 23:43:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 23:43:18 GMT
USER memcache
# Fri, 04 Dec 2026 23:43:18 GMT
EXPOSE map[11211/tcp:{}]
# Fri, 04 Dec 2026 23:43:18 GMT
CMD ["memcached"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc55b4124849c75f8b8a9d49049022c5066f4c0a7d0752d7d37c06af0c9c5d9e`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0081458cdfe60ca3a56394b06d728ffec913ba2efd84318d9c62e7a373d0109c`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 140.6 KB (140575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2484df94ad5c522a915dde5d91e8daadb1082413df462a6a69f9ffcd7cff39ce`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 5.0 MB (4977122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7e68a8716bcb4204062a9c50f553f8bd59a2e58c6bec56cb6e9536c0534881f`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8e9bd1bee57b2fdd080a11f14ab6032843d7aa3e3f0b730574407277a6934c`  
		Last Modified: Fri, 04 Dec 2026 23:43:28 GMT  
		Size: 122.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `memcached:1-trixie` - unknown; unknown

```console
$ docker pull memcached@sha256:eb528dd14a53bfc9a6d15bdda29bfffb614a2a6911967c55bab8062823407648
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2038023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c25f436c86f184866c15e5ebf3299d3c2aec217f75c64094e9ef96cd64c62bd`

```dockerfile
```

-	Layers:
	-	`sha256:399c28b39aaa8395037d958fd51f53abb8ba37a9c18c824647d4394368d2fd67`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 2.0 MB (2015803 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8a7eaf92c41b3b0246c1a12c2d4b835d1e4f661e57586af8b9c099b83eea500`  
		Last Modified: Fri, 04 Dec 2026 23:43:27 GMT  
		Size: 22.2 KB (22220 bytes)  
		MIME: application/vnd.in-toto+json
