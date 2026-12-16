## `swift:noble-slim`

```console
$ docker pull swift@sha256:4ac83d10b2403cabf73a006681de0b173b9cb6f9102239649bf7c8203615518f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:noble-slim` - linux; amd64

```console
$ docker pull swift@sha256:7765c043b7fcd37215aaf78a124b85c5570c5a5ef57bfffcb5dcd07927e49753
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **102.7 MB (102686188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b72e24187180073bf08ec5d54b3026c012390c3fdbba9575727098fa3fb518a4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:03:22 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:03:22 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:03:22 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:03:22 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:03:22 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 16 Dec 2026 03:03:22 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:03:22 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:03:22 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:03:22 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:03:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c9581f03978c5c85d3de70045eb8421431ceb2ff4b071bddeefca27e556e480`  
		Last Modified: Wed, 16 Dec 2026 03:04:06 GMT  
		Size: 20.0 MB (19973659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a159e15261b0cd08691ce53681993146756287b2a78419d532262b61bc834a93`  
		Last Modified: Wed, 16 Dec 2026 03:04:06 GMT  
		Size: 52.9 MB (52916704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble-slim` - unknown; unknown

```console
$ docker pull swift@sha256:c469e67a163e8802311c0f421173bc453d61ae78f0cf049445a32aec7e954cf2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2504208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03802b27cc5b4f91f441345d557ff0b558e8bfa8a225cd19d70dfb40c8dc2e27`

```dockerfile
```

-	Layers:
	-	`sha256:461d082816add54cfedd9524c4694c534c2ce2168118293f317dbf172a8323a0`  
		Last Modified: Wed, 16 Dec 2026 03:04:05 GMT  
		Size: 2.5 MB (2490250 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:acd0110daf4a417bd70569d9590d5d4c0553242f45cf42b10b4aff9396b8ea0c`  
		Last Modified: Wed, 16 Dec 2026 03:04:04 GMT  
		Size: 14.0 KB (13958 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:noble-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:43dafa87678253558e0e0d73e7bc159d37052226e2636d8416f8f501f3599960
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.1 MB (101130494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:203a4092c0461985813fbfdb3c25d042c64910af813b8d493bfaf3352da37095`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:16:15 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:16:15 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:16:15 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:16:15 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:16:15 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 16 Dec 2026 03:16:15 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:16:15 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:16:15 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:16:15 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:16:50 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gnupg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gnupg # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:611bcd88bee8a83064fb81b4078bc4bf389d3fb5aab020cb17703b5b660f8a17`  
		Last Modified: Wed, 16 Dec 2026 03:17:03 GMT  
		Size: 20.0 MB (19986200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34e248cad7535bd0d0046d1c29d18eb7f1339b6a996b1dda8539283d9c25600e`  
		Last Modified: Wed, 16 Dec 2026 03:17:03 GMT  
		Size: 52.2 MB (52176578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble-slim` - unknown; unknown

```console
$ docker pull swift@sha256:9dad0031724781a1a14b24c75c3e6806728ae6181fd6dd906c77a43950075810
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2505395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb6578c277d6e2013a284c6934f3836d053622aae48968cb353044399075356a`

```dockerfile
```

-	Layers:
	-	`sha256:b1cfeff0eec2b103fd76a739f6f03b7b0bd6f8cd3588e472bc29b8cbc62861b4`  
		Last Modified: Wed, 16 Dec 2026 03:17:02 GMT  
		Size: 2.5 MB (2491330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c83dd2f5588b690eb7ca70249478435e09a3e044f8879b3baddea15a23fc2d9e`  
		Last Modified: Wed, 16 Dec 2026 03:17:02 GMT  
		Size: 14.1 KB (14065 bytes)  
		MIME: application/vnd.in-toto+json
