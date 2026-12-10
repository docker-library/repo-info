## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:feea3dbcca2ffe2a1b2eb995d4a889315b0cdd70ad001127b42660ebd3bb7e9c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:291b51547f6a2d345edaddc97f4243c76c72d824f4d53a463738fa71e3ebdb28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **320.9 MB (320938929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c3eac7662c59998e92d92f5f50d339bb088b50f93a68bb5cb924f447fc110e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:05 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:05 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 09 Dec 2026 22:13:49 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ba06ff558b5e690a21187ec266098d1f6927f3692fd6bf07a0de477fe9d924`  
		Last Modified: Wed, 09 Dec 2026 22:14:15 GMT  
		Size: 209.8 MB (209817220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:044a8d59126a88bfb7e4283c21f7ff652ff0a781329792299e992a46e6539c28`  
		Last Modified: Wed, 09 Dec 2026 22:14:11 GMT  
		Size: 56.5 MB (56498165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:0716fbb5fca1717a4369c9e0684fbf41948ce76b4e60c4f5e196aa94e399c2eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7744348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68eeee0e09abba5d293022883b39d7a573b6e53176df162d25fee4be05a1d1c4`

```dockerfile
```

-	Layers:
	-	`sha256:88ce9f8eb6caf1a4c12a1a13fa2e9835a573fdf1bd20c2db099bd19f54f8fe4f`  
		Last Modified: Wed, 09 Dec 2026 22:14:09 GMT  
		Size: 7.7 MB (7731202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f85990772ff4a2511bac1b01973d5192ada6434f9bf809e2187a2eca2e46c3b4`  
		Last Modified: Wed, 09 Dec 2026 22:14:08 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:8d5d36ee73c40cbcff86d2ea3682ed5ff1c6aa31d294aaf4474ce0a0a3d23f74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **316.9 MB (316889972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95393f6ac6250a1d35531ea0a0ae3264646f3dbead25643ba88ebd468e7f8b73`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 09 Dec 2026 22:13:05 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:05 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:05 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 09 Dec 2026 22:13:49 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3231e03663ba612dfc7a019e8e2d9cd18f573a939670fd4b40b72a07e75a2c9e`  
		Last Modified: Wed, 09 Dec 2026 22:14:16 GMT  
		Size: 207.5 MB (207516043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd7754489d55ebd63d3fe38929299ca600c789173364dedafa3c124e46c2b395`  
		Last Modified: Wed, 09 Dec 2026 22:14:14 GMT  
		Size: 55.9 MB (55887642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:5d61ec85df8e7805dcd4344e1614ba2dd81d426bc32ea4d7c5dd0a49f2339640
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7743961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d593ede04775a54e43d92c5bb92dcef2118e7999a44d5c31cb6f89a195f039b`

```dockerfile
```

-	Layers:
	-	`sha256:9e893c3ae742f9e14df3002f01803087c7a9350b542d60e7f722a286d12df5f2`  
		Last Modified: Wed, 09 Dec 2026 22:14:11 GMT  
		Size: 7.7 MB (7730709 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a13f0e3258419a42dcfd264ff7a6803122c259c5c57d565c570a8b7e81562ac1`  
		Last Modified: Wed, 09 Dec 2026 22:14:11 GMT  
		Size: 13.3 KB (13252 bytes)  
		MIME: application/vnd.in-toto+json
