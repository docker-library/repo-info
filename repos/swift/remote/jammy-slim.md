## `swift:jammy-slim`

```console
$ docker pull swift@sha256:191da390f36be3a53fb946a8eb8b655e1a451d86227b0ca91ec7c4b20b8d3c15
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:jammy-slim` - linux; amd64

```console
$ docker pull swift@sha256:f3f0d6931416442c077dd4af1452d2267ce57d36d5db4e73f12162fe97b4858b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.9 MB (101909393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49cdf967a77b8119370911656084767a6f31a129e18a8cbdb9ac4226de80f061`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:03:31 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:03:31 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:03:31 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:03:31 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:03:31 GMT
ARG SWIFT_PLATFORM=ubuntu22.04
# Wed, 16 Dec 2026 03:03:31 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:03:31 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:03:31 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:03:31 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:04:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26b4370d7815325ec91c898b6df996d6d4702a9b7e9a05b3fe29c86fd9b01ac7`  
		Last Modified: Wed, 16 Dec 2026 03:04:21 GMT  
		Size: 19.2 MB (19166411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbb9655162ff428e7928ddbc3d13c02b9c879ff41607f9740a58750e547d008d`  
		Last Modified: Wed, 16 Dec 2026 03:04:22 GMT  
		Size: 52.9 MB (52865774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:jammy-slim` - unknown; unknown

```console
$ docker pull swift@sha256:56ea78b5b5d236cb652dea3faff685768a2ab7edb051a82d0726aa11e396d7ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3063893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f95e66621073f4e0a91533c1c6e7ca3606f29a953d7785289138282603216a41`

```dockerfile
```

-	Layers:
	-	`sha256:c17a5d5c7d9a9c14735966144a640820246bd92f71d093665b79ef5d8560d66c`  
		Last Modified: Wed, 16 Dec 2026 03:04:20 GMT  
		Size: 3.0 MB (3049937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a02bcae307f82854ded8c59d70d2163b0d19e73c5b9b6a45ba9ca95531e2dad`  
		Last Modified: Wed, 16 Dec 2026 03:04:20 GMT  
		Size: 14.0 KB (13956 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:jammy-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:7a78605a7a5100d8e12344ef206ace461c939dab05b49591d65e06105de9192c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.0 MB (98992969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a7d80fbefaeeea74e33cd12af74231c7aeb651ca833ef15c99d603092f2eab0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:16:29 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:16:29 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:16:29 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:16:29 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:16:29 GMT
ARG SWIFT_PLATFORM=ubuntu22.04
# Wed, 16 Dec 2026 03:16:29 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:16:29 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:16:29 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:16:29 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:17:10 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b943ec7037b0dab31f676d83ab9fd6bc68828725aafaeaec9addeb98fddd749`  
		Last Modified: Wed, 16 Dec 2026 03:17:24 GMT  
		Size: 19.1 MB (19054593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60a1ca15499659109a91f034f402b165a11cee9a0de3f2406f3436e7bc8cc33b`  
		Last Modified: Wed, 16 Dec 2026 03:17:25 GMT  
		Size: 52.1 MB (52128009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:jammy-slim` - unknown; unknown

```console
$ docker pull swift@sha256:40ca540de10b59bf0179bd89e1b79d05ca22652fe7e75ad8ca31a4d38d7bbec7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3064287 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68d88fb642bee511be6aef81fb8ad25d0b1f7bd3fc53dab1374a6542233f126e`

```dockerfile
```

-	Layers:
	-	`sha256:7852668d10febba968f2b7f6aa9b6b6de59ee3ee3e0487e7626b4a70082bcca8`  
		Last Modified: Wed, 16 Dec 2026 03:17:23 GMT  
		Size: 3.1 MB (3050224 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76b02fdca65c722777840de26d4166f20b20a7c26c88e65c427f6f987fe4ce2f`  
		Last Modified: Wed, 16 Dec 2026 03:17:23 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json
