## `swift:trixie-slim`

```console
$ docker pull swift@sha256:638934d93e1f49108d35409f48068dd9ff972865007741059964fb6bd1907fd6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:trixie-slim` - linux; amd64

```console
$ docker pull swift@sha256:5ed3e871bf8a903988e8c902026385ed04bb7aa985ac2aa814dd30c1d92c0759
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.8 MB (118755548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb42314adcf18d91f0787431df79a3f50fa344d84fa42ed00c447213a05df21d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:08:08 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:08:08 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:08:08 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:08:08 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:08:08 GMT
ARG SWIFT_PLATFORM=debian13
# Sat, 19 Dec 2026 03:08:08 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:08:08 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:08:08 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:08 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:41 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da1ea69b6b7dca0d57e30930eab42d3eb12f766e5fc70080419c4832cab53b46`  
		Last Modified: Sat, 19 Dec 2026 03:08:56 GMT  
		Size: 9.9 MB (9948073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd01937c631e1072edbafacde1c5c2aa7355beb14f6b0cc7977c895997af2e26`  
		Last Modified: Sat, 19 Dec 2026 03:08:57 GMT  
		Size: 59.3 MB (59303483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie-slim` - unknown; unknown

```console
$ docker pull swift@sha256:1d0540b6d0463d862296ef972341ad19d490b834cc6fe16d4b9b465511de19a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4412016 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c464843182058430294f5d279a6f75794ae16714987d49132c4a8330ba6568c4`

```dockerfile
```

-	Layers:
	-	`sha256:17e3014f53b7bf4a0cedc3b1dba5ad86ca015f4ebaccaddc8ae813e5fc0dcb53`  
		Last Modified: Sat, 19 Dec 2026 03:08:56 GMT  
		Size: 4.4 MB (4398088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc10259e05679ee9d64412d5cebb60621a7ba6dac930f57c5a5c6295c297e4c6`  
		Last Modified: Sat, 19 Dec 2026 03:08:56 GMT  
		Size: 13.9 KB (13928 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:trixie-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:beb23907d1a90e8f9f73dd7fecc4400353c2b035dfc174966a1050950cb42c8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.2 MB (118153031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea46db436e07ced0cc81864e1d015a36f800b123ca023c1a942679f3f8a16cb5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:48 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:16:48 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:16:48 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:48 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:16:48 GMT
ARG SWIFT_PLATFORM=debian13
# Sat, 19 Dec 2026 03:16:48 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:16:48 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:16:48 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:48 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:17:21 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29196e12acc61c45418993f70811895faea34b81b9979dd9cba1bc2fcc1257a`  
		Last Modified: Sat, 19 Dec 2026 03:17:35 GMT  
		Size: 9.9 MB (9854493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40e0d20a0d9ff6ea2cbab38b161957aa75eb6a7acc59cab84c1c727242ac2f08`  
		Last Modified: Sat, 19 Dec 2026 03:17:36 GMT  
		Size: 58.4 MB (58430473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie-slim` - unknown; unknown

```console
$ docker pull swift@sha256:5252229fcc7f5572784169a70081f53c277469b87cce44f58062c925d1896ab6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.4 MB (4413065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a422c3e3ef25c04509ecd55ff86bedc4370d54a4617f7d45bcba3d1a4670f634`

```dockerfile
```

-	Layers:
	-	`sha256:6941eb175dede287bc2fd3c1f592a891a8c47a7c3a1424085a99e285813c5a9c`  
		Last Modified: Sat, 19 Dec 2026 03:17:34 GMT  
		Size: 4.4 MB (4399030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a9bcd10588d751461294bda01de2e5a44597d6ed4cebbfc5aa9ddc70cabbe41`  
		Last Modified: Sat, 19 Dec 2026 03:17:34 GMT  
		Size: 14.0 KB (14035 bytes)  
		MIME: application/vnd.in-toto+json
