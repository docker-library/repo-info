## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:1946feaa18cc2597de6cfd6ea0f217ad2b6f8bcde45b051450ef3d6efd36cb34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:c49c9d0c77aeeefc9ceeaabddcc0a021dce0b669ec9bde257234b49e4543f5c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **325.9 MB (325856756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94253d449fd7023f2c249741a831777a1d184ac594c997e10091642e67a3bde0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:25:20 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 26 Dec 2026 23:25:20 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 26 Dec 2026 23:25:20 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 26 Dec 2026 23:25:20 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 26 Dec 2026 23:25:20 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 26 Dec 2026 23:25:20 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 26 Dec 2026 23:25:20 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:25:20 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:25:20 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 26 Dec 2026 23:25:56 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06c2fc7f516b1c6e83395c3d6ef1b4935d2511994f5797b46e970f88c51f934`  
		Last Modified: Sat, 26 Dec 2026 23:26:22 GMT  
		Size: 214.7 MB (214688000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941dd626144e791de2b3eb3547ad056ff9c1d0601650d405b8ed694e48712764`  
		Last Modified: Sat, 26 Dec 2026 23:26:19 GMT  
		Size: 56.5 MB (56520603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:0f75cba7999def193dabdf38fac4d121f0f3c8326844579925b13e4216716198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:972b66fdd6c221f609892e12805e34c7968bb7579fd22d16a07a00db00fb42be`

```dockerfile
```

-	Layers:
	-	`sha256:5fa2a7ba46e49b82bdebf7d29e47bee882cbeeec550cf71aad1c51bd80fc6aba`  
		Last Modified: Sat, 26 Dec 2026 23:26:17 GMT  
		Size: 7.8 MB (7785603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:572df467887fa5531e399c2e8aa987a6c6c7de2893d054ab78b36c53d3796239`  
		Last Modified: Sat, 26 Dec 2026 23:26:17 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:c0cc14f7366e3ae672e1c3d8286dfd40e4849c564b5d362ea3191072620b7600
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **321.7 MB (321728197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42c192263bff454ea74c776197cce8814588a8730a8589c154a86c633d1e9b17`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:32:13 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 26 Dec 2026 23:32:13 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 26 Dec 2026 23:32:13 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 26 Dec 2026 23:32:13 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 26 Dec 2026 23:32:13 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 26 Dec 2026 23:32:13 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 26 Dec 2026 23:32:13 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:32:13 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:32:13 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 26 Dec 2026 23:32:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7116c57fe7f4b7cb4f67486bff6ac82a20c3e8fda72e636ea2c2af16a3eb50d1`  
		Last Modified: Sat, 26 Dec 2026 23:33:18 GMT  
		Size: 212.3 MB (212299229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:932acc2f635e00c57051184ab25b052c8bad8ff55c1d3a23f01a7e9a4c04fba9`  
		Last Modified: Sat, 26 Dec 2026 23:33:15 GMT  
		Size: 55.9 MB (55917342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:202b619bff9c7e096648a09d62d4215eb16e47201100544f5b4faf2f00c81b05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.8 MB (7798363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5729590db8ba3cae5c44323d6e5a8beec34788c1b6718206ab598490c297a65b`

```dockerfile
```

-	Layers:
	-	`sha256:276adf80fc3ded365d241c5edaabb5619f28811bb3aef8e2cafd807ebb2d4453`  
		Last Modified: Sat, 26 Dec 2026 23:33:13 GMT  
		Size: 7.8 MB (7785110 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3743606db086cba48bdc48d1c611d2b691b7373fdf024a6fba0afce3ee6838a7`  
		Last Modified: Sat, 26 Dec 2026 23:33:13 GMT  
		Size: 13.3 KB (13253 bytes)  
		MIME: application/vnd.in-toto+json
