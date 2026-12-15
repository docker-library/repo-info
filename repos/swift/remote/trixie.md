## `swift:trixie`

```console
$ docker pull swift@sha256:fddd74d6827292c025422686d3addf9ca2256e6808cfd296ae79e48357c12537
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:trixie` - linux; amd64

```console
$ docker pull swift@sha256:6a972608cbdcb89a92561745fa5cdc4a065a954be8f55ddc6529f152715a7c6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1424923497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efa00407528238c6ad9a887e3eb10f7eba3c2b0d0b247a7472f3b05f7a41eee5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:09:30 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:09:30 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:09:30 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils-gold     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-14-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:09:30 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:09:30 GMT
ARG SWIFT_PLATFORM=debian13
# Tue, 15 Dec 2026 19:09:30 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:09:30 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:09:30 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:30 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:13 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Tue, 15 Dec 2026 19:10:14 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b55d76e0a109ff60c3fe0e2d52bce5aa77dfdf89409cc322c963bbcc066b651a`  
		Last Modified: Tue, 15 Dec 2026 19:13:00 GMT  
		Size: 223.5 MB (223531947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dd4dc5776c0ce2a34768c3364ed5714240a17d2aaac8684fc99ccb9809e86bb`  
		Last Modified: Tue, 15 Dec 2026 19:13:16 GMT  
		Size: 1.2 GB (1151982088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d633e56a6c1a19b8e1220c9b846fbca01186d4bf788760d75cce6a43f7b4c582`  
		Last Modified: Tue, 15 Dec 2026 19:12:50 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie` - unknown; unknown

```console
$ docker pull swift@sha256:006f493359e20dbe50551e7eeb888951b7d2c0c5b0c9c271353ca1a664fdfca6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4835383722e46da74ba66e421a250a5e247ba57689afea0d5f78ca8786824cb7`

```dockerfile
```

-	Layers:
	-	`sha256:cb00e75603c20a86d2d5493ee97ef6c5f3cde79bc0f51ab00b2df82b3410b430`  
		Last Modified: Tue, 15 Dec 2026 19:12:51 GMT  
		Size: 13.0 MB (12991056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fef09c69f180ac2139b8eadba441e395b56ce1edb823916952fee0248bf3a699`  
		Last Modified: Tue, 15 Dec 2026 19:12:50 GMT  
		Size: 15.7 KB (15739 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:trixie` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:188ec42ad861c3a6ef2254ac71f53cce4ef57320d9774d96dc3fc2e037013fc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1410811473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90d22a09d6fcb9c5ad1aa47d338d2c1edd21cbd1cc10e60518b81a5e0fd3185c`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 15 Dec 2026 19:09:28 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:09:28 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:09:28 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils-gold     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-14-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:09:28 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:09:28 GMT
ARG SWIFT_PLATFORM=debian13
# Tue, 15 Dec 2026 19:09:28 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:09:28 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:09:28 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:28 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:11 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Tue, 15 Dec 2026 19:10:11 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2100144b2beaf62996706caf855a71a43e60b1ed96c0730d5068bb5c46500f6`  
		Last Modified: Tue, 15 Dec 2026 19:12:36 GMT  
		Size: 219.7 MB (219679096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:822f9ce2c34969d6c3090e1de1d17ab0ec46639e53cfc1f56bef687acd7018e1`  
		Last Modified: Tue, 15 Dec 2026 19:12:52 GMT  
		Size: 1.1 GB (1141362116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f5e54937b9624b0ee77b1c6a6c4a364141a9ad267f9f3c2ad1f61bf1514172e`  
		Last Modified: Tue, 15 Dec 2026 19:12:29 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie` - unknown; unknown

```console
$ docker pull swift@sha256:c1246770f2eeda586dd3c113bb1e683b0be399c596fe4d058695cfe43abd5b6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13105106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2733791ce7565551713d57f3ee8bce56ab040e13c8d653d2e8e6edd20a1c4e86`

```dockerfile
```

-	Layers:
	-	`sha256:3c2654bee1232b29cc56e224d1e5f13d91bac7fb455632b5e8bd1367c3b68158`  
		Last Modified: Tue, 15 Dec 2026 19:12:30 GMT  
		Size: 13.1 MB (13089244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c12dc197b03443f22c3ceb5e1d0d93740d6d14c74f195106f1251e1bb601a4d1`  
		Last Modified: Tue, 15 Dec 2026 19:12:29 GMT  
		Size: 15.9 KB (15862 bytes)  
		MIME: application/vnd.in-toto+json
