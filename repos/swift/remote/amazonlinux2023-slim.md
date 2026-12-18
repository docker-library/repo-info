## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:12055801b4bc4a3f12bf8baec4191a2051c7593f78a59ad66e0222140e84d5fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:98ab5a2e6979b8d92a62c82667c2bfa0a6f7c06f2f975d9f817e7268bdbc4d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **324.3 MB (324327394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4630492055908bec146096228b6afff31573bc6f0b05f8860dc8e4cd6d058440`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:44 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 17 Dec 2026 22:14:44 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 17 Dec 2026 22:14:44 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 17 Dec 2026 22:14:44 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Thu, 17 Dec 2026 22:14:44 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Thu, 17 Dec 2026 22:14:44 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Thu, 17 Dec 2026 22:14:44 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:14:44 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:14:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Thu, 17 Dec 2026 22:15:20 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ba50c063c306eeea1db7557fa67aa7d27a3c182b6d655f7cd880c21d1d3262`  
		Last Modified: Thu, 17 Dec 2026 22:15:43 GMT  
		Size: 213.2 MB (213161434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:253af3a7819855ea967d0e7554c679119eefbb786f86209094951e25551e1afc`  
		Last Modified: Thu, 17 Dec 2026 22:15:40 GMT  
		Size: 56.5 MB (56517776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f9d7b00821d0ccfa8bf7e3641cf3abb4ff2cb4d0500a0bc0828a5828d15cb322
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a328850db13069836bfff77a020e0d3437c5a3f263e6b70471eca5af534affb6`

```dockerfile
```

-	Layers:
	-	`sha256:11d396c6652e11b023df832138def5329ff0b97a11014fe4d9ebdbaa2492241a`  
		Last Modified: Thu, 17 Dec 2026 22:15:38 GMT  
		Size: 7.8 MB (7785603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a541fa83fc7d1a941ae9fdd49bcf2d65aa2b8984f6993544696056507b0bc77`  
		Last Modified: Thu, 17 Dec 2026 22:15:38 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:81393c7045b28ac08ff6271f160d19c87346565bfe30dfb25f61b0b08384623c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **320.2 MB (320198416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8a5e7495d95396386c9e0e63e6e08219351fa0fc30fc95c965b09636c626a90`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:15:02 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 17 Dec 2026 22:15:02 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 17 Dec 2026 22:15:02 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 17 Dec 2026 22:15:02 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Thu, 17 Dec 2026 22:15:02 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Thu, 17 Dec 2026 22:15:02 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Thu, 17 Dec 2026 22:15:02 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:15:02 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:15:02 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Thu, 17 Dec 2026 22:15:46 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12a1b97dc30f5ef9d6f1b8748fa22e996fa46a6fe927dd0986d0eb081fa11138`  
		Last Modified: Thu, 17 Dec 2026 22:16:12 GMT  
		Size: 210.8 MB (210767735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4896bf71bc67920a9d352336e99a6b9e8b8fa9e5a523f6e725aca10c36fe761a`  
		Last Modified: Thu, 17 Dec 2026 22:16:09 GMT  
		Size: 55.9 MB (55919508 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:e5ae769e2ed803533b035e1b37981ae7bd53a1987a2c7bb326666193bfbbfb4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c1f8883ccc2365d777d51ed4706d30f6869d4da6cd7963700487d659837f276`

```dockerfile
```

-	Layers:
	-	`sha256:754ae5828e1c4b0e1144afe7039b7137eb340f38482c24064a4f97696f29177d`  
		Last Modified: Thu, 17 Dec 2026 22:16:08 GMT  
		Size: 7.8 MB (7785110 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:629211dab4cd8ce6b2c305a0cf8d6d40a689814ecbd16a50a847c1d8b7b3c321`  
		Last Modified: Thu, 17 Dec 2026 22:16:07 GMT  
		Size: 13.3 KB (13253 bytes)  
		MIME: application/vnd.in-toto+json
