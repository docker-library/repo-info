## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:6ee9db665fd8fde9a746eed6655081c280fbc7d18259a81590f402db28add980
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:2a987e02a5af8e958147327b9e9991af307bbac1cb3a4747f5096ea0d43db2cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.6 MB (322613509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abeea699e82dc93e5267d3ed813a9b07b7b0502038afdb0cd3683d9c2b619635`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:56:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:56:05 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:56:05 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:56:05 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 16 Dec 2026 03:56:05 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:56:05 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:56:05 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:56:05 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:56:05 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 16 Dec 2026 03:56:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e01bfdb307a879b6b44ad8d044475c896fe945656590fcf095c53ca4e1c4b17`  
		Last Modified: Wed, 16 Dec 2026 03:57:10 GMT  
		Size: 211.5 MB (211470596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7022ec3f2a9a697043dd9c92c1b8ee2d98a2c85f4375da8787a56077a9c96340`  
		Last Modified: Wed, 16 Dec 2026 03:57:07 GMT  
		Size: 56.5 MB (56519022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:cc7c956ef2611129d3e18cbee72fdfa3313d5ab402d1e490cc62711b54f0f389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:384c9d8c40d8ff40786164742061894fcda88fdb609c0fc769fa8c101b0939f0`

```dockerfile
```

-	Layers:
	-	`sha256:e3cc5239b55ec43a081f06a6d40fca270cbf83f536897c9b1c3eb94e2f740f04`  
		Last Modified: Wed, 16 Dec 2026 03:57:05 GMT  
		Size: 7.8 MB (7785601 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09f3422694e1885b594ff60f575226481910a57f8fddcbd3ee466b62b72d00a5`  
		Last Modified: Wed, 16 Dec 2026 03:57:05 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:c404b643d8a1ddcbcc2d611fd05c05ee7dcae982b52af6b7d986ee5b45f12968
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318620989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58fd7196d29722a192b33369bd42a5d993bec59be4790296c29c626014e2496f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:26:31 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 04:26:31 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 04:26:31 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 04:26:31 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 16 Dec 2026 04:26:31 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 04:26:31 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 04:26:31 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 04:26:31 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 04:26:31 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 16 Dec 2026 04:27:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d7bcb131c8c2603cb3cd1434f819259a3458194f45eb9028835f42ffa384f04`  
		Last Modified: Wed, 16 Dec 2026 04:27:39 GMT  
		Size: 209.2 MB (209213993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0025df08dc66a5505cb16a4ee9381ccd684bfbb330a64997eb3f17c8d7060792`  
		Last Modified: Wed, 16 Dec 2026 04:27:36 GMT  
		Size: 55.9 MB (55919202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:0add422d003bab179888e0442061eb3deda6dc906191defc74b3fb8cec5ab574
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0dced68df3c51852f3c880753b723b0e73b4076bce0395c58a85cfb7f1b27d7`

```dockerfile
```

-	Layers:
	-	`sha256:e43dd426f69ad063e1756050893d524bfa40f284a8cda8ddbdfe3483d0994aee`  
		Last Modified: Wed, 16 Dec 2026 04:27:34 GMT  
		Size: 7.8 MB (7785108 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25ce4fca316897b342560007954bfac323c75ae90f9989a40acbc792469ed2f3`  
		Last Modified: Wed, 16 Dec 2026 04:27:34 GMT  
		Size: 13.3 KB (13253 bytes)  
		MIME: application/vnd.in-toto+json
