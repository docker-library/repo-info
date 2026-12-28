## `julia:rc-bookworm`

```console
$ docker pull julia@sha256:555319f0809a7ce03c523cdb96393cf1e6ddd9751238cdb3cead6b2e92a057e3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `julia:rc-bookworm` - linux; amd64

```console
$ docker pull julia@sha256:ed1c8eb80d677a48e03fd75a288d026b1bff6ad5cfa8714f06744815d5f70407
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.2 MB (259232861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03bf1a544a35a8883d2c69f371d73101863fc624b272132b9198d3b2e19a80d7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 19:47:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:48:03 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:48:03 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:48:03 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:48:03 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:48:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:48:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:48:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:48:03 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4604c8883f08557c506a2a4e76fcfe37a23564d40c21d854cff6d155675992d`  
		Last Modified: Mon, 28 Dec 2026 19:48:40 GMT  
		Size: 5.5 MB (5543423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb40c65f05db4951cf297bc26710f1b8a46c967296d60aa07ee155a45b98f287`  
		Last Modified: Mon, 28 Dec 2026 19:48:44 GMT  
		Size: 225.4 MB (225435283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6e9e344b6e5b346f2c3a41748f5e6118e76e619e883e1c27d78c192179adc34`  
		Last Modified: Mon, 28 Dec 2026 19:48:40 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:dfafd7096315aa961578b6023b62911d9bd37da9c2ef61c90e570d2fe08f83c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2602622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d41b3fbe9f894e4b4088bac9c85f9492911642220bef371a4202b79d8eeb38a`

```dockerfile
```

-	Layers:
	-	`sha256:75ecd4957b95b0806829996387a68af9644394551d6a4c8860accc6a7dbed209`  
		Last Modified: Mon, 28 Dec 2026 19:48:40 GMT  
		Size: 2.6 MB (2586319 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e2155daef4847c93cb66562d85179fc2e6918dbdfad61be45f764d0b14db5a0`  
		Last Modified: Mon, 28 Dec 2026 19:48:40 GMT  
		Size: 16.3 KB (16303 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:090fa89042815892724e4ffbb01408c23c61d79291a4595a1776e2b689284fd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **272.8 MB (272831986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dc4e6591723988fc79cb0be4c85d5e36e41757ac317b08b95a2af902e6a2113`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 19:48:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:49:14 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:49:14 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:49:14 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:49:14 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:49:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:49:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:49:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:49:14 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa038e83a96e6dab3194e4b1165c8d3bc15c6ddb8e6a5b7a7e95d355d714307`  
		Last Modified: Mon, 28 Dec 2026 19:49:50 GMT  
		Size: 5.4 MB (5387907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da535a6ee2d3f6b18a4ee649882588dbcd2d12182ad0b5f0f25bcf6fcddc855f`  
		Last Modified: Mon, 28 Dec 2026 19:49:54 GMT  
		Size: 239.3 MB (239289596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7733af435d132a10d1fe037c3ab276081639debc654e677d939f901a5bb9d482`  
		Last Modified: Mon, 28 Dec 2026 19:49:49 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:dde6bbca1c133ea8bf9d96d73dadf86553bf02941418525179fafdea925cbdd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2602991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b408d7181ed8f748850ce89d4c14b15065a8f34b80d2bd8cd23f250a0a85f23f`

```dockerfile
```

-	Layers:
	-	`sha256:b33f91c49a864a5cc86f5e6d92d131086787ca3c03eaa4f806fe3999dd658777`  
		Last Modified: Mon, 28 Dec 2026 19:49:50 GMT  
		Size: 2.6 MB (2586582 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb7bd6732a670bea422d06e96bdfe1506e3776a8c83e6b209f6301f51a141961`  
		Last Modified: Mon, 28 Dec 2026 19:49:49 GMT  
		Size: 16.4 KB (16409 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; 386

```console
$ docker pull julia@sha256:e904c29c5b4bf33f33f9e61e8136e0b4c0eab97d669a79d6e3a1a213e36eb9b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 MB (225387312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:622e91fe299d63cf5a9d62974c25ccab6bda3f7362abe655673cce292d1666f1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 19:48:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:48:58 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:48:58 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:48:58 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:48:58 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:48:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:48:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:48:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:48:58 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eea10829d7812dfee775110d313a1a9895a43155e184d52ba6f3df0919e0ac7e`  
		Last Modified: Mon, 28 Dec 2026 19:49:25 GMT  
		Size: 5.7 MB (5701107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92c0b811e3c71413ace1507d907871162505c9ce7430394a1f02e80967e3053e`  
		Last Modified: Mon, 28 Dec 2026 19:49:28 GMT  
		Size: 190.4 MB (190443317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a77e753ec348b1adb2642343cd583668a8f0096b22bf893f443af685a3cea5d1`  
		Last Modified: Mon, 28 Dec 2026 19:49:24 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:a528ad616a24807a84cbc05a22a82e5230cda6f4262d2a03596104f0c26259f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2599639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74c54c91f249116ae8d9284ae10d3268aff11834ab253a73282955c5d7a402f5`

```dockerfile
```

-	Layers:
	-	`sha256:39bb172f77dec9c07f24eac6a0fe88aa363e1a9e24a8192af36749c8bdadce85`  
		Last Modified: Mon, 28 Dec 2026 19:49:24 GMT  
		Size: 2.6 MB (2583366 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:837b662f7e54d540b0490d8fd5005963e5e13efbdaa2004ee8a8c3e1282d6191`  
		Last Modified: Mon, 28 Dec 2026 19:49:24 GMT  
		Size: 16.3 KB (16273 bytes)  
		MIME: application/vnd.in-toto+json
