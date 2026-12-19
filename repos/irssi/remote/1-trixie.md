## `irssi:1-trixie`

```console
$ docker pull irssi@sha256:5a488aeb41756d8702a3f7cdc4e25c606cab5b4b3df75ef9823c8810db50d995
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
$ docker pull irssi@sha256:bac386d5b5e4e669436d5c33dcf95130b43df169834db47a66b1771cb9cc04f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.0 MB (51029203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9106746480d13919181510e2fca0f98d0084f078cd4361b474aa3cc9086c1fa`
-	Default Command: `["irssi"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:14:41 GMT
ENV HOME=/home/user
# Tue, 24 Nov 2026 04:14:41 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 24 Nov 2026 04:14:41 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:14:41 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 24 Nov 2026 04:15:31 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Tue, 24 Nov 2026 04:15:31 GMT
WORKDIR /home/user
# Tue, 24 Nov 2026 04:15:31 GMT
USER user
# Tue, 24 Nov 2026 04:15:31 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c73479138ac673708a5fec65e51ce0edde2d941b465ea7ad43e6db428d9b55d`  
		Last Modified: Tue, 24 Nov 2026 04:15:42 GMT  
		Size: 18.3 MB (18306037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90f7ca091516e988534d0f09813426b1b54a14cf46314b14632b38837315fdfa`  
		Last Modified: Tue, 24 Nov 2026 04:15:41 GMT  
		Size: 3.3 KB (3327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aeb4306cf8378bf006b1d0f65029843f1a6bd0064f458dc2733f84f692c60f1d`  
		Last Modified: Tue, 24 Nov 2026 04:15:42 GMT  
		Size: 4.7 MB (4711022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:b81f4386e87e0d409800b0386ff14a7b94aa99b4e85bee11e06f7567bef63038
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5612184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd3dbf52af76931ebd2080819978f24ca9086289bd632ccb8410ad5fa7a0c355`

```dockerfile
```

-	Layers:
	-	`sha256:dd370119784ab96b4f2d03b5a9177d890f221874a1d3680164e97353bb5899c0`  
		Last Modified: Tue, 24 Nov 2026 04:15:42 GMT  
		Size: 5.6 MB (5593397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e801bb190ce873079036566599443bb33523bff6156f1508ce4805cf93035245`  
		Last Modified: Tue, 24 Nov 2026 04:15:41 GMT  
		Size: 18.8 KB (18787 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; arm variant v7

```console
$ docker pull irssi@sha256:e1bf1212a5e93e6c44ab07261066b0f4cd0b5c84f4f54e947aa6a34b5e4d1b85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.8 MB (48762576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3862d1f27b2a927452327b4cea4a69965096b2c7840fece3aa05e254c2045f4`
-	Default Command: `["irssi"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:20:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:20:13 GMT
ENV HOME=/home/user
# Tue, 24 Nov 2026 04:20:13 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 24 Nov 2026 04:20:13 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:20:13 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 24 Nov 2026 04:20:54 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Tue, 24 Nov 2026 04:20:55 GMT
WORKDIR /home/user
# Tue, 24 Nov 2026 04:20:55 GMT
USER user
# Tue, 24 Nov 2026 04:20:55 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68b6f18cfebee93ffa901a17bb41e5dafbdd2dd07727a8fb5f2a0fbb17e4bd3`  
		Last Modified: Tue, 24 Nov 2026 04:21:05 GMT  
		Size: 17.9 MB (17935385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7550455594fcfa52fe32a1cca8e6455a295e92b00081d1d47699392f840a75a`  
		Last Modified: Tue, 24 Nov 2026 04:21:05 GMT  
		Size: 3.3 KB (3328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:816e64db09dacbca2882225fc541a2a06b0d1e526e519ca98c0c93492e4af5ac`  
		Last Modified: Tue, 24 Nov 2026 04:21:05 GMT  
		Size: 4.6 MB (4561371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:65ef887f995bcca37fe42b7ba4bde3d35e7d4e3722ec673f5421112ecb6b8e05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5615208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abd82f57b918d4463cf4dbc531e4a828196bb9e2c025ee53d6f8767e23948208`

```dockerfile
```

-	Layers:
	-	`sha256:cbff29ef1efa4ba10c1f237af9a401a850e1f5e924b257c75123687f216bf15c`  
		Last Modified: Tue, 24 Nov 2026 04:21:05 GMT  
		Size: 5.6 MB (5596419 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b4e69a6cd48bd4fc33136cee98bb9907eabe9ab8c43974506398e126a3210af`  
		Last Modified: Tue, 24 Nov 2026 04:21:05 GMT  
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
$ docker pull irssi@sha256:aa124609203a3a98fa1ceae427debd64e11c46e6f2d7ff17e7a49253c6cb27b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.3 MB (58324628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34dbdec57a8ee457db715bceb612aea0a3a79c6bd18190017018f5b8f8c98e18`
-	Default Command: `["irssi"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:24:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:24:15 GMT
ENV HOME=/home/user
# Tue, 24 Nov 2026 04:24:15 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 24 Nov 2026 04:24:15 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:24:15 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 24 Nov 2026 04:25:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Tue, 24 Nov 2026 04:25:43 GMT
WORKDIR /home/user
# Tue, 24 Nov 2026 04:25:43 GMT
USER user
# Tue, 24 Nov 2026 04:25:43 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d40040ff7c924fd070789a90df56f27eab4e574660c268dd423f48d3ceda7de`  
		Last Modified: Tue, 24 Nov 2026 04:26:03 GMT  
		Size: 19.6 MB (19568633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5b568fa79d5599705b5c17e19d295c5202197478716c9c8a14d9bba9735a46`  
		Last Modified: Tue, 24 Nov 2026 04:26:03 GMT  
		Size: 3.3 KB (3325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675e1e37181eef3ad607cb7892abbb5c394a3a33236be06b98e6a488d3d376e6`  
		Last Modified: Tue, 24 Nov 2026 04:26:03 GMT  
		Size: 5.1 MB (5099999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:0949eb88547835e917a0afa69c6898c92ebd0c63e31fcf8b663851ae15376f71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5621602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:467625068771cd8c74b3cf51595af73868383680f50dcc2da480ced2e660cba0`

```dockerfile
```

-	Layers:
	-	`sha256:92bb1fefc5b5546dc8580b76650ce375b8d68e957503d95472377c8ea2043ff3`  
		Last Modified: Tue, 24 Nov 2026 04:26:03 GMT  
		Size: 5.6 MB (5602879 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72c23bb743a8d46747a814e5975f9097a066f144d600fd6abbf099ee4e05b7d0`  
		Last Modified: Tue, 24 Nov 2026 04:26:03 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; riscv64

```console
$ docker pull irssi@sha256:95dafcd6241752d6cb8c40b996070d297dde6d7c00e493e9b1e5cc2bf50cf2ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.8 MB (51771068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8023e546ffe5c0853ea6bc26b3d27f14724e618a6f062bf1d7df55217fe4317f`
-	Default Command: `["irssi"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 01:35:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 25 Nov 2026 01:35:58 GMT
ENV HOME=/home/user
# Wed, 25 Nov 2026 01:35:58 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Wed, 25 Nov 2026 01:35:58 GMT
ENV LANG=C.UTF-8
# Wed, 25 Nov 2026 01:35:58 GMT
ENV IRSSI_VERSION=1.4.5
# Wed, 25 Nov 2026 01:43:05 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Wed, 25 Nov 2026 01:43:05 GMT
WORKDIR /home/user
# Wed, 25 Nov 2026 01:43:05 GMT
USER user
# Wed, 25 Nov 2026 01:43:05 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87f0a9a9d89a56876609158e8eb60139be0b18d13ba4f320cead782b16d2abe2`  
		Last Modified: Wed, 25 Nov 2026 01:45:05 GMT  
		Size: 18.6 MB (18571359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:554591e734c48abff5144742fcfc164c119e36094f63159341fe209d716ee1c5`  
		Last Modified: Wed, 25 Nov 2026 01:45:01 GMT  
		Size: 3.3 KB (3329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea272dab02c010f7722e3d27985636c4f2fd0f4fcf79328d0a42cbfd00ab6c1`  
		Last Modified: Wed, 25 Nov 2026 01:45:03 GMT  
		Size: 4.9 MB (4862700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:d4afa2822ddd9b8e5b53b2e44752de9cf49106aed924625782dc15cd7d41aaeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5605874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b14359fda60f74ff6a0c755f051b78fd2f3fc020cebd11c5546294deefb4ce84`

```dockerfile
```

-	Layers:
	-	`sha256:d5d420a34d132628457ae01645b164019b5b329bc8f284bd4269386e691f1789`  
		Last Modified: Wed, 25 Nov 2026 01:45:03 GMT  
		Size: 5.6 MB (5587151 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b15cc95c9d7bb58e93f6d32fac524d8b07675b56fd1eb0e0109b05a6cb8c7394`  
		Last Modified: Wed, 25 Nov 2026 01:45:00 GMT  
		Size: 18.7 KB (18723 bytes)  
		MIME: application/vnd.in-toto+json

### `irssi:1-trixie` - linux; s390x

```console
$ docker pull irssi@sha256:23a01a27df630e833b1fa53b336fbb1c1df2cc446523cb9a1b4b227740f1d1f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.6 MB (54608421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb3d42d794a7011ac0b43564e683e87875950d138ef2afec2ec52f44e7bcac71`
-	Default Command: `["irssi"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:14:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		libdatetime-perl 		libwww-perl 		perl 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:14:57 GMT
ENV HOME=/home/user
# Tue, 24 Nov 2026 04:14:57 GMT
RUN set -eux; 	useradd --create-home --home-dir "$HOME" user; 	mkdir "$HOME/.irssi"; 	chown -R user:user "$HOME" # buildkit
# Tue, 24 Nov 2026 04:14:57 GMT
ENV LANG=C.UTF-8
# Tue, 24 Nov 2026 04:14:57 GMT
ENV IRSSI_VERSION=1.4.5
# Tue, 24 Nov 2026 04:15:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		gnupg 		libglib2.0-dev 		libncurses-dev 		libperl-dev 		libssl-dev 		libtool 		lynx 		meson 		ninja-build 		pkg-config 		xz-utils 	; 	rm -rf /var/lib/apt/lists/*; 		wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz" -O /tmp/irssi.tar.xz; 	wget "https://github.com/irssi/irssi/releases/download/${IRSSI_VERSION}/irssi-${IRSSI_VERSION}.tar.xz.asc" -O /tmp/irssi.tar.xz.asc; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 7EE65E3082A5FB06AC7C368D00CCB587DDBEF0E1; 	gpg --batch --verify /tmp/irssi.tar.xz.asc /tmp/irssi.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /tmp/irssi.tar.xz.asc; 		mkdir -p /usr/src/irssi; 	tar -xf /tmp/irssi.tar.xz -C /usr/src/irssi --strip-components 1; 	rm /tmp/irssi.tar.xz; 		cd /usr/src/irssi; 	meson 		-Denable-true-color=yes 		-Dwith-bot=yes 		-Dwith-perl=yes 		-Dwith-proxy=yes 		Build 	; 	ninja -C Build -j "$(nproc)"; 	ninja -C Build install; 		cd /; 	rm -rf /usr/src/irssi; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		irssi --version # buildkit
# Tue, 24 Nov 2026 04:15:32 GMT
WORKDIR /home/user
# Tue, 24 Nov 2026 04:15:32 GMT
USER user
# Tue, 24 Nov 2026 04:15:32 GMT
CMD ["irssi"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e3b11e8110791136459f3e4f209c4c88484a8ef09106b3ddee8f58741e78258`  
		Last Modified: Tue, 24 Nov 2026 04:15:46 GMT  
		Size: 19.8 MB (19786637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a3d0160f4dacae8ad1c8e2ece22becd2a22a53ed9f4f70a9dc5353849932cd3`  
		Last Modified: Tue, 24 Nov 2026 04:15:46 GMT  
		Size: 3.3 KB (3326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef177942cd00b14a48678a2bf2e76d4fb8835174dbb61e9967ab1a5d32600565`  
		Last Modified: Tue, 24 Nov 2026 04:15:46 GMT  
		Size: 4.9 MB (4908400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `irssi:1-trixie` - unknown; unknown

```console
$ docker pull irssi@sha256:d63988467f38e6a8b4b37d66e56e9782638d8ca9f3fb2ed48089b6fdfa7748b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5615403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97d5f9d66343af5972827d169d8cd809dde7209c905632ef054978a2ad3eb451`

```dockerfile
```

-	Layers:
	-	`sha256:81dcfa5720947a2520da94d8bbb375346dc7d52dd6211693503c4a5f91083a04`  
		Last Modified: Tue, 24 Nov 2026 04:15:46 GMT  
		Size: 5.6 MB (5596753 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cbd62d5c6a484a15bfee26ff6bcc606f2ee42f8249117aeb90108a1e3685fd3`  
		Last Modified: Tue, 24 Nov 2026 04:15:46 GMT  
		Size: 18.6 KB (18650 bytes)  
		MIME: application/vnd.in-toto+json
