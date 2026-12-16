## `swift:jammy`

```console
$ docker pull swift@sha256:4249be9d1cdb1bd41d99d0c47c3df8f8bbeb5e89d844ccbe5875c23eb38b43f7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:jammy` - linux; amd64

```console
$ docker pull swift@sha256:a5618ece22769eb6de91d18942afc757efe8eb95c71a6b0feb0150f509509943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1351714463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2018a6efd1163f11e3ab31f1959165a7902139581fd58e5fd0ad46cc98bcaa01`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:04:24 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:04:24 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:04:24 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     git     unzip     gnupg2     libc6-dev     libcurl4-openssl-dev     libedit2     libgcc-11-dev     libpython3-dev     libsqlite3-0     libstdc++-11-dev     libxml2-dev     libz3-dev     pkg-config     python3-lldb-13     tzdata     zlib1g-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:04:24 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:04:24 GMT
ARG SWIFT_PLATFORM=ubuntu22.04
# Wed, 16 Dec 2026 03:04:24 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:04:24 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:04:24 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:04:24 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:05:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl # buildkit
# Wed, 16 Dec 2026 03:05:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a506a4181c8a163ed3ab9ab47adc0e576abac80f20a1cdcbb7d3e2e80cc1916`  
		Last Modified: Wed, 16 Dec 2026 03:07:46 GMT  
		Size: 175.6 MB (175572814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6263a38c84b3f2f0082609f632c8b207ed6241357befca54b9463d5b51abdb1f`  
		Last Modified: Wed, 16 Dec 2026 03:08:02 GMT  
		Size: 1.1 GB (1146264268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc9d85a46edfe3ae0583ad1dff22f21ca31fe67322d82d507e049e875d0b7116`  
		Last Modified: Wed, 16 Dec 2026 03:07:40 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:jammy` - unknown; unknown

```console
$ docker pull swift@sha256:e44863a3e291f040eabc165d0de8ccbed6274d6c6433c91f28ffa9bb5f935013
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8555018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b6a155a666ba498c389a4e5ae972315b050a9b7dfcd540dc4d4f1557801f455`

```dockerfile
```

-	Layers:
	-	`sha256:4fc706bb61a33a8340f3c46410bbdb3c1e498297f80d61523142f60f8a8445b0`  
		Last Modified: Wed, 16 Dec 2026 03:07:40 GMT  
		Size: 8.5 MB (8539082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba181b9c0937758938f0b01dc70a2b10a5f4b32113c033b10a96a0c73cadd433`  
		Last Modified: Wed, 16 Dec 2026 03:07:40 GMT  
		Size: 15.9 KB (15936 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:jammy` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:9c04bc7f544908cd14b93cc316edf84d7c8b15256fd5f969bdae0869b6aabc14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1340385641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41b2fc292f057847f4a51216b0f8637f458e2eb08fe0f5f767b0616ed080a29f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:17:38 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:17:38 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:17:38 GMT
RUN export DEBIAN_FRONTEND=noninteractive DEBCONF_NONINTERACTIVE_SEEN=true && apt-get -q update &&     apt-get -q install -y     binutils     git     unzip     gnupg2     libc6-dev     libcurl4-openssl-dev     libedit2     libgcc-11-dev     libpython3-dev     libsqlite3-0     libstdc++-11-dev     libxml2-dev     libz3-dev     pkg-config     python3-lldb-13     tzdata     zlib1g-dev     && rm -r /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:17:38 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:17:38 GMT
ARG SWIFT_PLATFORM=ubuntu22.04
# Wed, 16 Dec 2026 03:17:38 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:17:38 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:17:38 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:17:38 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:18:23 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(dpkg --print-architecture)";     url=;     case "${ARCH_NAME##*-}" in         'amd64')             OS_ARCH_SUFFIX='';             ;;         'arm64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export DEBIAN_FRONTEND=noninteractive     && apt-get -q update && apt-get -q install -y curl && rm -rf /var/lib/apt/lists/*     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz     && apt-get purge --auto-remove -y curl # buildkit
# Wed, 16 Dec 2026 03:18:23 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubuntu22.04 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fca0a667b5796b86ec946c1a81bc258732a5f1c769643879569c598e24b0cc4`  
		Last Modified: Wed, 16 Dec 2026 03:20:51 GMT  
		Size: 172.0 MB (171969976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b9486ead661b61a7e51f0fdedc448b7e3bbf38b7a567821beb7a98e18f1d341`  
		Last Modified: Wed, 16 Dec 2026 03:21:07 GMT  
		Size: 1.1 GB (1140605126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9908b07ee5c92510eb5a3f4987f47e6790b7db2b5a8d46e9534459044480562`  
		Last Modified: Wed, 16 Dec 2026 03:20:45 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:jammy` - unknown; unknown

```console
$ docker pull swift@sha256:9bd8d77fbd66c8b4121a60bb45e6ec4c44e0e698f16f2d41b727cd42643f631f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8550826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6f2f8bfa96124eeef732a0926d1eb1f8988fe0bb6f685b879775de50a0bebab`

```dockerfile
```

-	Layers:
	-	`sha256:9f537175f321491012092283f689f974b31d47f69a8d0e4c7ebaf3a42d750f59`  
		Last Modified: Wed, 16 Dec 2026 03:20:45 GMT  
		Size: 8.5 MB (8534768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e428c07286f533d9def8d0f4b3facd63a13738f53cea3fb5cad5e1ab9f8fe41c`  
		Last Modified: Wed, 16 Dec 2026 03:20:44 GMT  
		Size: 16.1 KB (16058 bytes)  
		MIME: application/vnd.in-toto+json
