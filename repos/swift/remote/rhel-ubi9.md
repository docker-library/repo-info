## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:96af78dab17156762c28ef1724dab9c1fc7a59c8b32c05ec1a00234c965ac7d5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:edef581dc7dcdc9625ae8e992283af5c394bab5da411db1efd2ae79dc6bdeeeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354301693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09da54325ff10fc4bde7125602780bf589f70da3cb11483e54eb38dedfdbcb58`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL io.openshift.expose-services=""
# Wed, 02 Dec 2026 07:58:41 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 02 Dec 2026 07:58:41 GMT
ENV container oci
# Wed, 02 Dec 2026 07:58:43 GMT
COPY dir:92970251c449b23d23f0e8eedc2a2365fe7aa1591ed010ba4e5291d19f4bcd3d in /      
# Wed, 02 Dec 2026 07:58:43 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 02 Dec 2026 07:58:43 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 07:58:44 GMT
COPY dir:72340b5146fd5dfdb2795aac7ef96336fac937331d393acd1bbdbcb345805c87 in /usr/share/buildinfo/      
# Wed, 02 Dec 2026 07:58:44 GMT
COPY dir:72340b5146fd5dfdb2795aac7ef96336fac937331d393acd1bbdbcb345805c87 in /root/buildinfo/      
# Wed, 02 Dec 2026 07:58:45 GMT
LABEL "org.opencontainers.image.created"="2026-12-02T07:58:01Z" "org.opencontainers.image.revision"="d83c9f09c64831b17d7c5eb2d08151fc168408e0" "build-date"="2026-12-02T07:58:01Z" "architecture"="x86_64" "vcs-ref"="d83c9f09c64831b17d7c5eb2d08151fc168408e0" "vcs-type"="git" "release"="1796198050"org.opencontainers.image.created=2026-12-02T07:58:01Z,org.opencontainers.image.revision=d83c9f09c64831b17d7c5eb2d08151fc168408e0
# Wed, 02 Dec 2026 20:04:13 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:04:13 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:04:13 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_PLATFORM=ubi9
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:13 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:54 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 02 Dec 2026 20:04:54 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:699586ba8ead17e2ba4bc0a18163c43dee142bfcb631dbd8cf99b0af14cbd65d`  
		Last Modified: Wed, 02 Dec 2026 09:41:09 GMT  
		Size: 80.5 MB (80478796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95ff9d9f53c11cd3bc0f0074a6cfd9a83713f1112bfaad5261a2ba0123017dc7`  
		Last Modified: Wed, 02 Dec 2026 20:07:08 GMT  
		Size: 127.0 MB (127043712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2947632217701571724f25a025501afc295923e8e54d68574b6d6a5f001201c5`  
		Last Modified: Fri, 20 Nov 2026 20:11:40 GMT  
		Size: 1.1 GB (1146779012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f3fd256839880d8421b1a6f58f7706a0ba82124b1730b41ecfb07f9821a4202`  
		Last Modified: Wed, 02 Dec 2026 20:07:05 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:708b58d05c13dae67cf79a299e96ee5a7348819664a43853d6ccf3ef19310351
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:397714a03895ed9278ae806f7bff253555379c512ca7865993669cceb3392304`

```dockerfile
```

-	Layers:
	-	`sha256:51d0aa5afda834322ebc4e8813fbd7ac2a654c48911ab5aeed12a70cc4e07685`  
		Last Modified: Wed, 02 Dec 2026 20:07:06 GMT  
		Size: 13.0 MB (12991962 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3371923242b3db7440ce1b79b6e2aab787238430f1f0a253a75bc308a7fe0c5`  
		Last Modified: Wed, 02 Dec 2026 20:07:05 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:b8a9c2f7e55989b067be4d29d5b56fad1158b1651e47d55f39bcd87d44f8b6de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1341940508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf8390e9bab8c93840eb2dbc514c9082c05449f3f11f980439e907654668932c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 02 Dec 2026 08:01:16 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 02 Dec 2026 08:01:16 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL io.openshift.expose-services=""
# Wed, 02 Dec 2026 08:01:17 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 02 Dec 2026 08:01:17 GMT
ENV container oci
# Wed, 02 Dec 2026 08:01:20 GMT
COPY dir:c5775bf8f358538ed85c33782e430f320e36a17160526664376a2067df58ded2 in /      
# Wed, 02 Dec 2026 08:01:21 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 02 Dec 2026 08:01:21 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 08:01:21 GMT
COPY dir:5b914fc0791ed1d15b83635ca445e88cbb64dbf1fdb169144123640e08ef00f5 in /usr/share/buildinfo/      
# Wed, 02 Dec 2026 08:01:21 GMT
COPY dir:5b914fc0791ed1d15b83635ca445e88cbb64dbf1fdb169144123640e08ef00f5 in /root/buildinfo/      
# Wed, 02 Dec 2026 08:01:22 GMT
LABEL "org.opencontainers.image.created"="2026-12-02T08:00:45Z" "org.opencontainers.image.revision"="d83c9f09c64831b17d7c5eb2d08151fc168408e0" "build-date"="2026-12-02T08:00:45Z" "architecture"="aarch64" "vcs-ref"="d83c9f09c64831b17d7c5eb2d08151fc168408e0" "vcs-type"="git" "release"="1796198050"org.opencontainers.image.created=2026-12-02T08:00:45Z,org.opencontainers.image.revision=d83c9f09c64831b17d7c5eb2d08151fc168408e0
# Wed, 02 Dec 2026 20:03:40 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:03:40 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:03:40 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Wed, 02 Dec 2026 20:03:40 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:03:40 GMT
ARG SWIFT_PLATFORM=ubi9
# Wed, 02 Dec 2026 20:03:40 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:03:40 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:03:40 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:03:40 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 02 Dec 2026 20:04:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:3206ddc4667907718cf6f5d72e31cec8dca2e9126d2039803af810ab4ff02b7c`  
		Last Modified: Wed, 02 Dec 2026 09:40:58 GMT  
		Size: 78.2 MB (78203538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7deabe0249c3fcd8e6843dd48c7df759eec616477d1276bbe5188fe689d67d27`  
		Last Modified: Wed, 02 Dec 2026 20:06:42 GMT  
		Size: 120.3 MB (120340003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12de8895f71c5059305d4e7fcc8b5820d730c626de2e269a419b35c439017ac0`  
		Last Modified: Fri, 20 Nov 2026 20:07:44 GMT  
		Size: 1.1 GB (1143396793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c6abc40d568feb6b3a30082178d5cc2828a6eae774e3fb1500a63cd1cf23246`  
		Last Modified: Wed, 02 Dec 2026 20:06:38 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:0716f825cc90b215df7e511ab5d303e61790a6431277fd4e7e194597191ef71f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12879247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7506d180615487e21e5127a07fee65a3c0cacca63a43e33df231395aa3138346`

```dockerfile
```

-	Layers:
	-	`sha256:c228fd4bd159ed6d5a1a4a658cb792f71f23359198f1c7d3707e8e47ee455e62`  
		Last Modified: Wed, 02 Dec 2026 20:06:39 GMT  
		Size: 12.9 MB (12864673 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e423619849e1427f0f446870e7249f65830d70b257bcb8acde4bfd4b6293221`  
		Last Modified: Wed, 02 Dec 2026 20:06:38 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
