## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:a3d38512be9ecec974f61770459551c181f7025f0fbfb1da8d70fabb4aeacaf3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:0aeef26505b8ba687e97e68276b3969cb425cc71ccc4f6ac84c049fe025ed356
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1601440252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a8ed4c2ec6601a0394976bf0d990978badb16666f12b5cd3a8d7dcdff720f74`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:53 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 12 Dec 2026 00:11:53 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 12 Dec 2026 00:11:53 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Sat, 12 Dec 2026 00:12:01 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 12 Dec 2026 00:12:01 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 12 Dec 2026 00:12:01 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 12 Dec 2026 00:12:01 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Sat, 12 Dec 2026 00:12:01 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Sat, 12 Dec 2026 00:12:01 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:12:01 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:12:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Sat, 12 Dec 2026 00:12:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e465c981097fb242b660e342912b5c4358a411072c719e1427f49f21c330f42`  
		Last Modified: Sat, 12 Dec 2026 00:15:50 GMT  
		Size: 331.6 MB (331613475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65b56fe50fcd7e01f956dfd26204771a89ac1ae70845658afcefc504f60690ab`  
		Last Modified: Sat, 12 Dec 2026 00:15:12 GMT  
		Size: 33.0 MB (33044409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a7adc310e8d0b05860bbfd1d7cd129f6b2f38c46ec7952ded9f920643e666ab`  
		Last Modified: Fri, 20 Nov 2026 20:12:08 GMT  
		Size: 1.2 GB (1182158303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdc4c4f170649d9b9338d03386d9519f3b1f94e8e071ca56935309edcb5ad2fb`  
		Last Modified: Sat, 12 Dec 2026 00:15:10 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:fdec8eb0f94cf8a0e2bc04e97a1962e3a9961d0191ace9daa75dd12c6b9bdb4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15096501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:692dfa8034683cb0d49442cf5777860da97dc5b5a3f5249ac94786e5c6fc3097`

```dockerfile
```

-	Layers:
	-	`sha256:3117b0d7705e359121ce61bcad2b263c87bf819c90776cb4697f9889a5769b1c`  
		Last Modified: Sat, 12 Dec 2026 00:15:11 GMT  
		Size: 15.1 MB (15080259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21190379bdc02998e55c76d15245783f759a3a1d6c24839bab2c5291f073a618`  
		Last Modified: Sat, 12 Dec 2026 00:15:10 GMT  
		Size: 16.2 KB (16242 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:99fcb6bb96be2693cb90f97fbf0cd31ea5111e07ca18cf0c4aea65ec475f21ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1583422876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f2e7ae6f714fa526720998932b0dee82d68c728c35c7bc8d73c60cdc1c7b185`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:57 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 12 Dec 2026 00:12:57 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 12 Dec 2026 00:12:57 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Sat, 12 Dec 2026 00:13:09 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 12 Dec 2026 00:13:09 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 12 Dec 2026 00:13:09 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 12 Dec 2026 00:13:09 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Sat, 12 Dec 2026 00:13:09 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Sat, 12 Dec 2026 00:13:09 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:13:09 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:13:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Sat, 12 Dec 2026 00:13:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a214ebcfc72098d8103e03a9548f190091012252462c913c0f734825c9e17ef5`  
		Last Modified: Sat, 12 Dec 2026 00:16:25 GMT  
		Size: 322.2 MB (322197846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e4af4cd67964182229df5d803e2084dd0b5e240e9a4af8a292a5e8444c90f60`  
		Last Modified: Sat, 12 Dec 2026 00:16:20 GMT  
		Size: 32.7 MB (32673903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81b7135af895ac8618859395e975ea578aff808a0fdd4005126e3f42c7f964d`  
		Last Modified: Fri, 20 Nov 2026 20:07:51 GMT  
		Size: 1.2 GB (1175063159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aedf228e6de87cd98a4eb4e416e8eda261e930b1c988744c8f138d33425989e5`  
		Last Modified: Sat, 12 Dec 2026 00:16:18 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:a2a99fd96e9068309a3c363b526f61480033af38afe375fa37126d65615fda13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.0 MB (14966692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7170bf3726d76d100f60fc0bc2fe404cfb3a9b4105e7e0e5d4bb2579c6f80b3`

```dockerfile
```

-	Layers:
	-	`sha256:f56a53aaf6d0c3b59c76909dbd2982027b847786b3a4775cbe0c14265a596e04`  
		Last Modified: Sat, 12 Dec 2026 00:16:19 GMT  
		Size: 15.0 MB (14950312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33818774a4470dd7bcfe7a855d05740ec9fb64ddb34a050a92921ccd5f703862`  
		Last Modified: Sat, 12 Dec 2026 00:16:18 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
