## `swift:bookworm-slim`

```console
$ docker pull swift@sha256:71aa8e2e623588c400c392ec5df7128386f98df867bacc588ff0c520debc84b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:bookworm-slim` - linux; amd64

```console
$ docker pull swift@sha256:7b4b10fd83e0fcbb6dae3ac53aa2795bac283155883c662179f1e7f80de8f00b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.9 MB (124850597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ec0705e29486fc1234ca7a362cf58db4cf27c0809224ca7d1f8f6d86a2be0a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:08:49 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:08:49 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:08:49 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:08:49 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:08:49 GMT
ARG SWIFT_PLATFORM=debian12
# Tue, 15 Dec 2026 19:08:49 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:08:49 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:08:49 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:08:49 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbc475a590fb3058b5c6bd3c2fac9c305de4329695ec5c9b1f71675c80192cab`  
		Last Modified: Tue, 15 Dec 2026 19:09:46 GMT  
		Size: 23.5 MB (23476142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:665df2df8369e75d12b81d019d0f5b46b07f16e9dfe11109661d1fe321209b2f`  
		Last Modified: Tue, 15 Dec 2026 19:09:47 GMT  
		Size: 52.8 MB (52848076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm-slim` - unknown; unknown

```console
$ docker pull swift@sha256:649216c33adeecd0e2f9774089bf0c9f49bd49c61e5816495cfcd72b7621505d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4173451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c62e16bf69173b648b8c494b609d9c61d540c734379728593b17e2e80ec141e`

```dockerfile
```

-	Layers:
	-	`sha256:d0eb2f65225c458ed6c7a03b5bb138f703af919cc8ec885c6ea6436f4fb38190`  
		Last Modified: Tue, 15 Dec 2026 19:09:45 GMT  
		Size: 4.2 MB (4159509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c65f05804a7d658d19849b7d4d8ee243dc25e0519e44cd58b42710879386b5e7`  
		Last Modified: Tue, 15 Dec 2026 19:09:45 GMT  
		Size: 13.9 KB (13942 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:bookworm-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:0a78c184a9f9f1cc20745c1ba599fa7621f2f977849f1950852ecc82d1652a3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.8 MB (123797757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16fd2147f009a30c3f78eda8ff4ee93bc493c9b6dfe2e4f03d4b146940578976`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:08:36 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:08:36 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:08:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     libcurl4     libxml2     tzdata     && rm -r /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:08:36 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:08:36 GMT
ARG SWIFT_PLATFORM=debian12
# Tue, 15 Dec 2026 19:08:36 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:08:36 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:08:36 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:08:36 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:09:21 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc2c933af2ed7502b18cd08e59265eb05061d488783e63c630fc2e0e7c93f6f7`  
		Last Modified: Tue, 15 Dec 2026 19:09:35 GMT  
		Size: 23.3 MB (23276229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce9f32be0f75beaf10a8f5a9b286d125dc606be32f35a5e6a2d697f732fe56b5`  
		Last Modified: Tue, 15 Dec 2026 19:09:36 GMT  
		Size: 52.1 MB (52109267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm-slim` - unknown; unknown

```console
$ docker pull swift@sha256:173d78f0778f1e88c4adfce54822ec8b6cf6dd35f0759be64d9b26f1d65f8c44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4173835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9acae21ddebf951dce6e59b823ca2b0745bd6553039b77015a9480c0b262b8d2`

```dockerfile
```

-	Layers:
	-	`sha256:5a1e58f6005068954e1ed581863b09eb0eaedd66eb5d5bbc440acae1594bcd98`  
		Last Modified: Tue, 15 Dec 2026 19:09:36 GMT  
		Size: 4.2 MB (4159786 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f4ecf92dfdc49fe44804f4c955759bdb862e1cff3a54a9bd891c8c501713cd4`  
		Last Modified: Tue, 15 Dec 2026 19:09:34 GMT  
		Size: 14.0 KB (14049 bytes)  
		MIME: application/vnd.in-toto+json
