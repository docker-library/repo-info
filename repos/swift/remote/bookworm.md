## `swift:bookworm`

```console
$ docker pull swift@sha256:37ae0d69ba39e61cd452d1ec0f0767bbf79885a3a2049c7bb9cd81ada3831b5a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:bookworm` - linux; amd64

```console
$ docker pull swift@sha256:4c13d78ae0c85bafb891ac6eba86f404d4cfe3b2247d202a2083be0d90c9bb3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1394332789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f977c82fe827ff62588ea7f6f38831396d230b90d9efbd315918585795a54bf`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:08:06 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:08:06 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:08:06 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-12-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:08:06 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:08:06 GMT
ARG SWIFT_PLATFORM=debian12
# Sat, 19 Dec 2026 03:08:06 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:08:06 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:08:06 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:06 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:08:49 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Sat, 19 Dec 2026 03:08:49 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96daf6ff506a8aab67c5307b41bfc0fe488f23e215cc39eef87dce445becb2e9`  
		Last Modified: Sat, 19 Dec 2026 03:11:15 GMT  
		Size: 198.8 MB (198842954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf4eb183bde47b3b43aa24b2d687f85bddffe35a2b5c90ab54c20c431f787b50`  
		Last Modified: Sat, 19 Dec 2026 03:11:30 GMT  
		Size: 1.1 GB (1146955886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d90896ad1656f8c7aa1426c567a34f388f31c5d15658525dcdf5ac32355a1d9b`  
		Last Modified: Sat, 19 Dec 2026 03:11:07 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm` - unknown; unknown

```console
$ docker pull swift@sha256:0a4cc9bfc8a76381a9515986a2025ae6626aee6110c88b4ad705267fc21d8038
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.4 MB (11408358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f4c59242067db4929b9459a6dc63f31f2c4622819fc58420e9df230047ae685`

```dockerfile
```

-	Layers:
	-	`sha256:023788ef650c40644f252ee7b451cbfef4d748372edcc5847ba3013126666e08`  
		Last Modified: Sat, 19 Dec 2026 03:11:08 GMT  
		Size: 11.4 MB (11392619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4df68a1a5fb346168ddaf9dc0448ec8b8075198c1f078edd43f2f387dfaab91`  
		Last Modified: Sat, 19 Dec 2026 03:11:07 GMT  
		Size: 15.7 KB (15739 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:bookworm` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:df6b94b5864e6426206a9d367c7d04c3760d54aadba4f152d1e7db9b9a4d8d3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1380344221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da207bb64693dcac347ce72fa203d2e14562ae57fb60f1dea38cf21699769b74`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:16:10 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 19 Dec 2026 03:16:10 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 19 Dec 2026 03:16:10 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     libicu-dev     libcurl4-openssl-dev     libedit-dev     libsqlite3-dev     libncurses-dev     libpython3-dev     libxml2-dev     pkg-config     uuid-dev     tzdata     git     gcc     libstdc++-12-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:16:10 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 19 Dec 2026 03:16:10 GMT
ARG SWIFT_PLATFORM=debian12
# Sat, 19 Dec 2026 03:16:10 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 19 Dec 2026 03:16:10 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 19 Dec 2026 03:16:10 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:10 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 19 Dec 2026 03:16:56 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl gpg && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl gpg # buildkit
# Sat, 19 Dec 2026 03:16:56 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=debian12 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37850deb2ac99c403750bc5497c4ecbacdf8b970fd02997a602d2e56c88eb872`  
		Last Modified: Sat, 19 Dec 2026 03:19:23 GMT  
		Size: 190.9 MB (190879937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab2d69bfc388798e4058b0d46a31da79be7a0ef2e898e49fa15b80060a432f9c`  
		Last Modified: Sat, 19 Dec 2026 03:19:43 GMT  
		Size: 1.1 GB (1141032773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8dc4f5f3ff41644760bf64a2ec0b3a8d3d10030e403931825a2fb40e6a93f73`  
		Last Modified: Sat, 19 Dec 2026 03:19:14 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:bookworm` - unknown; unknown

```console
$ docker pull swift@sha256:7289458a1d67e092686d1df19c36020f2934f309d8fa365c47300feb1da6746b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.4 MB (11436486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c947fe87b9542664be7f0629b1bc0c52ed454b42b79ace9efed881c025789640`

```dockerfile
```

-	Layers:
	-	`sha256:fb8904bc735bd0fc6a4b3b351aaec79c5fc355410c2bdcacbcae6ad1603c4d90`  
		Last Modified: Sat, 19 Dec 2026 03:19:15 GMT  
		Size: 11.4 MB (11420625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc13d3fa1b1c933a22cd10624eee80396d44fa887efb18148a187d9a80dfd2b2`  
		Last Modified: Sat, 19 Dec 2026 03:19:14 GMT  
		Size: 15.9 KB (15861 bytes)  
		MIME: application/vnd.in-toto+json
