## `swift:noble`

```console
$ docker pull swift@sha256:bebbd782deedca01bba833c13bc9c59fdedfe021d6ef297d257e2ea316998a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:noble` - linux; amd64

```console
$ docker pull swift@sha256:3fbe72cab3c132f3e441b6298f8626d11ff13eb363dcb23dea40871f9c5a4407
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1307296086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d70f77c99a748b9af2ee69e5da57cf57538c3859c8311c5415dfc307fdf50da`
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
# Wed, 16 Dec 2026 03:03:41 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:03:41 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:03:41 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     git     unzip     gnupg2     libc6-dev     libcurl4-openssl-dev     libedit2     libgcc-13-dev     libpython3-dev     libsqlite3-0     libstdc++-13-dev     libxml2-dev     libncurses-dev     libz3-dev     pkg-config     tzdata     zlib1g-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:03:41 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:03:41 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 16 Dec 2026 03:03:41 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:03:41 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:03:41 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:03:41 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:04:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl # buildkit
# Wed, 16 Dec 2026 03:04:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96b6e2a32885ee91970bafc381041e428c9b5f8b0aa64d23d73f3709f436c978`  
		Last Modified: Wed, 16 Dec 2026 03:06:43 GMT  
		Size: 130.0 MB (129970458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9a7c80c8ee8aa8245923ead7733024c43280b537926dbcb4cacc0aaf84219c9`  
		Last Modified: Wed, 16 Dec 2026 03:07:00 GMT  
		Size: 1.1 GB (1147529630 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06cd44e1b3add67355c8bffaeca9df148f10e8042cd54b4a25393329e1f2bae`  
		Last Modified: Wed, 16 Dec 2026 03:06:38 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble` - unknown; unknown

```console
$ docker pull swift@sha256:00579194292d0209774dad2992553c4b2ba704d2d4a0d7de60785f012adf3b2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.9 MB (7941299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99b3f343f755d33f3c596401ce1cfb05a4708de3b90fe68d9dde80a9fef4ea00`

```dockerfile
```

-	Layers:
	-	`sha256:eb30b2bfc69ed931fc255893bc51e05be9b6da469cae1f069ee80fa0e38ab8de`  
		Last Modified: Wed, 16 Dec 2026 03:06:39 GMT  
		Size: 7.9 MB (7925365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fbcca301247bec3a57d812ca17694bb5bf193c7b125a4494550110c4b53630d`  
		Last Modified: Wed, 16 Dec 2026 03:06:38 GMT  
		Size: 15.9 KB (15934 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:noble` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:90723937539c8b5df0bf8ce6b38b39b9e5225718d402715e4085974135365c32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1299593778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63075fa4f8218ec9f2d97c10eea9c142f471e070d0b7e55dd2a15d8689e7f381`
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
# Wed, 16 Dec 2026 03:17:06 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:17:06 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:17:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     git     unzip     gnupg2     libc6-dev     libcurl4-openssl-dev     libedit2     libgcc-13-dev     libpython3-dev     libsqlite3-0     libstdc++-13-dev     libxml2-dev     libncurses-dev     libz3-dev     pkg-config     tzdata     zlib1g-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:17:06 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:17:06 GMT
ARG SWIFT_PLATFORM=ubuntu24.04
# Wed, 16 Dec 2026 03:17:06 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:17:06 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:17:06 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:17:06 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:17:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl # buildkit
# Wed, 16 Dec 2026 03:17:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu24.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cedb4fd6e5f506fc3c8b66fc151c34549c87308b230a6c1b2602e3645d20bbf9`  
		Last Modified: Wed, 16 Dec 2026 03:20:10 GMT  
		Size: 129.1 MB (129064260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97fb4412cd8ebdffb1f591711ed8cf60a7e0f2354d0cde9ab8d4ed008b19720d`  
		Last Modified: Wed, 16 Dec 2026 03:20:28 GMT  
		Size: 1.1 GB (1141561628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3717d6c0873a8d5a09155a439b6179097054fd3f56bd9c4bcc2573b470568250`  
		Last Modified: Wed, 16 Dec 2026 03:20:05 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:noble` - unknown; unknown

```console
$ docker pull swift@sha256:7ccde03ebfed0ed1ae2b56a7280bebbd06be3a5b0a06706c9413a5460a303964
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.0 MB (7962393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ca205725928f371b479f785a0895ac47ea873fb6b612aaa55e596bdc6c9c2ec`

```dockerfile
```

-	Layers:
	-	`sha256:696abb7648e6d74b89bbd82f292766bc752a8daf4827dab029255261918bd4c0`  
		Last Modified: Wed, 16 Dec 2026 03:20:05 GMT  
		Size: 7.9 MB (7946336 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71683533ea9fc0db5814c002502715d03479a429c94c3fce722911ddd388fd86`  
		Last Modified: Wed, 16 Dec 2026 03:20:05 GMT  
		Size: 16.1 KB (16057 bytes)  
		MIME: application/vnd.in-toto+json
