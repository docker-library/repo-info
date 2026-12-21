<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `irssi`

-	[`irssi:1`](#irssi1)
-	[`irssi:1-alpine`](#irssi1-alpine)
-	[`irssi:1-alpine3.23`](#irssi1-alpine323)
-	[`irssi:1-trixie`](#irssi1-trixie)
-	[`irssi:1.4`](#irssi14)
-	[`irssi:1.4-alpine`](#irssi14-alpine)
-	[`irssi:1.4-alpine3.23`](#irssi14-alpine323)
-	[`irssi:1.4-trixie`](#irssi14-trixie)
-	[`irssi:1.4.5`](#irssi145)
-	[`irssi:1.4.5-alpine`](#irssi145-alpine)
-	[`irssi:1.4.5-alpine3.23`](#irssi145-alpine323)
-	[`irssi:1.4.5-trixie`](#irssi145-trixie)
-	[`irssi:alpine`](#irssialpine)
-	[`irssi:alpine3.23`](#irssialpine323)
-	[`irssi:latest`](#irssilatest)
-	[`irssi:trixie`](#irssitrixie)

## `irssi:1`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1-alpine`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1-alpine` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1-alpine3.23`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1-alpine3.23` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-alpine3.23` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1-trixie`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1-trixie` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1.4` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4-alpine`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1.4-alpine` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4-alpine3.23`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1.4-alpine3.23` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-alpine3.23` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4-trixie`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1.4-trixie` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4-trixie` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4.5`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1.4.5` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4.5-alpine`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1.4.5-alpine` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4.5-alpine3.23`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:1.4.5-alpine3.23` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-alpine3.23` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:1.4.5-trixie`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:1.4.5-trixie` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1.4.5-trixie` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1.4.5-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:alpine`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:alpine` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:alpine3.23`

```console
$ docker pull irssi@sha256:62fbc3514f8ef0bf587137800856ee4dffbfaddf6ca8402501698a6491e3205d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `irssi:alpine3.23` - linux; amd64

```console
$ docker pull irssi@sha256:10682944689d0bac10ff3de89c039609a3681d6617f04efe8825c78f8627eddd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.7 MB (20737030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7773520a95b316f4c62a1bdc7cfeed99cea83695b4dcc001fec54eb47413403e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:56:10 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:56:10 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:56:10 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:56:10 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:56:23 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:56:23 GMT
USER user
# Thu, 05 Nov 2026 18:56:23 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:153eb96a9b5dc9565f557c5c5f7222a7c97681e0610b74c949b59796f035ed08`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 10.8 MB (10815513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24281d2acaac72631003e68f6dd533dee76d6331e278182196edbad294f84965`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df7a0f14676f6da8bd15597a6551a78fa020761ba69af7b612210fd643ddb36`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 6.1 MB (6067943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:6f97a389d6ddc5adf3b3ee6ab67608a9de87266a9088c23446d8151c5f26fc2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40a4574d537c018153d004dc4096cb0bc60c32b0712bf2c6d0bffb0f3a5f50b`

```dockerfile
```

-	Layers:
	-	`sha256:dab5f1c3d4c9120402c206e895bf05523e83e1e522f5ed83451d0a9b1ea40366`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 1.3 MB (1289248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f455d1c5c8a75f18e093d4ec5efaa0d3eadd6d062703fb1258a38e2d3f0f14fb`  
		Last Modified: Thu, 05 Nov 2026 18:56:30 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; arm variant v6

```console
$ docker pull irssi@sha256:e9940753f49622f53fefa43723986bd654936a0435de06e08034aea06af0dd8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.5 MB (19480325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:169aa2e733fe5fde2822935396b616ee295002f3242e36ef32678347fe8bbfd4`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:19:01 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:19:01 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:19:01 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:19:01 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:19:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:19:17 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:19:17 GMT
USER user
# Thu, 05 Nov 2026 18:19:17 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010e3505d8b0122aadb8b0d0b5e2fac89a1c6ea0bddbbb19d5ebe0ab095e5fb6`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 10.0 MB (10025762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5864cd691741211885c86f434f91180255f33f38b737be953a2278ad263552bc`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914ba4b363da5fc964a4b0813a887a729a99d5e27c1c13ea86ab456605478e9a`  
		Last Modified: Thu, 05 Nov 2026 18:19:23 GMT  
		Size: 5.9 MB (5895325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:9d57c895bd73dbe39627f16b7135eee83efd300a7b2b56ea07b87bc982597400
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 KB (17422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d9730b7b2adb55d4570e355d168e60b04084ca5e55f08c8a8ae4b573059c4`

```dockerfile
```

-	Layers:
	-	`sha256:26ab2839e9fe07c6a50eae7f349e1f27a440355aab740c4f175d2adcc7c4f97a`  
		Last Modified: Thu, 05 Nov 2026 18:19:22 GMT  
		Size: 17.4 KB (17422 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; arm variant v7

```console
$ docker pull irssi@sha256:d9abe7a8abb266bbf575c5f1f30b96d622bb8f58b9030a09494cff9e182c6c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.8 MB (18770756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a75c7bfa7b3714cbaf10607a64a4cfedd729a31299ff3adeef47873972602a`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:18:30 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:18:30 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:18:30 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:18:30 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:18:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:18:47 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:18:47 GMT
USER user
# Thu, 05 Nov 2026 18:18:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea5432e6ab0500a7b2737280cfb74cda74139ce5a4f3a224b229bf12b413d85`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 9.9 MB (9859395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a8a641cfb83b11ab5c8b97d83677380490ef303667f41735931f552b8ecdd8f`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209b5ffae4c8d90d9762885384e0b0f0ce71a005858f9e8a9fb4d8eae9639355`  
		Last Modified: Thu, 05 Nov 2026 18:18:55 GMT  
		Size: 5.6 MB (5643548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:63752f1ba387f3326217f4d82afa72d3c726cd32807659b39695ff6d5045e656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1309290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:415f4add2f905e745c3497e5cf774c0482952267511c39b7da528b0f8f6905ee`

```dockerfile
```

-	Layers:
	-	`sha256:4a25585cadfff889ac0f34f9bde8009f5d98a5e84c8f37c7ee9fc4d68c2eac8b`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 1.3 MB (1291656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d714a48df0d2612d4f40390d953d9df3b679b6a161cab4b6219ef211b78053e5`  
		Last Modified: Thu, 05 Nov 2026 18:18:54 GMT  
		Size: 17.6 KB (17634 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:6de2ad42d89c559426498e7483c1db0abf023694abf0275757ba723fd09aef7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.9 MB (20879484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f2f910b7a141b009fd6ce3e946f30adc985da47cd52078d15855fed8136c00f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:51:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:51:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:51:50 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:51:50 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:52:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:52:02 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:52:02 GMT
USER user
# Thu, 05 Nov 2026 18:52:02 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5638efab2b4eaba0b025282b404bbd862223b1712ffc08be8ef3d81227755f8`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 10.7 MB (10749440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4317a1f912d9d7d65d54d4531a6b486669cae379ffef4fa87439ec8a235306e`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e93bd37bb7508085789e03c8049ef43da625cafb166d2d06d3fe40e0a4f09328`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 5.9 MB (5938838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:cebbec75f69919364d547da5dc8aee60c12a3d17f18dfb37688ada116bacfbf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad59022be4a9e5ff0f3cddd444f22a0dd593d613fbea4e721c24ef9a0fbc814a`

```dockerfile
```

-	Layers:
	-	`sha256:8ca9ae37854cc7aecae581d442e5cc8052f13a827662d8a63619e3f0a40f328f`  
		Last Modified: Thu, 05 Nov 2026 18:52:08 GMT  
		Size: 1.3 MB (1288702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defc35eed1069d29f57053568ade3e7d90ddab09d2528c781a12fa1287a05684`  
		Last Modified: Thu, 05 Nov 2026 18:52:09 GMT  
		Size: 17.7 KB (17682 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; 386

```console
$ docker pull irssi@sha256:728437aee988d9d937d5ef62367c260d9cb7c93533a4b34004b4c54164d34359
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.2 MB (20174407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db4feae906072daac04e6710dec0d239f60d4809479d0b709fa206cc560af1f`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:03 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:03 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:03 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:03 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:21 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:21 GMT
USER user
# Thu, 05 Nov 2026 18:16:21 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40518fdd37d486420a6285f46f48189c5d30158d971d837be9177f2d5403cf70`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 10.3 MB (10349718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ebdbd0e0933ec8446d913f38739a34833c377aa1b658aa8fc2117073c3fade`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9073c9219b05a2aa18308c501b6f4657b6a8b596aff9aca2ac23472982fe34e`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 6.1 MB (6145124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:def7a127dad963b178d0eddcab5a02a4d864f8ab9a96cd133fce8e7a6e6274f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5782ac570c48b3c5d63277469ba727fd310bb9fe34391f4640cafe249a18b3e`

```dockerfile
```

-	Layers:
	-	`sha256:c9f42695ab2c742d36040694bf1bf1dbaf14cc3ac293269e2f2e9ad2f797d2e9`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 1.3 MB (1289203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e6769fc1db6391289bd52f74bedc3848963117a9b826b307c9b6ccf076369d`  
		Last Modified: Thu, 05 Nov 2026 18:16:27 GMT  
		Size: 17.4 KB (17444 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; ppc64le

```console
$ docker pull irssi@sha256:e0136ba60195f7213a6263c33992585b619aac233d5e01fc258b1ada0a361af6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.2 MB (21223439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b96fd502d118d3bb9211ee6c311f182f6e00fd31a9dbb8a7706942d7a53c859e`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 21:32:46 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 21:32:47 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 21:32:47 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 21:32:47 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 21:33:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 21:33:12 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 21:33:12 GMT
USER user
# Thu, 05 Nov 2026 21:33:12 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aca130ba2e0da33a5196b85f90cfdecd19a459d839ebf572009efd76fffdda6`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 11.0 MB (11039500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1bb579f9c86a2f820581c1ddaf552bb05a70f51cbaf4c327f4d4d645091b9f`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb660c8cf836dbdba17286858831b90a95c9bb655cc12569d5e0ef02d5b864f1`  
		Last Modified: Thu, 05 Nov 2026 21:33:25 GMT  
		Size: 6.4 MB (6363947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:710fa4464bf8878fb26fa3512858e97f096cc16b9b01e17461ca5e822af59399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306227 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bc021c224d7a6c2b73c0db962a3fc3790e5ffa9bc6469c7a6c64234c98f3af`

```dockerfile
```

-	Layers:
	-	`sha256:049a8f8f79f429d7052c3b0f2363c659c3f846881635b38d8ed477f4e7f6552a`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 1.3 MB (1288655 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc5a12c3b21650d222f92caa384d017c822d820fa0ef33e172f3cfd2ac91a2d`  
		Last Modified: Thu, 05 Nov 2026 21:33:24 GMT  
		Size: 17.6 KB (17572 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; riscv64

```console
$ docker pull irssi@sha256:70515621b1f7005a688f3eb0c9f199fdb05dd2e06cf5805355a5e6f9fe386a36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19948006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17ce8a14b82879cf28712edd7bd98eae1fa334ba9636859d3a5fb774c2923ce2`
-	Default Command: `["irssi"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Tue, 10 Nov 2026 01:00:49 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV HOME=/home/user
# Tue, 10 Nov 2026 01:00:50 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 10 Nov 2026 01:00:50 GMT
ENV LANG=C.UTF-8
# Tue, 10 Nov 2026 01:00:50 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 10 Nov 2026 01:04:47 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Tue, 10 Nov 2026 01:04:48 GMT
WORKDIR /home/user
# Tue, 10 Nov 2026 01:04:48 GMT
USER user
# Tue, 10 Nov 2026 01:04:48 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f90c86181fbd68092541cb842693653d896afd7d7376cfb2fb915d4e883bbb8`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 10.2 MB (10248012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b1dc191b1922684b589438ddb0772e0d8814c6e7e03a05efbb0048a7c847c6`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c0bb63007a3faed438c3a92f41b62f5559ec77904c35a466be7183c9d7017f`  
		Last Modified: Tue, 10 Nov 2026 01:05:52 GMT  
		Size: 6.1 MB (6118881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:f3220f61f3a2b63cfb83c2aa3a039471357c879c56950ee454d72b079a2ffeb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddea7a2fc0df722ebde9cf2fafa41d3718945ae0781c10c1933ff42c88ba434e`

```dockerfile
```

-	Layers:
	-	`sha256:055473ab57cb90aa50a23fa030f322a834e6de412f00c3994c8e3b5ac0f00dcb`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 1.3 MB (1288645 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ababdabb5fc4283d36e6938af191f89d433d533fe7a5ee107227a2c61dfed58`  
		Last Modified: Tue, 10 Nov 2026 01:05:50 GMT  
		Size: 17.6 KB (17570 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:alpine3.23` - linux; s390x

```console
$ docker pull irssi@sha256:72d543b1bdd2bc361bdbb7e1c37a04c40dbc98e2f5d75ca43508e3d6465be9f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.3 MB (21289259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cf20a46d6ccf7fe1ab269f1d33736de96a1742797a2bea78c31ee1df96968f0`
-	Default Command: `["irssi"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:16:21 GMT
RUN apk add --no-cache 		ca-certificates 		perl-libwww # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV HOME=/home/user
# Thu, 05 Nov 2026 18:16:22 GMT
RUN set -eux; 	adduser -u 1001 -D -h "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Thu, 05 Nov 2026 18:16:22 GMT
ENV LANG=C.UTF-8
# Thu, 05 Nov 2026 18:16:22 GMT
ENV IRSSI_VERSION=1.4.5
# Thu, 05 Nov 2026 18:16:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		gcc 		glib-dev 		gnupg 		libc-dev 		libtool 		lynx 		meson 		ncurses-dev 		ninja 		openssl 		openssl-dev 		perl-dev 		pkgconf 		tar 		xz 	; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .irssi-rundeps $runDeps; 	apk del --no-network .build-deps; 		irssi --version # buildkit
# Thu, 05 Nov 2026 18:16:36 GMT
WORKDIR /home/user
# Thu, 05 Nov 2026 18:16:36 GMT
USER user
# Thu, 05 Nov 2026 18:16:36 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98075b8354a00af8cd754f659acdeb71e63b663094afefc5f3e3d5826b41bba8`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 11.4 MB (11364945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d82c65930b81ebdd0b42b966ef8c33baf21d01c0da3ce19f2bcf3520f7165fb`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80407b4d39455a636b3ad42ffa1c7e42fb3933ad132949ef163590e5cc54ac`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 6.2 MB (6204981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:alpine3.23` - unknown; unknown

```console
$ docker pull irssi@sha256:1038b62ab49bd4e651c9339e27203f780644bd3829e97bab3eefd33ccdea0e0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1306095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:470a73da7320635c4bb1f055661cad03623d59e9cf3a3d4285ff76bf84990164`

```dockerfile
```

-	Layers:
	-	`sha256:15348a0e166d7840dcb90d22f9aef68e8ef70c496e845cd7667d338c7bf2a2c5`  
		Last Modified: Thu, 05 Nov 2026 18:16:48 GMT  
		Size: 1.3 MB (1288597 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e522bf53ac5c040ff0ef857951718702fcb095bcc3d91bbff9ca3efc235dde35`  
		Last Modified: Thu, 05 Nov 2026 18:16:47 GMT  
		Size: 17.5 KB (17498 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:latest`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:latest` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:latest` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:latest` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

## `irssi:trixie`

```console
$ docker pull irssi@sha256:26901f7bb93de5a417df379175c2070f2effaf6fd978e79b96b60a459953867f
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

### `irssi:trixie` - linux; amd64

```console
$ docker pull irssi@sha256:419faa966bdc192fc61fb34a350adcf006fdecf9c46fa5669f35ee795c85727b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.0 MB (54041651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f91324047ca93b044dc96a7771df9c69e356dca30b7619f5de52f2262c07c`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:48 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:48 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:48 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:26 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:26 GMT
USER user
# Sat, 19 Dec 2026 02:15:26 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b8f382922bdb0b713703a0599fab21961b178ce94e788eb12b43aef3be0830`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 19.2 MB (19239078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd022b731f3d4d3dd3516ca035cc9464e06ca935aceff2593ad9bb5e40f3813e`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de832dcad66053940413195994f6bce36cb7df28e28584e057567436069b444`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 4.9 MB (4869398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:44f22c5919c7e57caf5451f559f4f09250ad370046ecfc95c07afe58ee1d7850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b01d35b0053196289d58ac2bc58e0c186630f09ae1f8fe966dd720b66a0ae1c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc23ba4d4d942d53bcc7824f1873efb067d5ab170819be4bf141489479d0bc52`  
		Last Modified: Sat, 19 Dec 2026 02:15:40 GMT  
		Size: 5.6 MB (5603543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c6f0c769c8832a4cad82d804983b6901f63ac028bd6cf9e98260a345bc2cd32`  
		Last Modified: Sat, 19 Dec 2026 02:15:39 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; arm variant v5

```console
$ docker pull irssi@sha256:895bcf4dc8ee6e2fd9d9d327ca6fd119983fe47ba1c5ac422da90e2e3e7ea46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51121172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744741a075ab12e3b6ed222922e8059a7da087ce66807d5faa79b712f3433815`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:15:00 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:15:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:15:00 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:49 GMT
USER user
# Sat, 19 Dec 2026 02:15:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b58dc9057130d08c9319615aef41befa7e89e9cccd33e552e834822485e1bb9`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 18.3 MB (18310188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5a3434c397e2c91b3df1bb6f04d0ce686e6cdfb3336598f382147c43be4b15`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3912ca2491c0030b2bb6158416d111e3a48201e3ad9ce6616cf4a010462fa4e`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 4.7 MB (4711225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:c380176653d5a9fa3fa9ac14b86c704ff2c2499ec2d87b9068114b4008e47899
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5619881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b2ebc505d17b88760277be0dd95ef56bad3885aa77e33800b13597125a870d4`

```dockerfile
```

-	Layers:
	-	`sha256:cb16af4cc10f77e5daa0c392169874eefd5925fa366e272c13a93ac29692c27f`  
		Last Modified: Sat, 19 Dec 2026 02:16:06 GMT  
		Size: 5.6 MB (5601092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f9c2192f5a117261f9bbedd79e749644dc1226972c9672e517d8b026e92e260`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e5405fb504c12654d2020339d48b5ca121738536af93e242fc10af29c778f712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48853274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d522bca0d7269bbcba20232c9cd4f731b05f1aa237fcb379eb53751d1542412`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:12:46 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:12:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:12:46 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:13:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:13:33 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:13:33 GMT
USER user
# Sat, 19 Dec 2026 02:13:33 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff13e67a1742bafaddfb4cf8f4555ab052ebd08644f78f2919b2031124af3d4f`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 17.9 MB (17939607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca0aad683c07bf9ca1e22725c37856fd33769557c94541ef85a9f9ec3d68a02`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab18730618438e753d41099d6f7afb618aec54a86c954500b9181ccb63e2975c`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 4.6 MB (4561562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:49a0d447f698c9afa72b08bba2ad655aa2fbb2279ccee43186f1160fde468280
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5622903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa279b480934019c0df8f322712627849276a538b33471cb6c05faf15356d09`

```dockerfile
```

-	Layers:
	-	`sha256:b85b9799bedd0e15ab4c36a2a94a9ca44be4d42baedee310fe8ba42d5a522523`  
		Last Modified: Sat, 19 Dec 2026 02:13:50 GMT  
		Size: 5.6 MB (5604114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:859d4522c535c911e886c80e8050c820f3f0e1765f8575c31c42577935b271a6`  
		Last Modified: Sat, 19 Dec 2026 02:13:49 GMT  
		Size: 18.8 KB (18789 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; arm64 variant v8

```console
$ docker pull irssi@sha256:015cc8c7b652e43c78ce35a7e8c2dfde01e9904fa600a134c161372f9cd94af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.1 MB (54148190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8e7809079adcda1d2860c55edce24306aa6c84bd9d7f24653cdaa3f9aae1f0e`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:14 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:14 GMT
USER user
# Sat, 19 Dec 2026 02:15:14 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36cc42e7fe87d5592e23144f1ff8eed564e1f537b73142df11cf10625b7a85c0`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 19.1 MB (19078348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abaa159417c8423dc730e0a8c8bb88097eaec82c28676fab8bee5101a4e42ce`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e10d888b5f73b59ad9f5ba90e01a9578f146ece69ecf55e7f1c3e2913fb6621`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 4.8 MB (4782186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:cf8d8d04cedb7e1086614e079a0fce62d014c40a9caf1f30f5a6dc042fb3821e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5628880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7cee8cc7c214acbe7f25d36f5c8f324537722904a57b407421b93dd678bcb3`

```dockerfile
```

-	Layers:
	-	`sha256:5750de7eb63ddf5f65ee84a2c6f4a32c2382220779c5dffd01812a758274eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 5.6 MB (5610047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b481785ab61b7aa2f5f91de4f90df8d438bb1e65623cbbd62a4eadf52c9c9538`  
		Last Modified: Sat, 19 Dec 2026 02:15:30 GMT  
		Size: 18.8 KB (18833 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; 386

```console
$ docker pull irssi@sha256:c37e4f7bd8c110f9c01e07857e168ad2e9b481847c38c33e2df12d55af2ee417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.1 MB (55079190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe5c9f2b2c3f3c8296e83f7f6a57a60dba93c0dadde595ef4b8766a2e6e2e50d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:14:36 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:14:36 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:14:36 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:15:18 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:15:18 GMT
USER user
# Sat, 19 Dec 2026 02:15:18 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3377b9d001cee91acc5cdc4dea7874ef6c9d6d931a70324985efcd2b6746f57c`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 18.8 MB (18760891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e3d0b34ca492cf0f26a973ac9179e6d512d51d9d4fce77fa9e187fa211fc08`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd0d7be75f6f1fc141382d3ad49ac4ae66a9c12c1ce65a14504905d2ed90f898`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 4.9 MB (4869869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:6a129db30e6feb2215c621240c07dc1b7ae8de987cc928721e84e7bd342ae78d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5618150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5a33936893d3c73fb83c89b819a374a8c1d51392b2f48c0d735f08e81bcc6a6`

```dockerfile
```

-	Layers:
	-	`sha256:ef26eb5d7614cf43c65b6ec10597d8a350ddd810ecb876378f9bc6033faf4f64`  
		Last Modified: Sat, 19 Dec 2026 02:15:32 GMT  
		Size: 5.6 MB (5599555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a75e7e5227910bb5e8bddc16c2ac74ee731a88af145056828fa948319a75cfa1`  
		Last Modified: Sat, 19 Dec 2026 02:15:31 GMT  
		Size: 18.6 KB (18595 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; ppc64le

```console
$ docker pull irssi@sha256:884941b21814abe8fa6d6d482f6329656b6deb11a210c72d52e7878efef1c03b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.4 MB (58412318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa046afcd865bd2d3150bb73701c2c4a20b577a03550a322b1305b9cf1fd5d`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:21:24 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:21:24 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:21:24 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:22:47 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:22:47 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:22:47 GMT
USER user
# Sat, 19 Dec 2026 02:22:47 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155074b6b56e7fd1100e3847dc4af7f670d329ccd77b7e2792c8cd4640c651ff`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 19.6 MB (19570728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de94afb10e0d2f1cdc548d7ff6e9d7d8c1549cb1b130232ceb018feb491e3678`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 3.3 KB (3337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0354bce7af84261b005f1c489b9cac0fcdcbe3d37c87e223d66912189affc1a`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.1 MB (5099882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:0e8be9198e46d57d6c6cdb58854a7d59060997182337285ae8fd17a7d0d5915c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5629519 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35271c225d9494d44444c749b03845877bb0828635041257cada1277e260c0a9`

```dockerfile
```

-	Layers:
	-	`sha256:bdc7bd97f0f2be81d3f251728ab2c0514e6b85017b00da1e70cdd08ec18e6ef9`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 5.6 MB (5610796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c57dda1c339cc82ff04ed895fc4bac32a03caf066a7427f3fec6f771beb82411`  
		Last Modified: Sat, 19 Dec 2026 02:23:19 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; riscv64

```console
$ docker pull irssi@sha256:84c7dc48a4b21d7f70f987e55da4c2330f08762ca5ffbe619db9336aedbe7541
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.9 MB (51860904 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50cc92a4a204b653b0f6eb4ea28e5d1a7f257fe24d0b3885582d59b611619c82`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 14:01:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV HOME=/home/user
# Mon, 21 Dec 2026 14:01:26 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Mon, 21 Dec 2026 14:01:26 GMT
ENV LANG=C.UTF-8
# Mon, 21 Dec 2026 14:01:26 GMT
ENV IRSSI_VERSION=1.4.5
# Mon, 21 Dec 2026 14:08:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Mon, 21 Dec 2026 14:08:44 GMT
WORKDIR /home/user
# Mon, 21 Dec 2026 14:08:44 GMT
USER user
# Mon, 21 Dec 2026 14:08:44 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6007393cd7a7b7fbd1242c54ea34c5425eb17571972876a7df9e52116f4a7fe1`  
		Last Modified: Mon, 21 Dec 2026 14:12:15 GMT  
		Size: 18.6 MB (18573845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1d686e0cd4ea5ec9c7147f28745da03078741503a4e03d0bd8ea41dfa31a88`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 3.3 KB (3333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c543a59a0f1799c506e3d105ab90f05666441f5fd03f86110bd32e57a37c43bd`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 4.9 MB (4862606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:64fa139c3fbd09dcd517ca1378dd5bb3fcf9198fac36d1e7b0ebb610731d27ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4a339472019217bb9fa434cbbae23ae03fd682534f189729178a96b980ed130`

```dockerfile
```

-	Layers:
	-	`sha256:06a1b4e37ddb6c3aabbfa6e60f0f8c22d7889f2e70f70364ad505c00e423446f`  
		Last Modified: Mon, 21 Dec 2026 14:12:13 GMT  
		Size: 5.6 MB (5595325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08cbbe1ab961f37bccd06ba289068d6cd34b4e8fd8f13f3290172b20b15b02dc`  
		Last Modified: Mon, 21 Dec 2026 14:12:11 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:trixie` - linux; s390x

```console
$ docker pull irssi@sha256:cffb21f54a5c3f55bce2fba8a98651e3f6f5a55517621d4638f90d6cd3d790dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.7 MB (54697983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85509aeb4e89c881f4f8338f99a2a37876e374e38f1bbb045c5330857bd1eca1`
-	Default Command: `["irssi"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV HOME=/home/user
# Sat, 19 Dec 2026 02:16:12 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Sat, 19 Dec 2026 02:16:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:16:12 GMT
ENV IRSSI_VERSION=1.4.5
# Sat, 19 Dec 2026 02:16:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Sat, 19 Dec 2026 02:16:49 GMT
WORKDIR /home/user
# Sat, 19 Dec 2026 02:16:49 GMT
USER user
# Sat, 19 Dec 2026 02:16:49 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8875e9d80343e73cfb337b59e733fa0335490c60bacb9cfba57379099ab5801c`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 19.8 MB (19791873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eed4620a57a7d88e70f0f4412d620b0ea3fede4b0ab2bbb2e0037515c31bd49`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 3.3 KB (3330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3ae53bdbb92ad364748b05896e9581e7685a0815e1d1825c8c7b9e3c794115f`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 4.9 MB (4908513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:acf59256c3f5e4782f0cee8f3dffbb37de9293ce8694d3004c3a7856ffaa5652
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5623099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a62b184a1b74b7a2124471575ab8d8f3a7d933cf11eb60878fbc838c0a5dabee`

```dockerfile
```

-	Layers:
	-	`sha256:1031597ed11f28ce811bb32358771d5b1eb7b9eb1ce1b52e6fc7dba7f0dafa2d`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 5.6 MB (5604448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62e0c6859653d525ca3c8093867d03c54d8be0ea7494c00329887aa107828b74`  
		Last Modified: Sat, 19 Dec 2026 02:17:13 GMT  
		Size: 18.7 KB (18651 bytes)  
		MIME: application/vnd.in-toto+json
