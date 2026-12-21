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
