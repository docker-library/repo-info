## `swift:bookworm-slim`

```console
$ docker pull swift@sha256:a896e71249366cb6cec68c71e8a08eb851888152c9b278a79973d1db1e94ad69
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:bookworm-slim` - linux; amd64

```console
$ docker pull swift@sha256:1df4a763c230f2949d0c76aea3a4b501ac49107773b23e7b84fbf368e3c8c58b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.9 MB (124858081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8af454954c0fa152749fc512371f5d16cd322defb31289542d9288555e8e65d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:07:45 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:07:45 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:07:45 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:07:45 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:07:45 GMT
ARG SWIFT_PLATFORM=debian12
# Sat, 19 Dec 2026 03:07:45 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:07:45 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:07:45 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:07:45 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:21 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f755bbdb15ecea8b715c37f6d3f2ed387ec066875ef18256d625ee1ce71cad3`  
		Last Modified: Sat, 19 Dec 2026 03:08:35 GMT  
		Size: 23.5 MB (23476316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9e6b83f301d6e8f818c696bc723709d448ec8e4a42fac8522caa752cd32af83`  
		Last Modified: Sat, 19 Dec 2026 03:08:35 GMT  
		Size: 52.8 MB (52847989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm-slim` - unknown; unknown

```console
$ docker pull swift@sha256:188d6611811fc6fc1b2257bcd88d119fc36f4697b8248227b130efb6cf55dfd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4187937 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2c33b68fbaed4d5098948351e284ad74dd74ddd0b161ae721d4bd040f26b95e`

```dockerfile
```

-	Layers:
	-	`sha256:d4c852715c9a81383a3d8fb6d3371d3add2033e6d5f5e8691fe822fc3048098a`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 4.2 MB (4173995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4439adc21fb0d518982ea097da6cb12d2eebc53cb7c4f85f0e2e8cc9b474fad2`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 13.9 KB (13942 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:956e1f0b8ced5cd0f941bffd25b94cc6b8aa7b5c737b695f8511346b79aa71d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.8 MB (123816875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be86d58c4f4fb426c034e11de76824a90fc9e0e506a42639deca7e98efdc784c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:08 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:16:08 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:16:08 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:08 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:16:08 GMT
ARG SWIFT_PLATFORM=debian12
# Sat, 19 Dec 2026 03:16:08 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:16:08 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:16:08 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:08 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0177476bb7e18adbbd473149fa7e51ca43f3a38e09832281a2aa0c0673fcafa`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 23.3 MB (23276286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:392c5821b061f66f42b6d4925acb80b09a98b2d985140208b8e1f8ae9822b5e2`  
		Last Modified: Sat, 19 Dec 2026 03:17:06 GMT  
		Size: 52.1 MB (52109252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm-slim` - unknown; unknown

```console
$ docker pull swift@sha256:6488fe3db91c6e2709ef4913dbdf8995c97a219d29e06aaf4f5f5024201ebc31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4188320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cdcbd358b0f46364f01931d794669f7cdc26f8ea9c8162b32dc29dc709ed0d81`

```dockerfile
```

-	Layers:
	-	`sha256:a466f517bce0a9a3c6a4a2265bc43484c0bf620925a3b94acaee1d538b7572f0`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 4.2 MB (4174272 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:555cf3119d8d899773aaf020ec99603aba0774d6b581b262a429b9ccc3e3d7b8`  
		Last Modified: Sat, 19 Dec 2026 03:17:05 GMT  
		Size: 14.0 KB (14048 bytes)  
		MIME: application/vnd.in-toto+json
