## `spiped:latest`

```console
$ docker pull spiped@sha256:709678ead5104053952b5452605b4d4af5b9018fdb17e2a1d1fea480a54658e6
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

### `spiped:latest` - linux; amd64

```console
$ docker pull spiped@sha256:b82ee89600ea18e4be37e968e310b0c9fa1e448bf571242e5ea8e4e6f99cf5b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (36983606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6c34d7658a387577164daf5282d821d89c9a6712e389b1196cbedb105e93cf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:03 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:34:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:34:27 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:34:28 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:34:28 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:28 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64af4b1eda9354380f2cd80c3f676bb21dad07074b3267c5af4439d96013281`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d1c6ecb639f520a791740df20f6f2e521846db02894b14189b36dd9e49cc89`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535c852636a080bdb6ce7126a42b4ffca1efc8b23d26df23d1a107a8e0d04670`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 7.1 MB (7051308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:108fd22775c77efde96de0b1000ab10a7ec801c62e12894ac0baf7c802d068d7`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2173018b388d7454da4c22a319228e37b0cc5100bb35cf27e3f0fecc04232a6`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:3060b099aaca9d103c9ec167299d8b58a3315b02e83a0df7b08aa64453144276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3661415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241a72cc060f650e6fec6a3e9b3ce824ea74ceba87f45eaf5f089055bd18b5d2`

```dockerfile
```

-	Layers:
	-	`sha256:788105d667208e4acc396e412c997be27ce8f059e8bf7be0afdbcc7673fcdd82`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 3.6 MB (3646433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:348f1111007fac5111ae07604e97b1cef2158922882a326507fb17927bfa4fc0`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm variant v5

```console
$ docker pull spiped@sha256:20a2048bccf1af73e809b32820d8841d54547d36d562dc9b16468b890010122f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.8 MB (33801046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89dfc85b830dfe85bd98bcc923d697fa7e124df71f42b6c6d60d8f8fff29bb02`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:10 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Tue, 24 Nov 2026 04:39:15 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:39:42 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Tue, 24 Nov 2026 04:39:42 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:39:42 GMT
VOLUME [/spiped]
# Tue, 24 Nov 2026 04:39:42 GMT
WORKDIR /spiped
# Tue, 24 Nov 2026 04:39:42 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:39:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:39:42 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:511fb06263615b8bf8d0a324ea32046f7694d5932ae436b87ec115b1fc427d30`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433106b64b23abb387a10739cc928e14042ee3541f3b060a4e37b2e16c69ac4f`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 832.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b333549c2b88dabd17f2aa89473856109dc4fb5a850c671374fde5e9c46eee1`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 5.8 MB (5789891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35ddbaea2593f90c9cd9abdcac76d16a4c8673e1addc53a9d4213fed03bb20a9`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a32b899deb9edc4272e112e6797d8eb4961c05a96310ced4b0f7f52c9615ff62`  
		Last Modified: Tue, 24 Nov 2026 04:39:50 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:267f38da3b9f89b23efe807fbd65f0c96ab16e1c062e6bad24563690a6536ef9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3641158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4cd037dad2bd8429c7d72f68fd9e956445ceac3d342a8befaa3a789705ffee7`

```dockerfile
```

-	Layers:
	-	`sha256:0a0d808e98cedfcb6b8625e003d44b1740d31a946979927061ab6813e0e307b0`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 3.6 MB (3626070 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2142f2ab7b2f3d13daebc7578e2bbd8587b8402f5189d10e7c3c0771b9f6ba3`  
		Last Modified: Tue, 24 Nov 2026 04:39:49 GMT  
		Size: 15.1 KB (15088 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm variant v7

```console
$ docker pull spiped@sha256:a9741c1718afdbf87bc6aebfe375d862280eaba2a55d918d66a3bbb61a837c94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.8 MB (31849652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04ea92ba538b78670a1956a492d6468c16eb2f2c92ec01ec2e94c00a1d00d0fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:15:05 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Tue, 24 Nov 2026 05:15:08 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:15:31 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Tue, 24 Nov 2026 05:15:31 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 05:15:31 GMT
VOLUME [/spiped]
# Tue, 24 Nov 2026 05:15:31 GMT
WORKDIR /spiped
# Tue, 24 Nov 2026 05:15:31 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:15:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:15:31 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ea652564d8f6474e18203515702f646209b761cfa2e21f49b5c7849b4f8908`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:660d992dda85b805970708c00d9be9ebf44dc465d617ca0bcbd2a8ff63e676d8`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 827.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5350db6511ce9801401cf9cc09dc3869e56e213f73fb711c03d7ad9105614fda`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 5.6 MB (5584828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:192cab6f316db8b921791d320dec21a42b85c722d9ff82435d3c85a03d62de04`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e985b8211eacba9c048abf6b6940e4006bb7b6324929baa4e6affd84dea8e059`  
		Last Modified: Tue, 24 Nov 2026 05:15:39 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:702543e629bfcc9b05e5615c8b0d420524cf446238237517a1fab1a1ae739888
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3640281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e7c8a2b1156de16c7389771cc1608047fface670ec409cd273f9e783d637371`

```dockerfile
```

-	Layers:
	-	`sha256:0ecc849e98e042b30330745f941bd3d9685147dea1b52282662999fc60e244e3`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 3.6 MB (3625193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:686a662dbedb4b0931f5483b4b6fe2c9bf4ec62ef83add3ab5e3c112ac05c468`  
		Last Modified: Tue, 24 Nov 2026 05:15:38 GMT  
		Size: 15.1 KB (15088 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:a2c5596f032383c56312a654a66097d599b7cee5152f8f4a107c8cdf786ab4ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.5 MB (36525969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6453bc0bfb8b3fd30388c16849aafeabb7f1b05bd34095e91d256dd06cc3551d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:09 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:38:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:38:34 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:38:34 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:38:34 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2f377419e4927d3d38ecd3053d254be2f1f3c19d08c18e160a7cc904eeb1e4`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a2c87fc83dca2efa109e6916a7b481749945e708fb641cac7b68ca5cabdc0`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae2c113cc4b7ada62f7184d106e21271470d3e0b4bf06fc465417ee91670ec5`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 6.2 MB (6239195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e085508458157622a47d35a48dd180c7a53961cc6ef5b80c9411e4d4def0b825`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d4edd485018b655a1b8e3ab5d49b735f53953b1ac0cbf276778f30d075f38c`  
		Last Modified: Sat, 19 Dec 2026 02:38:42 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:efe9ec231e5b41d5785cfbe6b2f2017f8c0225a542d8af52fc93413aee980f67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3656643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:371017bb3977cc449f39a97ac64e5b6ce305c72bdab33f5c6ac65c9eb42b05a3`

```dockerfile
```

-	Layers:
	-	`sha256:cbee3fa9e6f562ed787d5e6ad162e6ec69a79d5c62ea9b59220b69604318eea7`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 3.6 MB (3641527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad17b79d9ff085f040e44976fa1edbb9e70da75d70f068960c62b27ed085f52`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 15.1 KB (15116 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; 386

```console
$ docker pull spiped@sha256:2df803c194d2902c9c105604bac9e90fb184afb6ee2fa9f7a246d3500a79fd08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.8 MB (37803735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50de5425b8094f2107dd3bb14789fcad9e549897de1e216ecb0390b22bf6a16d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:40:53 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Tue, 24 Nov 2026 04:40:55 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:41:19 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Tue, 24 Nov 2026 04:41:19 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:41:19 GMT
VOLUME [/spiped]
# Tue, 24 Nov 2026 04:41:19 GMT
WORKDIR /spiped
# Tue, 24 Nov 2026 04:41:19 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:41:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:41:19 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9fd3cf858ba9bfd075aedeffe92d4fee06e68cf2b6fcbaa20223608e4871583`  
		Last Modified: Tue, 24 Nov 2026 04:41:25 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a86b9d87d5f1d9a01b4b5f0867aa3fd54a131afd5a6b6279a9444ffdfd8ed7cb`  
		Last Modified: Tue, 24 Nov 2026 04:41:25 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9797239de2d469afb5ed61dbcdd0f48445157df04c9ed4e608a8c074def06267`  
		Last Modified: Tue, 24 Nov 2026 04:41:26 GMT  
		Size: 6.4 MB (6443454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d5582a167695528591718fcd1ac59ed1c16429238f9a7f67032b889bfb9cfe5`  
		Last Modified: Tue, 24 Nov 2026 04:41:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8e855d33c830c6ecfd2822951b296f86b2cde0186ba36216ee0fc33a67cd428`  
		Last Modified: Tue, 24 Nov 2026 04:41:26 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:8f27ab2cbd8def841c3b594f3e1a7ac61aeb7119295a79571f5eff2002feb999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3642148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e46261d8127d2a427370bf8b83f8dd1c0925159f6a5840d8b1e817e2d7a4ebea`

```dockerfile
```

-	Layers:
	-	`sha256:e4ecef937e90823576b3475c67ca0ab5c9ef2fce307a67f2c89dedcdc118892a`  
		Last Modified: Tue, 24 Nov 2026 04:41:26 GMT  
		Size: 3.6 MB (3627202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c7385525bbfab7553ad1be2917d7b3f5f2a69867e4e7f73a8723a849775e3ac`  
		Last Modified: Tue, 24 Nov 2026 04:41:25 GMT  
		Size: 14.9 KB (14946 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; ppc64le

```console
$ docker pull spiped@sha256:1f76234da35f2954af57495cb99b3bd8240679d4b81e0101e17a76427d9b8141
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.5 MB (40500513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad327e8ad03a7b85dbb78f2dcbed8ea4a9f9673d2fc1f18fb38b08cc137cb33`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:49:53 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Tue, 24 Nov 2026 06:50:00 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:50:48 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Tue, 24 Nov 2026 06:50:48 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 06:50:48 GMT
VOLUME [/spiped]
# Tue, 24 Nov 2026 06:50:49 GMT
WORKDIR /spiped
# Tue, 24 Nov 2026 06:50:49 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 06:50:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 06:50:49 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dd8ced647f5c236a7ffaee29763d2dda54f8ff09b63bcd0f5fad2bc8815ceb`  
		Last Modified: Tue, 24 Nov 2026 06:51:02 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59695e580776ac838d5bd16f85530cf29c10bcd609dccc4a4d7fcded1ca5604c`  
		Last Modified: Tue, 24 Nov 2026 06:51:02 GMT  
		Size: 825.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbe4241043d596b8e7ef29d9e8237fb03be3d3bd38f4b6f9988586e98a42b2d1`  
		Last Modified: Tue, 24 Nov 2026 06:51:03 GMT  
		Size: 6.8 MB (6845512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b93ee0ae7c9f293957a0b5908f01ed94623a3a18c0fe1f7b4ddd1734ef3c65a7`  
		Last Modified: Tue, 24 Nov 2026 06:51:02 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be8f087fae3d29f58fdd6daf894217a9f1d90bd1f9673f87e07443f50d4a7d04`  
		Last Modified: Tue, 24 Nov 2026 06:51:03 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:776b2fe3ded4bace7c869f6682d3343551dffd9ef84d7b5ea00c8d31c04f1d3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3643847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cecef1e93b2b7eaeff8d9a55154b9b2464129c94471a5abf44fa7db4f955dcbe`

```dockerfile
```

-	Layers:
	-	`sha256:d6a05f445e97fe4962083524b4556b255d1a10d078dd40d632394f64dea862c8`  
		Last Modified: Tue, 24 Nov 2026 06:51:02 GMT  
		Size: 3.6 MB (3628817 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34a13562e36b07fb0b85d427a78b9b23797b5ccfb17b40fad7827dba15685c98`  
		Last Modified: Tue, 24 Nov 2026 06:51:02 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; riscv64

```console
$ docker pull spiped@sha256:1b534d57c908b807dae556817abfb6024c5b9ee05948c55139e7d00fbc772c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 MB (37686119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d59be3d80a4aed1d1e80e547878479419bed73217137dadf3ac63eeb05eda3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 23:55:19 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Thu, 26 Nov 2026 23:55:54 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 26 Nov 2026 23:59:07 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
VOLUME [/spiped]
# Thu, 26 Nov 2026 23:59:07 GMT
WORKDIR /spiped
# Thu, 26 Nov 2026 23:59:07 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 23:59:07 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0eaa67362247ed839a5c46547bcc3e8ed73ec9562a37de981ad096fa903b19`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e69bbdaecd822d83f57cc97e0fdcb6ea9e17a3df8d58aa25cc1f5b9b24c359a`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:763e467ce11a86a91c9714bf6a237d6e0fc8f1a0deb244b8168c93b0e3abd285`  
		Last Modified: Fri, 27 Nov 2026 00:00:24 GMT  
		Size: 9.4 MB (9350109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709e1f6e8bcead6e728b1db06e90b802b409740422bd996f00a5f0746c96a7a9`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b01397df808d48e34d706fb79b7b76cd42c09387945ba5562757f55da1b6b4`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:137e0b06f912f6e7517ae362b214ac4ee04a49d5b14c81feabacb4f4d3332818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2759d769a21219b3569e2e15149cfbb29d395465c53971448ac375b9cb258d7`

```dockerfile
```

-	Layers:
	-	`sha256:e286a2ebfa6167c89237296f0d8f8e315c57439bef231c4b17b095c143196029`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 3.6 MB (3620219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42578de6a249a0a65175a334b2ee061a267d377806ae915c424b84f59cfeb2a2`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; s390x

```console
$ docker pull spiped@sha256:6a6f4fd91263835aaa187304a5c732dcca586eb2e54d60e906a8b4cb31057975
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.0 MB (36035273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:898403294f00fd96bb6bce33414d1d4b365123d4831927ef97d2c9f883472db2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:52:32 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Tue, 24 Nov 2026 04:52:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:52:49 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Tue, 24 Nov 2026 04:52:49 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Tue, 24 Nov 2026 04:52:49 GMT
VOLUME [/spiped]
# Tue, 24 Nov 2026 04:52:49 GMT
WORKDIR /spiped
# Tue, 24 Nov 2026 04:52:49 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:52:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:52:49 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61ab50b31d8b732f54f7b22d221cf3d752e8458dd65d4f007dd3f4facf06c424`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07c9abf4e975273a46588fb04be2a3d2cb0c9e0b27eba5d06489c83caa826f5f`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 826.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1778e2970281782ea8892033602721d98f0f47bff2a5d9f45e97ad489ba6c98`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 6.1 MB (6122884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b911e4ccea9f2f92b15acf925f4a187454d9f841b3e7c9a90555b4b5c5ab143`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0ef246756245246ce751710c3c665d7ab0b895768ef4d2e9b6807252307847a`  
		Last Modified: Tue, 24 Nov 2026 04:53:00 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:995656672d353dc4fea4a41ea640bdc04ebb357f11d9ed75a4accd15adabe1ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3640419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3d100159e666dafa7d16cd385a9e554587c4617b0edaef33b351cae82d8de6d`

```dockerfile
```

-	Layers:
	-	`sha256:f1b3b0b9671a86ab70dcfea3c1f28980f8a59767c387ca2083d952ed0e675d1d`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 3.6 MB (3625437 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a7d29a2ce2a801b580f5a9f9b838b648e2495666c35931fc694365c3561c3a2`  
		Last Modified: Tue, 24 Nov 2026 04:52:59 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json
