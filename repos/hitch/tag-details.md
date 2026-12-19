<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `hitch`

-	[`hitch:1`](#hitch1)
-	[`hitch:1.8`](#hitch18)
-	[`hitch:1.8.0`](#hitch180)
-	[`hitch:1.8.0-1`](#hitch180-1)
-	[`hitch:latest`](#hitchlatest)

## `hitch:1`

```console
$ docker pull hitch@sha256:306b1b5ed25f0ad441f18b69b07b8fd72361fec9524da09d01ce224e813aaa35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hitch:1` - linux; amd64

```console
$ docker pull hitch@sha256:57801b5b2d411a054642f27556f5051f684bd3e91b5f75f5cfdd97507d97da62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.3 MB (32292855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a0941ae17e39cec9a7e428b9a588c84fbaa7ff7dace3f9cbaa71a4d603b640b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:29 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:29 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:29 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:29 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:29 GMT
CMD []
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8aa8bb76e07a6436ee140aeb926db664913e8e083f30250b6079b498ff56a19`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 4.0 MB (4038628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3131c2a8475bd57877ddb9a12184f209c899bc1f50d885421d203af99c92dc1`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:adfa77e3826f7714408ae730979f73c8123379f05c31467193e9c992826bb965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e265ab036c4fbdfe6fdc2402d616624ff2ee7ac9bde0d08b0152d56b2918ff75`

```dockerfile
```

-	Layers:
	-	`sha256:288b84a02d99665ab82972d592bdcc65a91626dafc900450107e165c1962af08`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 2.5 MB (2547433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af66b5b02bad5157abf1fe2c4613777c2bad44b2d83074ec067dbeac3292467b`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 13.6 KB (13582 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1` - linux; arm variant v7

```console
$ docker pull hitch@sha256:eadfd651438a7d58dacaaba8d104f588328128047bb22ac710517d645e425661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27372482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0eac7749df9ba35c94101c1e7a3d89afa0e02f88519cbb2d64cb115dac063b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:19:41 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:19:41 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:19:41 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:19:41 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:19:41 GMT
CMD []
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e58af82e5ee22e51028d21fabc1532dc589820cfd8f829bf4911b1a8f227f1`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 3.4 MB (3406690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18a0180160cb26b1541245eed18f9cde339091cc1d1bf42d6fc4246cf430dcf`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:b2cd57b94a12657d9a8cfd5afb957288ac0e5bc651b77e55738c370c4f01eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2563335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:080bcbf1c21359114e74d5618edc7b2bf757f20c134e1f82848519602dc4b41b`

```dockerfile
```

-	Layers:
	-	`sha256:4b2a9a31af5c1ccc30ae1300bbaa3c4466331ddf92833b75197a1435bf1fe3fb`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 2.5 MB (2549665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:731f83f7e72cb216291e50ca29544075803f3dca668e70444dc4ad9e4eb72767`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 13.7 KB (13670 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1` - linux; arm64 variant v8

```console
$ docker pull hitch@sha256:e45a200e1679be7617abead53eba94cae25f6094600f342d4a4f19a257ebb398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.0 MB (32042114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd73ed45b5c2067a333c2462be9bfaafe5e2dec82c340a09b5d3545a6444bfb6`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:15:48 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:15:48 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:15:48 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:15:48 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:15:48 GMT
CMD []
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e56cc05d2a77467ecaf72ac378e9a92415f5e1332b1172bfe404e2664ab7712`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 3.9 MB (3887554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac3ea87306d62856227cbc97fa06261947381d330784ef56d387a96ca8bf79e`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 413.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:62e1dad88f099b7d8a7744e07be1b2e1db313b2acfe01f387a9018a3ee06b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a95e7b312055ccf37087e0d6fb83a7f0782911b8c0a67db2b564e06396860a8`

```dockerfile
```

-	Layers:
	-	`sha256:8de50b8b2cc01ddf426e8f88dc98fc08fd81df738e6c32f4838c01c63f4a422a`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 2.5 MB (2547703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e7c7c079309282fb2cd091571208160295e4ec39c8ebd7663e56bebd7d6828`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 13.7 KB (13697 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1` - linux; 386

```console
$ docker pull hitch@sha256:df70935d822bd38c1ec0aa794561caed17cc977b580f9a8c7e2156eb2f81ba5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33278327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2803fb1b5992c3ef1441de9c17fdb4cf02a3d14b014577fe85e1600405c3325`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:42 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:42 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:42 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:42 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:42 GMT
CMD []
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac468767826e7ef8ee647f3b7616c6af2c89a1888eec3e14ad1ba9689d6c8f07`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 4.0 MB (4035366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea96bc0dca72c6105109d3ca461d6a9c989bef26bb9244ff7bc544662e363a17`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:2370b55eee09b7325a8233f80333b840946423786c5bd9364239948e43ec8353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6055b8ab7baaec9badc452e89eaaf5e82b75b63d46e234a43f3e74199d15ab79`

```dockerfile
```

-	Layers:
	-	`sha256:7567c562541a84e1c34accc0b9bfbde9656be9f7ad39ee283efbe85770befeec`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 2.5 MB (2544514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ab4fd7ba05f77bfdd5b8365827ecd432090a648d68efb00fa99db080fbebe26`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 13.5 KB (13544 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8`

```console
$ docker pull hitch@sha256:306b1b5ed25f0ad441f18b69b07b8fd72361fec9524da09d01ce224e813aaa35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hitch:1.8` - linux; amd64

```console
$ docker pull hitch@sha256:57801b5b2d411a054642f27556f5051f684bd3e91b5f75f5cfdd97507d97da62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.3 MB (32292855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a0941ae17e39cec9a7e428b9a588c84fbaa7ff7dace3f9cbaa71a4d603b640b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:29 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:29 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:29 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:29 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:29 GMT
CMD []
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8aa8bb76e07a6436ee140aeb926db664913e8e083f30250b6079b498ff56a19`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 4.0 MB (4038628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3131c2a8475bd57877ddb9a12184f209c899bc1f50d885421d203af99c92dc1`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:adfa77e3826f7714408ae730979f73c8123379f05c31467193e9c992826bb965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e265ab036c4fbdfe6fdc2402d616624ff2ee7ac9bde0d08b0152d56b2918ff75`

```dockerfile
```

-	Layers:
	-	`sha256:288b84a02d99665ab82972d592bdcc65a91626dafc900450107e165c1962af08`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 2.5 MB (2547433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af66b5b02bad5157abf1fe2c4613777c2bad44b2d83074ec067dbeac3292467b`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 13.6 KB (13582 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8` - linux; arm variant v7

```console
$ docker pull hitch@sha256:eadfd651438a7d58dacaaba8d104f588328128047bb22ac710517d645e425661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27372482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0eac7749df9ba35c94101c1e7a3d89afa0e02f88519cbb2d64cb115dac063b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:19:41 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:19:41 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:19:41 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:19:41 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:19:41 GMT
CMD []
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e58af82e5ee22e51028d21fabc1532dc589820cfd8f829bf4911b1a8f227f1`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 3.4 MB (3406690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18a0180160cb26b1541245eed18f9cde339091cc1d1bf42d6fc4246cf430dcf`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:b2cd57b94a12657d9a8cfd5afb957288ac0e5bc651b77e55738c370c4f01eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2563335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:080bcbf1c21359114e74d5618edc7b2bf757f20c134e1f82848519602dc4b41b`

```dockerfile
```

-	Layers:
	-	`sha256:4b2a9a31af5c1ccc30ae1300bbaa3c4466331ddf92833b75197a1435bf1fe3fb`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 2.5 MB (2549665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:731f83f7e72cb216291e50ca29544075803f3dca668e70444dc4ad9e4eb72767`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 13.7 KB (13670 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8` - linux; arm64 variant v8

```console
$ docker pull hitch@sha256:e45a200e1679be7617abead53eba94cae25f6094600f342d4a4f19a257ebb398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.0 MB (32042114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd73ed45b5c2067a333c2462be9bfaafe5e2dec82c340a09b5d3545a6444bfb6`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:15:48 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:15:48 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:15:48 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:15:48 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:15:48 GMT
CMD []
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e56cc05d2a77467ecaf72ac378e9a92415f5e1332b1172bfe404e2664ab7712`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 3.9 MB (3887554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac3ea87306d62856227cbc97fa06261947381d330784ef56d387a96ca8bf79e`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 413.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:62e1dad88f099b7d8a7744e07be1b2e1db313b2acfe01f387a9018a3ee06b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a95e7b312055ccf37087e0d6fb83a7f0782911b8c0a67db2b564e06396860a8`

```dockerfile
```

-	Layers:
	-	`sha256:8de50b8b2cc01ddf426e8f88dc98fc08fd81df738e6c32f4838c01c63f4a422a`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 2.5 MB (2547703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e7c7c079309282fb2cd091571208160295e4ec39c8ebd7663e56bebd7d6828`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 13.7 KB (13697 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8` - linux; 386

```console
$ docker pull hitch@sha256:df70935d822bd38c1ec0aa794561caed17cc977b580f9a8c7e2156eb2f81ba5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33278327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2803fb1b5992c3ef1441de9c17fdb4cf02a3d14b014577fe85e1600405c3325`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:42 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:42 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:42 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:42 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:42 GMT
CMD []
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac468767826e7ef8ee647f3b7616c6af2c89a1888eec3e14ad1ba9689d6c8f07`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 4.0 MB (4035366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea96bc0dca72c6105109d3ca461d6a9c989bef26bb9244ff7bc544662e363a17`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:2370b55eee09b7325a8233f80333b840946423786c5bd9364239948e43ec8353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6055b8ab7baaec9badc452e89eaaf5e82b75b63d46e234a43f3e74199d15ab79`

```dockerfile
```

-	Layers:
	-	`sha256:7567c562541a84e1c34accc0b9bfbde9656be9f7ad39ee283efbe85770befeec`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 2.5 MB (2544514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ab4fd7ba05f77bfdd5b8365827ecd432090a648d68efb00fa99db080fbebe26`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 13.5 KB (13544 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8.0`

```console
$ docker pull hitch@sha256:306b1b5ed25f0ad441f18b69b07b8fd72361fec9524da09d01ce224e813aaa35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hitch:1.8.0` - linux; amd64

```console
$ docker pull hitch@sha256:57801b5b2d411a054642f27556f5051f684bd3e91b5f75f5cfdd97507d97da62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.3 MB (32292855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a0941ae17e39cec9a7e428b9a588c84fbaa7ff7dace3f9cbaa71a4d603b640b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:29 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:29 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:29 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:29 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:29 GMT
CMD []
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8aa8bb76e07a6436ee140aeb926db664913e8e083f30250b6079b498ff56a19`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 4.0 MB (4038628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3131c2a8475bd57877ddb9a12184f209c899bc1f50d885421d203af99c92dc1`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:adfa77e3826f7714408ae730979f73c8123379f05c31467193e9c992826bb965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e265ab036c4fbdfe6fdc2402d616624ff2ee7ac9bde0d08b0152d56b2918ff75`

```dockerfile
```

-	Layers:
	-	`sha256:288b84a02d99665ab82972d592bdcc65a91626dafc900450107e165c1962af08`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 2.5 MB (2547433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af66b5b02bad5157abf1fe2c4613777c2bad44b2d83074ec067dbeac3292467b`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 13.6 KB (13582 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0` - linux; arm variant v7

```console
$ docker pull hitch@sha256:eadfd651438a7d58dacaaba8d104f588328128047bb22ac710517d645e425661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27372482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0eac7749df9ba35c94101c1e7a3d89afa0e02f88519cbb2d64cb115dac063b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:19:41 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:19:41 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:19:41 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:19:41 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:19:41 GMT
CMD []
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e58af82e5ee22e51028d21fabc1532dc589820cfd8f829bf4911b1a8f227f1`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 3.4 MB (3406690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18a0180160cb26b1541245eed18f9cde339091cc1d1bf42d6fc4246cf430dcf`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:b2cd57b94a12657d9a8cfd5afb957288ac0e5bc651b77e55738c370c4f01eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2563335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:080bcbf1c21359114e74d5618edc7b2bf757f20c134e1f82848519602dc4b41b`

```dockerfile
```

-	Layers:
	-	`sha256:4b2a9a31af5c1ccc30ae1300bbaa3c4466331ddf92833b75197a1435bf1fe3fb`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 2.5 MB (2549665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:731f83f7e72cb216291e50ca29544075803f3dca668e70444dc4ad9e4eb72767`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 13.7 KB (13670 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0` - linux; arm64 variant v8

```console
$ docker pull hitch@sha256:e45a200e1679be7617abead53eba94cae25f6094600f342d4a4f19a257ebb398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.0 MB (32042114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd73ed45b5c2067a333c2462be9bfaafe5e2dec82c340a09b5d3545a6444bfb6`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:15:48 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:15:48 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:15:48 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:15:48 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:15:48 GMT
CMD []
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e56cc05d2a77467ecaf72ac378e9a92415f5e1332b1172bfe404e2664ab7712`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 3.9 MB (3887554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac3ea87306d62856227cbc97fa06261947381d330784ef56d387a96ca8bf79e`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 413.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:62e1dad88f099b7d8a7744e07be1b2e1db313b2acfe01f387a9018a3ee06b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a95e7b312055ccf37087e0d6fb83a7f0782911b8c0a67db2b564e06396860a8`

```dockerfile
```

-	Layers:
	-	`sha256:8de50b8b2cc01ddf426e8f88dc98fc08fd81df738e6c32f4838c01c63f4a422a`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 2.5 MB (2547703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e7c7c079309282fb2cd091571208160295e4ec39c8ebd7663e56bebd7d6828`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 13.7 KB (13697 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0` - linux; 386

```console
$ docker pull hitch@sha256:df70935d822bd38c1ec0aa794561caed17cc977b580f9a8c7e2156eb2f81ba5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33278327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2803fb1b5992c3ef1441de9c17fdb4cf02a3d14b014577fe85e1600405c3325`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:42 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:42 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:42 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:42 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:42 GMT
CMD []
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac468767826e7ef8ee647f3b7616c6af2c89a1888eec3e14ad1ba9689d6c8f07`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 4.0 MB (4035366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea96bc0dca72c6105109d3ca461d6a9c989bef26bb9244ff7bc544662e363a17`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:2370b55eee09b7325a8233f80333b840946423786c5bd9364239948e43ec8353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6055b8ab7baaec9badc452e89eaaf5e82b75b63d46e234a43f3e74199d15ab79`

```dockerfile
```

-	Layers:
	-	`sha256:7567c562541a84e1c34accc0b9bfbde9656be9f7ad39ee283efbe85770befeec`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 2.5 MB (2544514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ab4fd7ba05f77bfdd5b8365827ecd432090a648d68efb00fa99db080fbebe26`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 13.5 KB (13544 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8.0-1`

```console
$ docker pull hitch@sha256:306b1b5ed25f0ad441f18b69b07b8fd72361fec9524da09d01ce224e813aaa35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hitch:1.8.0-1` - linux; amd64

```console
$ docker pull hitch@sha256:57801b5b2d411a054642f27556f5051f684bd3e91b5f75f5cfdd97507d97da62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.3 MB (32292855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a0941ae17e39cec9a7e428b9a588c84fbaa7ff7dace3f9cbaa71a4d603b640b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:29 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:29 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:29 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:29 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:29 GMT
CMD []
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8aa8bb76e07a6436ee140aeb926db664913e8e083f30250b6079b498ff56a19`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 4.0 MB (4038628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3131c2a8475bd57877ddb9a12184f209c899bc1f50d885421d203af99c92dc1`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:adfa77e3826f7714408ae730979f73c8123379f05c31467193e9c992826bb965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e265ab036c4fbdfe6fdc2402d616624ff2ee7ac9bde0d08b0152d56b2918ff75`

```dockerfile
```

-	Layers:
	-	`sha256:288b84a02d99665ab82972d592bdcc65a91626dafc900450107e165c1962af08`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 2.5 MB (2547433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af66b5b02bad5157abf1fe2c4613777c2bad44b2d83074ec067dbeac3292467b`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 13.6 KB (13582 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0-1` - linux; arm variant v7

```console
$ docker pull hitch@sha256:eadfd651438a7d58dacaaba8d104f588328128047bb22ac710517d645e425661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27372482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0eac7749df9ba35c94101c1e7a3d89afa0e02f88519cbb2d64cb115dac063b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:19:41 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:19:41 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:19:41 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:19:41 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:19:41 GMT
CMD []
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e58af82e5ee22e51028d21fabc1532dc589820cfd8f829bf4911b1a8f227f1`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 3.4 MB (3406690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18a0180160cb26b1541245eed18f9cde339091cc1d1bf42d6fc4246cf430dcf`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:b2cd57b94a12657d9a8cfd5afb957288ac0e5bc651b77e55738c370c4f01eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2563335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:080bcbf1c21359114e74d5618edc7b2bf757f20c134e1f82848519602dc4b41b`

```dockerfile
```

-	Layers:
	-	`sha256:4b2a9a31af5c1ccc30ae1300bbaa3c4466331ddf92833b75197a1435bf1fe3fb`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 2.5 MB (2549665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:731f83f7e72cb216291e50ca29544075803f3dca668e70444dc4ad9e4eb72767`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 13.7 KB (13670 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0-1` - linux; arm64 variant v8

```console
$ docker pull hitch@sha256:e45a200e1679be7617abead53eba94cae25f6094600f342d4a4f19a257ebb398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.0 MB (32042114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd73ed45b5c2067a333c2462be9bfaafe5e2dec82c340a09b5d3545a6444bfb6`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:15:48 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:15:48 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:15:48 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:15:48 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:15:48 GMT
CMD []
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e56cc05d2a77467ecaf72ac378e9a92415f5e1332b1172bfe404e2664ab7712`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 3.9 MB (3887554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac3ea87306d62856227cbc97fa06261947381d330784ef56d387a96ca8bf79e`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 413.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:62e1dad88f099b7d8a7744e07be1b2e1db313b2acfe01f387a9018a3ee06b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a95e7b312055ccf37087e0d6fb83a7f0782911b8c0a67db2b564e06396860a8`

```dockerfile
```

-	Layers:
	-	`sha256:8de50b8b2cc01ddf426e8f88dc98fc08fd81df738e6c32f4838c01c63f4a422a`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 2.5 MB (2547703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e7c7c079309282fb2cd091571208160295e4ec39c8ebd7663e56bebd7d6828`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 13.7 KB (13697 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:1.8.0-1` - linux; 386

```console
$ docker pull hitch@sha256:df70935d822bd38c1ec0aa794561caed17cc977b580f9a8c7e2156eb2f81ba5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33278327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2803fb1b5992c3ef1441de9c17fdb4cf02a3d14b014577fe85e1600405c3325`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:42 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:42 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:42 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:42 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:42 GMT
CMD []
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac468767826e7ef8ee647f3b7616c6af2c89a1888eec3e14ad1ba9689d6c8f07`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 4.0 MB (4035366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea96bc0dca72c6105109d3ca461d6a9c989bef26bb9244ff7bc544662e363a17`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:2370b55eee09b7325a8233f80333b840946423786c5bd9364239948e43ec8353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6055b8ab7baaec9badc452e89eaaf5e82b75b63d46e234a43f3e74199d15ab79`

```dockerfile
```

-	Layers:
	-	`sha256:7567c562541a84e1c34accc0b9bfbde9656be9f7ad39ee283efbe85770befeec`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 2.5 MB (2544514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ab4fd7ba05f77bfdd5b8365827ecd432090a648d68efb00fa99db080fbebe26`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 13.5 KB (13544 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:latest`

```console
$ docker pull hitch@sha256:306b1b5ed25f0ad441f18b69b07b8fd72361fec9524da09d01ce224e813aaa35
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hitch:latest` - linux; amd64

```console
$ docker pull hitch@sha256:57801b5b2d411a054642f27556f5051f684bd3e91b5f75f5cfdd97507d97da62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.3 MB (32292855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a0941ae17e39cec9a7e428b9a588c84fbaa7ff7dace3f9cbaa71a4d603b640b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:29 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:29 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:29 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:29 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:29 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:29 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:29 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:29 GMT
CMD []
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8aa8bb76e07a6436ee140aeb926db664913e8e083f30250b6079b498ff56a19`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 4.0 MB (4038628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3131c2a8475bd57877ddb9a12184f209c899bc1f50d885421d203af99c92dc1`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:adfa77e3826f7714408ae730979f73c8123379f05c31467193e9c992826bb965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e265ab036c4fbdfe6fdc2402d616624ff2ee7ac9bde0d08b0152d56b2918ff75`

```dockerfile
```

-	Layers:
	-	`sha256:288b84a02d99665ab82972d592bdcc65a91626dafc900450107e165c1962af08`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 2.5 MB (2547433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af66b5b02bad5157abf1fe2c4613777c2bad44b2d83074ec067dbeac3292467b`  
		Last Modified: Sat, 19 Dec 2026 02:14:35 GMT  
		Size: 13.6 KB (13582 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:latest` - linux; arm variant v7

```console
$ docker pull hitch@sha256:eadfd651438a7d58dacaaba8d104f588328128047bb22ac710517d645e425661
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27372482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0eac7749df9ba35c94101c1e7a3d89afa0e02f88519cbb2d64cb115dac063b`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:19:41 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:19:41 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:19:41 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:19:41 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:19:41 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:19:41 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:19:41 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:19:41 GMT
CMD []
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5e58af82e5ee22e51028d21fabc1532dc589820cfd8f829bf4911b1a8f227f1`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 3.4 MB (3406690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18a0180160cb26b1541245eed18f9cde339091cc1d1bf42d6fc4246cf430dcf`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:b2cd57b94a12657d9a8cfd5afb957288ac0e5bc651b77e55738c370c4f01eb71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2563335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:080bcbf1c21359114e74d5618edc7b2bf757f20c134e1f82848519602dc4b41b`

```dockerfile
```

-	Layers:
	-	`sha256:4b2a9a31af5c1ccc30ae1300bbaa3c4466331ddf92833b75197a1435bf1fe3fb`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 2.5 MB (2549665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:731f83f7e72cb216291e50ca29544075803f3dca668e70444dc4ad9e4eb72767`  
		Last Modified: Sat, 19 Dec 2026 02:19:47 GMT  
		Size: 13.7 KB (13670 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:latest` - linux; arm64 variant v8

```console
$ docker pull hitch@sha256:e45a200e1679be7617abead53eba94cae25f6094600f342d4a4f19a257ebb398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.0 MB (32042114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd73ed45b5c2067a333c2462be9bfaafe5e2dec82c340a09b5d3545a6444bfb6`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:15:48 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:15:48 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:15:48 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:15:48 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:15:48 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:48 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:15:48 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:15:48 GMT
CMD []
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e56cc05d2a77467ecaf72ac378e9a92415f5e1332b1172bfe404e2664ab7712`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 3.9 MB (3887554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fac3ea87306d62856227cbc97fa06261947381d330784ef56d387a96ca8bf79e`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 413.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:62e1dad88f099b7d8a7744e07be1b2e1db313b2acfe01f387a9018a3ee06b1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2561400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a95e7b312055ccf37087e0d6fb83a7f0782911b8c0a67db2b564e06396860a8`

```dockerfile
```

-	Layers:
	-	`sha256:8de50b8b2cc01ddf426e8f88dc98fc08fd81df738e6c32f4838c01c63f4a422a`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 2.5 MB (2547703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48e7c7c079309282fb2cd091571208160295e4ec39c8ebd7663e56bebd7d6828`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 13.7 KB (13697 bytes)  
		MIME: application/vnd.in-toto+json

### `hitch:latest` - linux; 386

```console
$ docker pull hitch@sha256:df70935d822bd38c1ec0aa794561caed17cc977b580f9a8c7e2156eb2f81ba5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33278327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2803fb1b5992c3ef1441de9c17fdb4cf02a3d14b014577fe85e1600405c3325`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SRCVER=1.8.0
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGVER=1
# Sat, 19 Dec 2026 02:14:42 GMT
ARG DISTVER=bullseye
# Sat, 19 Dec 2026 02:14:42 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Sat, 19 Dec 2026 02:14:42 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Sat, 19 Dec 2026 02:14:42 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
WORKDIR /etc/hitch
# Sat, 19 Dec 2026 02:14:42 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:42 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Sat, 19 Dec 2026 02:14:42 GMT
EXPOSE map[443/tcp:{}]
# Sat, 19 Dec 2026 02:14:42 GMT
CMD []
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac468767826e7ef8ee647f3b7616c6af2c89a1888eec3e14ad1ba9689d6c8f07`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 4.0 MB (4035366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea96bc0dca72c6105109d3ca461d6a9c989bef26bb9244ff7bc544662e363a17`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 412.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:2370b55eee09b7325a8233f80333b840946423786c5bd9364239948e43ec8353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2558058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6055b8ab7baaec9badc452e89eaaf5e82b75b63d46e234a43f3e74199d15ab79`

```dockerfile
```

-	Layers:
	-	`sha256:7567c562541a84e1c34accc0b9bfbde9656be9f7ad39ee283efbe85770befeec`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 2.5 MB (2544514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ab4fd7ba05f77bfdd5b8365827ecd432090a648d68efb00fa99db080fbebe26`  
		Last Modified: Sat, 19 Dec 2026 02:14:49 GMT  
		Size: 13.5 KB (13544 bytes)  
		MIME: application/vnd.in-toto+json
