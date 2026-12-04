## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:97628aa28dab9f1dbe03b8f5ae7c78a0af05f71584b2217bc4f8ad0a34a773bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:09288e5fce6fdbd0b4d18e139121a8f432fee8af920450b478458de162e1691f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1595754666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56597fd703bd04584784f3defa601c202eeb23c1c75be2c5492e902c125699b3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:39 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 04 Dec 2026 03:12:39 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 04 Dec 2026 03:12:39 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Fri, 04 Dec 2026 03:12:49 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Fri, 04 Dec 2026 03:12:49 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 04 Dec 2026 03:12:49 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Fri, 04 Dec 2026 03:12:49 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 04 Dec 2026 03:12:49 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 04 Dec 2026 03:12:49 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:12:49 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:13:27 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 04 Dec 2026 03:13:27 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d07562d7691d8f3ec0e88eac3ed56e15ec92f3d3fd2d1216f90f440aa2594b6e`  
		Last Modified: Fri, 04 Dec 2026 03:16:15 GMT  
		Size: 326.0 MB (325998930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b6d1079d76230de3ec209080ddc88d22488de4e692f37df290123c24ee25151`  
		Last Modified: Fri, 04 Dec 2026 03:16:11 GMT  
		Size: 33.0 MB (33031426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a7adc310e8d0b05860bbfd1d7cd129f6b2f38c46ec7952ded9f920643e666ab`  
		Last Modified: Fri, 20 Nov 2026 20:12:08 GMT  
		Size: 1.2 GB (1182158303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:693832ec14fc20cfb82bab9f753fbd5ba236057cc40787b0fe79ef4fdbb776e8`  
		Last Modified: Fri, 04 Dec 2026 03:16:09 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:660d3cbf30c43cd4762c989cb31b7acb10b75ee583dce755d99a90cea85bb1fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15096412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:217237be573b7385712554a34794febc30e6059dc3fdffbf804cc2854761b03f`

```dockerfile
```

-	Layers:
	-	`sha256:6310fef75332cf270540444aeee76fe0a0b5f68e71e797e134154303df7a15c9`  
		Last Modified: Fri, 04 Dec 2026 03:16:10 GMT  
		Size: 15.1 MB (15080169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0523477b85c170d370233f4c0c614a061e196ed157a72cdabf2f1dad8a1dd2c6`  
		Last Modified: Fri, 04 Dec 2026 03:16:09 GMT  
		Size: 16.2 KB (16243 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:bb63751cef0ab94e30f570f989bfd79e20866e4489470e381141b959a5bfcea3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1578020350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:238f993a5b6c2efd18792c08004e7682d2a580b7f0d914688408a8642f4f786f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:40 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 04 Dec 2026 03:12:40 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 04 Dec 2026 03:12:40 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Fri, 04 Dec 2026 03:12:51 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Fri, 04 Dec 2026 03:12:51 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 04 Dec 2026 03:12:51 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Fri, 04 Dec 2026 03:12:51 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 04 Dec 2026 03:12:51 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 04 Dec 2026 03:12:51 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:12:51 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:13:29 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 04 Dec 2026 03:13:30 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e5f6e68e27bbb468a520ce1c08299348ddebdac9497e7a0b40f0d5f5cca7025`  
		Last Modified: Fri, 04 Dec 2026 03:16:05 GMT  
		Size: 316.8 MB (316826993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ca57bf998916a4baeb05dce1ab6064f7abfe8142f0df0b7054ca8a92f81053a`  
		Last Modified: Fri, 04 Dec 2026 03:16:01 GMT  
		Size: 32.7 MB (32680657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81b7135af895ac8618859395e975ea578aff808a0fdd4005126e3f42c7f964d`  
		Last Modified: Fri, 20 Nov 2026 20:07:51 GMT  
		Size: 1.2 GB (1175063159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688fafcdd86fbe65a2f78eb47f2ebf732c3e6e6b7effb25363d07668110a2551`  
		Last Modified: Fri, 04 Dec 2026 03:15:59 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:5672b1fd852828f0481756a29e3f64b70e234d9b75a5a460fbece0b8a0530646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.0 MB (14966601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6569d6870e8da7abd10987d8c1de442788f2d709b2b67caef3be77cbfee0c698`

```dockerfile
```

-	Layers:
	-	`sha256:c3a2a5deb253aecc094ef45b0924d294e065f644ca712fd93c7c71517fbc63ba`  
		Last Modified: Fri, 04 Dec 2026 03:16:00 GMT  
		Size: 15.0 MB (14950222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d94ee1bebcbc8e53121ae987afae62aea4c4944c822446cf97a73dc5fd08963`  
		Last Modified: Fri, 04 Dec 2026 03:15:59 GMT  
		Size: 16.4 KB (16379 bytes)  
		MIME: application/vnd.in-toto+json
