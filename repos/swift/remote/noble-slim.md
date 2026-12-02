## `swift:noble-slim`

```console
$ docker pull swift@sha256:89834dbf6746338e3f5fcc243fcb3a05ab0f81d965cfa5aee28e5c95392433fe
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:noble-slim` - linux; amd64

```console
$ docker pull swift@sha256:6cdefc0b2e28b3a7a45b204735b11a5cb5f3012e260ec3153f498a287abd06b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **105.1 MB (105064226 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba9e6ac7c48fab3e21f9f53fb87f1a8a2049c910ba1c33f3eb4ede81c9c9b231`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:24:07 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 05:24:07 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 05:24:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:24:07 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 05:24:07 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 02 Dec 2026 05:24:07 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 05:24:07 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 05:24:07 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 05:24:07 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 05:24:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed0fdbda9e0955f146ae4e3dd82ad540cbb38c1452a36c30510f4305fc7d6224`  
		Last Modified: Wed, 02 Dec 2026 05:24:52 GMT  
		Size: 22.4 MB (22385385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14b48d953f2482b885208a381d0d7464235651df69fa30cc8fe89e36e5d21d27`  
		Last Modified: Wed, 02 Dec 2026 05:24:52 GMT  
		Size: 52.9 MB (52885020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f034340e3273a36d5a5efd42b454e5ea985ac07ff3c557de0df6c7eea58ad8b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2488961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6de53b74d92e7d518ffc09698049a51feaa5693acd6f5ae5767060311942b73`

```dockerfile
```

-	Layers:
	-	`sha256:4465053992d6cdc447ee82fc876705e9e15c7698f432f9f87f45affa22bffe77`  
		Last Modified: Wed, 02 Dec 2026 05:24:51 GMT  
		Size: 2.5 MB (2475003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fd7564d1b22eac29e71ba62e8d1d920f01ca4e44e1b117f7568e7cdc4f975394`  
		Last Modified: Wed, 02 Dec 2026 05:24:50 GMT  
		Size: 14.0 KB (13958 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:noble-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:2ca847c530550f9c33669e73494c017af71310de0690d6cee401f939019cc440
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.4 MB (103371410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70d1ec5889afd0c473107489ada764e705e72b835ecf360ebf2c4893a1c2609f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:39 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 05:23:39 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 05:23:39 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:39 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 05:23:39 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 02 Dec 2026 05:23:39 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 05:23:39 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 05:23:39 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 05:23:39 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 05:24:13 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcc208387e3864c074d46c5957972a034edd5324a1b5c754e2d6a667c303acad`  
		Last Modified: Wed, 02 Dec 2026 05:24:26 GMT  
		Size: 22.3 MB (22259626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28e552a3627e1c0921433ec848650e0d80215f699a4aee2b0f368bb97f433f1c`  
		Last Modified: Wed, 02 Dec 2026 05:24:27 GMT  
		Size: 52.1 MB (52147405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble-slim` - unknown; unknown

```console
$ docker pull swift@sha256:95473d0d09aba179cab3fd8c5f481a40c473a6b2b8cbbe6a349cbaebe7d568e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2490148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2450b7fbf423a3ec320fb759dd28d25477106b8184327f966117e1ece94f4dcf`

```dockerfile
```

-	Layers:
	-	`sha256:4dd25f326158da9ba4ffa78e9f1afa6f765cc761d5892d3dfdab73c5b8eaf6c9`  
		Last Modified: Wed, 02 Dec 2026 05:24:26 GMT  
		Size: 2.5 MB (2476083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f27d9f9b8f52829585424d8428e09a97e23410d302fe57817c0e9ce22b08e1a`  
		Last Modified: Wed, 02 Dec 2026 05:24:26 GMT  
		Size: 14.1 KB (14065 bytes)  
		MIME: application/vnd.in-toto+json
