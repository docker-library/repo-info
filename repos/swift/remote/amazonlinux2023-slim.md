## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:b02a7e8e73187cc48db8a37cc01f586d22b936f3bc99805e1cdb2af77818ae62
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:997087dd104505e88f796398fc579714414c5c26728917e837bcb1e5a33a9b40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.6 MB (322588565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1afd170de839afb969da99b2aef8a8a66ac37a25d6b038f52091c1fa7fe3a67c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:58 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 12 Dec 2026 00:11:58 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 12 Dec 2026 00:11:58 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 12 Dec 2026 00:11:58 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 12 Dec 2026 00:11:58 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Sat, 12 Dec 2026 00:11:58 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Sat, 12 Dec 2026 00:11:58 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:11:58 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:11:58 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 12 Dec 2026 00:12:36 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bca4a4ff0e52dd309e219699ccc7e839df2b906dc3a34234487095f7219c74c`  
		Last Modified: Sat, 12 Dec 2026 00:13:02 GMT  
		Size: 211.5 MB (211470419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05bdc0ee7ce575aaf5fb6b1a61f688abb4f8075292e2a814520ac1a711c985f7`  
		Last Modified: Sat, 12 Dec 2026 00:12:59 GMT  
		Size: 56.5 MB (56494255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:8e16b14892704d424c58f6ce5c9dcc4d37c588164fb3bb424af1aa78531576d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7744348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9dd3b4eff24d8500736483b8f5e81475caf4c0f5fcf5921438f3011b8c96c5a`

```dockerfile
```

-	Layers:
	-	`sha256:d36140c5743b4555d57376b9a42d9f0292625246ab9e8c54e2dd75a1043e3ac9`  
		Last Modified: Sat, 12 Dec 2026 00:12:57 GMT  
		Size: 7.7 MB (7731202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d9aa1035c32cdb75b000a3c83e60783447fcb54d8111c2da58e5a91b5803f82`  
		Last Modified: Sat, 12 Dec 2026 00:12:57 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:f79b5b6b03c00f3c35f27cc61912ac178fcfd0392e93fcc398a47482ef096916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318590599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d13b58fb75fd9c2b5776b10ec62a4c97bc758f1e81c1fc293f0566888a60f63e`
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
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 12 Dec 2026 00:12:57 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 12 Dec 2026 00:12:57 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Sat, 12 Dec 2026 00:12:57 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Sat, 12 Dec 2026 00:12:57 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:12:57 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 12 Dec 2026 00:12:57 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 12 Dec 2026 00:13:40 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df94140dfc051baa5a2af9318cba3436d73278e45df3dcf26d2365df89cc97a6`  
		Last Modified: Sat, 12 Dec 2026 00:14:07 GMT  
		Size: 209.2 MB (209214474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7564e04e90a26c450381ad4598585c9cc4d1d063b20241332183fdb3dd5da84a`  
		Last Modified: Sat, 12 Dec 2026 00:14:04 GMT  
		Size: 55.9 MB (55888331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:25b031adb717fa68e57d070e2bdd4821993c680a37dfd8a51fd7ef39cc5a016e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7743962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744c30d23fb93cd4067f45220237b4a719239853b354c780a286de9eb9474cb9`

```dockerfile
```

-	Layers:
	-	`sha256:9eb9c1c568268bb54a44bf0dd6cb9578bd20be8eb2827a51c2ceb0fd1b8ef536`  
		Last Modified: Sat, 12 Dec 2026 00:14:02 GMT  
		Size: 7.7 MB (7730709 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2daae92dc79641d2c6999f1da77471d48f054c98a2004b0da9584b9ab99440e1`  
		Last Modified: Sat, 12 Dec 2026 00:14:01 GMT  
		Size: 13.3 KB (13253 bytes)  
		MIME: application/vnd.in-toto+json
