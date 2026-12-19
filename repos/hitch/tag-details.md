<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `hitch`

-	[`hitch:1`](#hitch1)
-	[`hitch:1.8`](#hitch18)
-	[`hitch:1.8.0`](#hitch180)
-	[`hitch:1.8.0-1`](#hitch180-1)
-	[`hitch:latest`](#hitchlatest)

## `hitch:1`

```console
$ docker pull hitch@sha256:54cae7d9cb4556d55703d799e676f7ee63cb71f863d0fb25a93cde37f46a7ce9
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
$ docker pull hitch@sha256:918b595271645024030c53b4ece8c26b253ffb8efca88f76d42d2e291867948c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27368343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1603c7511e43798cbbe07906f41fbc22e076e55544ad9d46a2e2182a39dbe8`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:19:45 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:19:45 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:19:46 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:19:46 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:19:46 GMT
CMD []
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e689a98f168a29e30e1b95bb78dacb54deff0ee50a973ed6453f40355c3c6e9`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 3.4 MB (3406567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a264abccbc59e6128ed757ed8eee8b84499509aafd6b39ebc5f334c827d1e561`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 414.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:199edbeba67e6de12c2591ff7e5b0651669bc41d395dae5518937975a553daf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3621b19c4d0a0ea4bee1616310482f2c8a8c8ffe309997deddfe1b139512110c`

```dockerfile
```

-	Layers:
	-	`sha256:8a19e39d6288dc3f0806dbea23fffc74136021eb4233d303c3faef31083a2467`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 2.5 MB (2537603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cb1957832dfe60bcd6ae1fc230e80d1cee2346e8c19b36f4e99bf8721001d0f`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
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
$ docker pull hitch@sha256:2a7bc4fa532a34511f217d8a673cbc28153b7f2f5a451b04214026cf59da2f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33274957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2d23a8d76119c849c7708838d45de03964166c86cbc203cdd13ab84543b0025`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:15:25 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:15:25 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:15:25 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:15:25 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:15:25 GMT
CMD []
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684fc7c4779a077bd64cb7709388c92a71b8f3bebb4effedfad92fe24beaddd6`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 4.0 MB (4035302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c225f11a4641092fd5c13807abde071f50c3714358fc94df8731b58cac5e637`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 411.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1` - unknown; unknown

```console
$ docker pull hitch@sha256:c66231b46f05ad246e36228422c152a71245dad03d1f0e9bd24262802d6a80d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63f79c0b99efec1f657516c42290ee91fe3f8599dc27ec8ac8a9306a8b475f8d`

```dockerfile
```

-	Layers:
	-	`sha256:434e882f22aa307a8f967cad40db29ee9431ed2f7faef92b9ab22db967e92d52`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 2.5 MB (2532547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14d4416cf64473df173a4b049f68e92496f05798b8281a630bfd3cc8e11181ab`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 13.5 KB (13545 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8`

```console
$ docker pull hitch@sha256:54cae7d9cb4556d55703d799e676f7ee63cb71f863d0fb25a93cde37f46a7ce9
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
$ docker pull hitch@sha256:918b595271645024030c53b4ece8c26b253ffb8efca88f76d42d2e291867948c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27368343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1603c7511e43798cbbe07906f41fbc22e076e55544ad9d46a2e2182a39dbe8`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:19:45 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:19:45 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:19:46 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:19:46 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:19:46 GMT
CMD []
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e689a98f168a29e30e1b95bb78dacb54deff0ee50a973ed6453f40355c3c6e9`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 3.4 MB (3406567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a264abccbc59e6128ed757ed8eee8b84499509aafd6b39ebc5f334c827d1e561`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 414.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:199edbeba67e6de12c2591ff7e5b0651669bc41d395dae5518937975a553daf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3621b19c4d0a0ea4bee1616310482f2c8a8c8ffe309997deddfe1b139512110c`

```dockerfile
```

-	Layers:
	-	`sha256:8a19e39d6288dc3f0806dbea23fffc74136021eb4233d303c3faef31083a2467`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 2.5 MB (2537603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cb1957832dfe60bcd6ae1fc230e80d1cee2346e8c19b36f4e99bf8721001d0f`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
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
$ docker pull hitch@sha256:2a7bc4fa532a34511f217d8a673cbc28153b7f2f5a451b04214026cf59da2f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33274957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2d23a8d76119c849c7708838d45de03964166c86cbc203cdd13ab84543b0025`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:15:25 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:15:25 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:15:25 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:15:25 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:15:25 GMT
CMD []
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684fc7c4779a077bd64cb7709388c92a71b8f3bebb4effedfad92fe24beaddd6`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 4.0 MB (4035302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c225f11a4641092fd5c13807abde071f50c3714358fc94df8731b58cac5e637`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 411.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8` - unknown; unknown

```console
$ docker pull hitch@sha256:c66231b46f05ad246e36228422c152a71245dad03d1f0e9bd24262802d6a80d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63f79c0b99efec1f657516c42290ee91fe3f8599dc27ec8ac8a9306a8b475f8d`

```dockerfile
```

-	Layers:
	-	`sha256:434e882f22aa307a8f967cad40db29ee9431ed2f7faef92b9ab22db967e92d52`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 2.5 MB (2532547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14d4416cf64473df173a4b049f68e92496f05798b8281a630bfd3cc8e11181ab`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 13.5 KB (13545 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8.0`

```console
$ docker pull hitch@sha256:54cae7d9cb4556d55703d799e676f7ee63cb71f863d0fb25a93cde37f46a7ce9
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
$ docker pull hitch@sha256:918b595271645024030c53b4ece8c26b253ffb8efca88f76d42d2e291867948c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27368343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1603c7511e43798cbbe07906f41fbc22e076e55544ad9d46a2e2182a39dbe8`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:19:45 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:19:45 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:19:46 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:19:46 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:19:46 GMT
CMD []
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e689a98f168a29e30e1b95bb78dacb54deff0ee50a973ed6453f40355c3c6e9`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 3.4 MB (3406567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a264abccbc59e6128ed757ed8eee8b84499509aafd6b39ebc5f334c827d1e561`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 414.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:199edbeba67e6de12c2591ff7e5b0651669bc41d395dae5518937975a553daf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3621b19c4d0a0ea4bee1616310482f2c8a8c8ffe309997deddfe1b139512110c`

```dockerfile
```

-	Layers:
	-	`sha256:8a19e39d6288dc3f0806dbea23fffc74136021eb4233d303c3faef31083a2467`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 2.5 MB (2537603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cb1957832dfe60bcd6ae1fc230e80d1cee2346e8c19b36f4e99bf8721001d0f`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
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
$ docker pull hitch@sha256:2a7bc4fa532a34511f217d8a673cbc28153b7f2f5a451b04214026cf59da2f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33274957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2d23a8d76119c849c7708838d45de03964166c86cbc203cdd13ab84543b0025`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:15:25 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:15:25 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:15:25 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:15:25 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:15:25 GMT
CMD []
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684fc7c4779a077bd64cb7709388c92a71b8f3bebb4effedfad92fe24beaddd6`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 4.0 MB (4035302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c225f11a4641092fd5c13807abde071f50c3714358fc94df8731b58cac5e637`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 411.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0` - unknown; unknown

```console
$ docker pull hitch@sha256:c66231b46f05ad246e36228422c152a71245dad03d1f0e9bd24262802d6a80d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63f79c0b99efec1f657516c42290ee91fe3f8599dc27ec8ac8a9306a8b475f8d`

```dockerfile
```

-	Layers:
	-	`sha256:434e882f22aa307a8f967cad40db29ee9431ed2f7faef92b9ab22db967e92d52`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 2.5 MB (2532547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14d4416cf64473df173a4b049f68e92496f05798b8281a630bfd3cc8e11181ab`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 13.5 KB (13545 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:1.8.0-1`

```console
$ docker pull hitch@sha256:54cae7d9cb4556d55703d799e676f7ee63cb71f863d0fb25a93cde37f46a7ce9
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
$ docker pull hitch@sha256:918b595271645024030c53b4ece8c26b253ffb8efca88f76d42d2e291867948c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27368343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1603c7511e43798cbbe07906f41fbc22e076e55544ad9d46a2e2182a39dbe8`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:19:45 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:19:45 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:19:46 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:19:46 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:19:46 GMT
CMD []
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e689a98f168a29e30e1b95bb78dacb54deff0ee50a973ed6453f40355c3c6e9`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 3.4 MB (3406567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a264abccbc59e6128ed757ed8eee8b84499509aafd6b39ebc5f334c827d1e561`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 414.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:199edbeba67e6de12c2591ff7e5b0651669bc41d395dae5518937975a553daf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3621b19c4d0a0ea4bee1616310482f2c8a8c8ffe309997deddfe1b139512110c`

```dockerfile
```

-	Layers:
	-	`sha256:8a19e39d6288dc3f0806dbea23fffc74136021eb4233d303c3faef31083a2467`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 2.5 MB (2537603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cb1957832dfe60bcd6ae1fc230e80d1cee2346e8c19b36f4e99bf8721001d0f`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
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
$ docker pull hitch@sha256:2a7bc4fa532a34511f217d8a673cbc28153b7f2f5a451b04214026cf59da2f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33274957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2d23a8d76119c849c7708838d45de03964166c86cbc203cdd13ab84543b0025`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:15:25 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:15:25 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:15:25 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:15:25 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:15:25 GMT
CMD []
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684fc7c4779a077bd64cb7709388c92a71b8f3bebb4effedfad92fe24beaddd6`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 4.0 MB (4035302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c225f11a4641092fd5c13807abde071f50c3714358fc94df8731b58cac5e637`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 411.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:1.8.0-1` - unknown; unknown

```console
$ docker pull hitch@sha256:c66231b46f05ad246e36228422c152a71245dad03d1f0e9bd24262802d6a80d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63f79c0b99efec1f657516c42290ee91fe3f8599dc27ec8ac8a9306a8b475f8d`

```dockerfile
```

-	Layers:
	-	`sha256:434e882f22aa307a8f967cad40db29ee9431ed2f7faef92b9ab22db967e92d52`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 2.5 MB (2532547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14d4416cf64473df173a4b049f68e92496f05798b8281a630bfd3cc8e11181ab`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 13.5 KB (13545 bytes)  
		MIME: application/vnd.in-toto+json

## `hitch:latest`

```console
$ docker pull hitch@sha256:54cae7d9cb4556d55703d799e676f7ee63cb71f863d0fb25a93cde37f46a7ce9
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
$ docker pull hitch@sha256:918b595271645024030c53b4ece8c26b253ffb8efca88f76d42d2e291867948c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 MB (27368343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf1603c7511e43798cbbe07906f41fbc22e076e55544ad9d46a2e2182a39dbe8`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:19:45 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:19:45 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:19:45 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:19:45 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:19:46 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:19:46 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:19:46 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:19:46 GMT
CMD []
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e689a98f168a29e30e1b95bb78dacb54deff0ee50a973ed6453f40355c3c6e9`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 3.4 MB (3406567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a264abccbc59e6128ed757ed8eee8b84499509aafd6b39ebc5f334c827d1e561`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 414.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:199edbeba67e6de12c2591ff7e5b0651669bc41d395dae5518937975a553daf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2551273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3621b19c4d0a0ea4bee1616310482f2c8a8c8ffe309997deddfe1b139512110c`

```dockerfile
```

-	Layers:
	-	`sha256:8a19e39d6288dc3f0806dbea23fffc74136021eb4233d303c3faef31083a2467`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
		Size: 2.5 MB (2537603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cb1957832dfe60bcd6ae1fc230e80d1cee2346e8c19b36f4e99bf8721001d0f`  
		Last Modified: Tue, 24 Nov 2026 04:19:52 GMT  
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
$ docker pull hitch@sha256:2a7bc4fa532a34511f217d8a673cbc28153b7f2f5a451b04214026cf59da2f6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.3 MB (33274957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2d23a8d76119c849c7708838d45de03964166c86cbc203cdd13ab84543b0025`
-	Entrypoint: `["docker-hitch-entrypoint"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SRCVER=1.8.0
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGVER=1
# Tue, 24 Nov 2026 04:15:25 GMT
ARG DISTVER=bullseye
# Tue, 24 Nov 2026 04:15:25 GMT
ARG PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794
# Tue, 24 Nov 2026 04:15:25 GMT
ARG SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
# Tue, 24 Nov 2026 04:15:25 GMT
# ARGS: SRCVER=1.8.0 PKGVER=1 DISTVER=bullseye PKGCOMMIT=f12ab7958bc4885f3f00311cbca5103d9e6ba794 SHASUM=62b3554d668c9d17382415db10898bf661ee76343e4ee364f904457efda6cb1eeee7cb81d7a3897734024812b64b1c0e2dc305605706d81a0c1f6030508bf7e2
RUN set -ex;     BASE_PKGS="apt-utils curl dirmngr dpkg-dev debhelper devscripts equivs fakeroot git gnupg pkg-config";     export DEBIAN_FRONTEND=noninteractive;     export DEBCONF_NONINTERACTIVE_SEEN=true;     tmpdir="$(mktemp -d)";     cd "$tmpdir";     apt-get update;     apt-get install -y --no-install-recommends $BASE_PKGS;     git clone https://github.com/varnish/pkg-hitch.git;     cd pkg-hitch;     git checkout ${PKGCOMMIT};     rm -rf .git;     curl -Lf https://hitch-tls.org/source/hitch-${SRCVER}.tar.gz -o $tmpdir/orig.tgz;     echo "${SHASUM}  $tmpdir/orig.tgz" | sha512sum -c -;     tar xavf $tmpdir/orig.tgz --strip 1;     sed -i         -e "s/@SRCVER@/${SRCVER}/g"         -e "s/@PKGVER@/${PKGVER:-1}/g"         -e "s/@DISTVER@/$DISTVER/g" debian/changelog;     mk-build-deps --install --tool="apt-get -o Debug::pkgProblemResolver=yes --yes" debian/control;     sed -i '' debian/hitch*;     dpkg-buildpackage -us -uc -j"$(nproc)";     apt-get -y purge --auto-remove hitch-build-deps $BASE_PKGS;     apt-get -y --no-install-recommends install ../*.deb;     sed -i 's/daemon = on/daemon = off/' /etc/hitch/hitch.conf;     rm -rf /var/lib/apt/lists/* "$tmpdir" # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
WORKDIR /etc/hitch
# Tue, 24 Nov 2026 04:15:25 GMT
COPY docker-hitch-entrypoint /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 04:15:25 GMT
ENTRYPOINT ["docker-hitch-entrypoint"]
# Tue, 24 Nov 2026 04:15:25 GMT
EXPOSE map[443/tcp:{}]
# Tue, 24 Nov 2026 04:15:25 GMT
CMD []
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:684fc7c4779a077bd64cb7709388c92a71b8f3bebb4effedfad92fe24beaddd6`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 4.0 MB (4035302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c225f11a4641092fd5c13807abde071f50c3714358fc94df8731b58cac5e637`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 411.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hitch:latest` - unknown; unknown

```console
$ docker pull hitch@sha256:c66231b46f05ad246e36228422c152a71245dad03d1f0e9bd24262802d6a80d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2546092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63f79c0b99efec1f657516c42290ee91fe3f8599dc27ec8ac8a9306a8b475f8d`

```dockerfile
```

-	Layers:
	-	`sha256:434e882f22aa307a8f967cad40db29ee9431ed2f7faef92b9ab22db967e92d52`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 2.5 MB (2532547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14d4416cf64473df173a4b049f68e92496f05798b8281a630bfd3cc8e11181ab`  
		Last Modified: Tue, 24 Nov 2026 04:15:32 GMT  
		Size: 13.5 KB (13545 bytes)  
		MIME: application/vnd.in-toto+json
