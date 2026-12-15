## `swift:trixie-slim`

```console
$ docker pull swift@sha256:acd69c98e32257c1894fdf020c6aba3d259509129da1b0483cbdd7a52b37d0c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:trixie-slim` - linux; amd64

```console
$ docker pull swift@sha256:dc75c272baff0e0c272c4c378f62169fb64e96deba74164be01e4ce21f7d9f77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.2 MB (122212813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10dc7798353a0df97856f16e1b111997cc6858db3a2dcadd6e9d3b84650e3e4f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:09:02 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:09:02 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:09:02 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:09:02 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:09:02 GMT
ARG SWIFT_PLATFORM=debian13
# Tue, 15 Dec 2026 19:09:02 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:09:02 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:09:02 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:02 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:34 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f381ef8a24e5addde7a11276c2a8fc9f91134e3dc50bac4cafeadce95fe713e6`  
		Last Modified: Tue, 15 Dec 2026 19:09:48 GMT  
		Size: 13.5 MB (13499854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79484a943e69b0f00215ab86ba2a6d4b171489610cc0d2dc21308b037aef52c2`  
		Last Modified: Tue, 15 Dec 2026 19:09:49 GMT  
		Size: 59.3 MB (59303671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie-slim` - unknown; unknown

```console
$ docker pull swift@sha256:d2ea2f0378c020257d0ec6ede92f8fff3ab78b26085ecf921dbc87b696cb274e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4387956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a641c79ee486192428e3dc7fd2d1090b4e53f6e2502db6c24f2d3a235cc2ec8`

```dockerfile
```

-	Layers:
	-	`sha256:18246aac2a1cd48dfdc00c277e9c28ada23af625b571a5010965e5b6507b0d4a`  
		Last Modified: Tue, 15 Dec 2026 19:09:47 GMT  
		Size: 4.4 MB (4374027 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5175c5683af3e1f30bdf20bde376eee1e07d164835adf2c6b22d978d1532c951`  
		Last Modified: Tue, 15 Dec 2026 19:09:47 GMT  
		Size: 13.9 KB (13929 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:trixie-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:b84fd5d194dce3c55975fe9526d76adc5d75972daaaeee7ddfccaa030d72565c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.0 MB (121966705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c014846d3f229fe6e6759d194a46a78d945068db91803be37e4a566ce9d1f95`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:09:04 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:09:04 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:09:04 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:09:04 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:09:04 GMT
ARG SWIFT_PLATFORM=debian13
# Tue, 15 Dec 2026 19:09:04 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:09:04 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:09:04 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:04 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aadfe119d11586239b4b700323f3e4de2e574e137441c1cc8ba7dd0854463b15`  
		Last Modified: Tue, 15 Dec 2026 19:09:58 GMT  
		Size: 13.8 MB (13765995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c1ebf8d031b3c1a2d69f9dedbb1bbddf294e3fe4b867cad8c9b02aa334d717d`  
		Last Modified: Tue, 15 Dec 2026 19:09:59 GMT  
		Size: 58.4 MB (58430624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f3c0a4cb1614da788630a03d203c1ec1a7ba1f1be4c2bbf7d15d92748707e6ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4388978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e1ef76ba32228e58726e7f17378ed32d3fe61ef42aea2c9f743905bc409e8bb`

```dockerfile
```

-	Layers:
	-	`sha256:4011442cbf16047bdd48c52495b40d8497a6a9a9ae0182fb79cff73587ed5b48`  
		Last Modified: Tue, 15 Dec 2026 19:09:58 GMT  
		Size: 4.4 MB (4374941 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:485b85661ecbdca9b8946a4e600d4ddf87eca1c07c152dd435287a396d2b1d20`  
		Last Modified: Tue, 15 Dec 2026 19:09:57 GMT  
		Size: 14.0 KB (14037 bytes)  
		MIME: application/vnd.in-toto+json
