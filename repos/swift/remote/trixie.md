## `swift:trixie`

```console
$ docker pull swift@sha256:3c0599b4618b541167e27ac00aa9ad3de38e5354d272d8f32db130606ec31064
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:trixie` - linux; amd64

```console
$ docker pull swift@sha256:62e3f66c23e2e88c37674b9dae7ed99328c871354b319284afb9cdea4d419388
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1414954010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:390e313e18ce115ab543397dc6af36ea68078a2a91098cdb0a38ae8fdf4f40ac`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:08:31 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:08:31 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:08:31 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils-gold     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-14-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:08:31 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:08:31 GMT
ARG SWIFT_PLATFORM=debian13
# Sat, 19 Dec 2026 03:08:31 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:08:31 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:08:31 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:31 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:09:11 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Sat, 19 Dec 2026 03:09:12 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d076e406f3be5d5dada7a81ad647837ee2edae8c4a879baaae9922f83a655f76`  
		Last Modified: Sat, 19 Dec 2026 03:11:37 GMT  
		Size: 213.5 MB (213468232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69b617fed6e379e024acdded503337796317f8710aa13d54348bc4ef805607ea`  
		Last Modified: Sat, 19 Dec 2026 03:11:54 GMT  
		Size: 1.2 GB (1151981612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e87918a736551f1eb04fc061bb11572d5e724269ea07498a334072c14135bc6`  
		Last Modified: Sat, 19 Dec 2026 03:11:30 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie` - unknown; unknown

```console
$ docker pull swift@sha256:8409bc5a70f4065670e74032f454eb659f12f53e071cba3d705ded03e720ba3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13127537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af1a5dd1de9568bc04aaa3dfef36fb480c50e61e62dc7f8f7132eb78b858d509`

```dockerfile
```

-	Layers:
	-	`sha256:1c2b2dc464f3847414d558f5cd040340e0b80338a68e6602ef4f8c44e2fb7fd6`  
		Last Modified: Sat, 19 Dec 2026 03:11:31 GMT  
		Size: 13.1 MB (13111797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52e07105898e7844c18719229c7fb6c63733c8bba5d93dfe29658d064c48123d`  
		Last Modified: Sat, 19 Dec 2026 03:11:30 GMT  
		Size: 15.7 KB (15740 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:trixie` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:4e68ad07d3e27170fda083e781a471fd857b28c06c4ae49d46d316c6169017e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1400479768 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee4be83078fc7999c92b9e60af42cf0fbbff3fd74b9005a1df81dd31c73baa75`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:57 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:16:57 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:16:57 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils-gold     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-14-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:57 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:16:57 GMT
ARG SWIFT_PLATFORM=debian13
# Sat, 19 Dec 2026 03:16:57 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:16:57 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:16:57 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:57 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:17:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Sat, 19 Dec 2026 03:17:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian13 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca24178525ee702b280b5d06c7298e76be2cc7a85d871a637e583885826037aa`  
		Last Modified: Sat, 19 Dec 2026 03:20:07 GMT  
		Size: 209.2 MB (209249985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3695093586b3eff97fdcbed0b3896d51855c5b332b448d84c2faf6a4018d4539`  
		Last Modified: Sat, 19 Dec 2026 03:20:25 GMT  
		Size: 1.1 GB (1141361544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7babd586b9dfc1342afa29a4a88c867d0f3fe38b93af8660f2865d371431ee9`  
		Last Modified: Sat, 19 Dec 2026 03:19:58 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:trixie` - unknown; unknown

```console
$ docker pull swift@sha256:b50abd526f3214188a1889544b3c8bfb51e19adff334b7f501b6d79802720f8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.2 MB (13224337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18cdce4c022cdf07dfdf43cb0bbdb54ba46d3a223092a4f63c5f5a4336dbf398`

```dockerfile
```

-	Layers:
	-	`sha256:9c6c684f58e45a7e119d546f91af2b6f2d0d83053f2cde31edcd7e7a297aa9cc`  
		Last Modified: Sat, 19 Dec 2026 03:19:59 GMT  
		Size: 13.2 MB (13208475 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99219dd57655cc5de2a128177e0d1ae6290e3fa9c54ee4a9b8be7177e516b156`  
		Last Modified: Sat, 19 Dec 2026 03:19:58 GMT  
		Size: 15.9 KB (15862 bytes)  
		MIME: application/vnd.in-toto+json
