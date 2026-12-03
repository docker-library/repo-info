## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:da05f9535ecf6512c1f4d772bd6a723fda2ec796fc3feecdacbc1a8a1b36338e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:c5139c6b954171d33fc30ae2bcd94a2ac83440989ca2a4201fa03832017c1afd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.8 MB (140763563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a27b5c33aa0f1e5d57963671a8c42d07304c01cef3f5e1e5e1338c167f9827b`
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
# Wed, 02 Dec 2026 20:04:39 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:04:39 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:04:39 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:04:39 GMT
ARG SWIFT_PLATFORM=ubi9
# Wed, 02 Dec 2026 20:04:39 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:04:39 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:04:39 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:39 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:699586ba8ead17e2ba4bc0a18163c43dee142bfcb631dbd8cf99b0af14cbd65d`  
		Last Modified: Wed, 02 Dec 2026 09:41:09 GMT  
		Size: 80.5 MB (80478796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3602619694cdb9b8065850022e0053b21d3c5ad566d944217f4e087fbee0b819`  
		Last Modified: Wed, 02 Dec 2026 20:04:57 GMT  
		Size: 60.3 MB (60284767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:62fd8a63404af01d8a820bd2cafdb10612f4b69b2c12bd96696c2f3a3ae40f43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29dc8284e54fa8d5ca25949388aa8d7c92a4d2a18650bd762d65025db634170c`

```dockerfile
```

-	Layers:
	-	`sha256:a142b597f666405ad4f4a352d1063839bbad17bfb181e9a674ddf933c10f544f`  
		Last Modified: Wed, 02 Dec 2026 20:04:55 GMT  
		Size: 6.4 MB (6392109 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c17fa0e7674d5e16df30afde06115a45a70d02663ff93b0e0aabeae042c0fa5b`  
		Last Modified: Wed, 02 Dec 2026 20:04:54 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:63ab484ac3b5bed1f7dd4d82ab1999717c3e54eb6a75d882f3f4f045fd95fd96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.7 MB (136667438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9d395e885c3d95cbd32f82b62e9915b2022c01ef04d851f964a261e61ed2e5c`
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
# Wed, 02 Dec 2026 20:04:04 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:04:04 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:04:04 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:04:04 GMT
ARG SWIFT_PLATFORM=ubi9
# Wed, 02 Dec 2026 20:04:04 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:04:04 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:04:04 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:04 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:04 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:3206ddc4667907718cf6f5d72e31cec8dca2e9126d2039803af810ab4ff02b7c`  
		Last Modified: Wed, 02 Dec 2026 09:40:58 GMT  
		Size: 78.2 MB (78203538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15016102ace4a34d6ce73120ae62ba2dc94240fd7f1831175ae8e3bd72b4a95d`  
		Last Modified: Wed, 02 Dec 2026 20:04:20 GMT  
		Size: 58.5 MB (58463900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:4692c1c0b6aadb82f3033ecb5d7deb35ea10cce6daf5cf5e20a207960a34a360
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4e428e9b6875a94a104c40fe94c5dfa679ed7e1f6d7e73fa0e71f5073601532`

```dockerfile
```

-	Layers:
	-	`sha256:408ea2a62b59d116cc546c68fea0d40eb309838c2a45d812db26efeb4ef91441`  
		Last Modified: Wed, 02 Dec 2026 20:04:18 GMT  
		Size: 6.4 MB (6387908 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33151305dea529448974d5ab763af5abd8bf842a8c6bc70817c8fc20dd0962a3`  
		Last Modified: Wed, 02 Dec 2026 20:04:18 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
