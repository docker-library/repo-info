## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:14a3584f1b6f9ea78e95c98db8c03b684884899fc6c9423f55847f6aa0f4339a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:926217dcc86c3ed0d64a14c2642bc8fe6899d90abc3059703142be2d23782713
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144488866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41628d29e183976392b35322110681b63dc8f043e57d9a4bdcb7164a28d82326`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 02 Dec 2026 00:42:30 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL io.openshift.expose-services=""
# Wed, 02 Dec 2026 00:42:31 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 02 Dec 2026 00:42:31 GMT
ENV container oci
# Wed, 02 Dec 2026 00:42:32 GMT
COPY dir:57f57db1862d7d6793bb71627112b237c48dbb0f5b4351ea4180209930c7a88d in /      
# Wed, 02 Dec 2026 00:42:33 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 02 Dec 2026 00:42:33 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 00:42:33 GMT
COPY dir:215d172ebfc6c8a412e9010a77b279a9cd945fabdeea5d20b4f7b6c5201382da in /usr/share/buildinfo/      
# Wed, 02 Dec 2026 00:42:33 GMT
COPY dir:215d172ebfc6c8a412e9010a77b279a9cd945fabdeea5d20b4f7b6c5201382da in /root/buildinfo/      
# Wed, 02 Dec 2026 00:42:34 GMT
LABEL "org.opencontainers.image.created"="2026-12-02T00:42:02Z" "org.opencontainers.image.revision"="cea23e82d35f9ea2d6c72d8be5fca4d4916c899a" "build-date"="2026-12-02T00:42:02Z" "architecture"="x86_64" "vcs-ref"="cea23e82d35f9ea2d6c72d8be5fca4d4916c899a" "vcs-type"="git" "release"="1796171997"org.opencontainers.image.created=2026-12-02T00:42:02Z,org.opencontainers.image.revision=cea23e82d35f9ea2d6c72d8be5fca4d4916c899a
# Wed, 02 Dec 2026 20:05:07 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:05:07 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:05:07 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:05:07 GMT
ARG SWIFT_PLATFORM=ubi10
# Wed, 02 Dec 2026 20:05:07 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:05:07 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:05:07 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:05:07 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:05:07 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:7ff264494134ce4aed4b447751c7699a9679e83933fc0b0c334cd32e932a8ecd`  
		Last Modified: Wed, 02 Dec 2026 04:04:05 GMT  
		Size: 81.3 MB (81285910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c23384d9f0a45ea65788a09ce0838f4dd451723c25ba7a4e390410df3d43cb0`  
		Last Modified: Wed, 02 Dec 2026 20:05:25 GMT  
		Size: 63.2 MB (63202956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:e7c4aa00d2084c7da070053694cc27a9c0573ef020f7f5d3426fe7ebbdaeae95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2fc3df90d7d1e538388ab3a33f340aa4f02e6ee431d058bd3e79ade8b5a071d`

```dockerfile
```

-	Layers:
	-	`sha256:b299ce4f2d8f844021b0c9f58326db2e06f494670bd1c5b73d39988bd35cf9b7`  
		Last Modified: Wed, 02 Dec 2026 20:05:22 GMT  
		Size: 5.9 MB (5943218 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef75026bca27784d0cf17b32ebba62021c70d9ebfe08c01246d64e4af6610ebc`  
		Last Modified: Wed, 02 Dec 2026 20:05:22 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:93a1b8e574a0db11cfb1d2b8540172f058573f19c6aaa97c0b1cb7ad682d7d69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.0 MB (141022594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d146549bf89cfc919d28184614371da2943d3250b7393e4d4d960061d7ecaac`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL io.openshift.expose-services=""
# Wed, 02 Dec 2026 00:46:20 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 02 Dec 2026 00:46:20 GMT
ENV container oci
# Wed, 02 Dec 2026 00:46:24 GMT
COPY dir:bb9833babe6a91bb155ee815e64bf5d343676c16778bc9943c5712ce8d0a7c58 in /      
# Wed, 02 Dec 2026 00:46:24 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 02 Dec 2026 00:46:24 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 00:46:24 GMT
COPY dir:fce0c3d8c9ca2abf5e9211c2420219a05fe13080d4392a7d29f2d83daad3d7b8 in /usr/share/buildinfo/      
# Wed, 02 Dec 2026 00:46:25 GMT
COPY dir:fce0c3d8c9ca2abf5e9211c2420219a05fe13080d4392a7d29f2d83daad3d7b8 in /root/buildinfo/      
# Wed, 02 Dec 2026 00:46:26 GMT
LABEL "org.opencontainers.image.created"="2026-12-02T00:45:45Z" "org.opencontainers.image.revision"="cea23e82d35f9ea2d6c72d8be5fca4d4916c899a" "build-date"="2026-12-02T00:45:45Z" "architecture"="aarch64" "vcs-ref"="cea23e82d35f9ea2d6c72d8be5fca4d4916c899a" "vcs-type"="git" "release"="1796171997"org.opencontainers.image.created=2026-12-02T00:45:45Z,org.opencontainers.image.revision=cea23e82d35f9ea2d6c72d8be5fca4d4916c899a
# Wed, 02 Dec 2026 20:04:13 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:04:13 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_PLATFORM=ubi10
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:04:13 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:13 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:13 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:a8a3bffe44889ce2305a70ad4c29f7d91b519e4fdbba50bad7e51dc78be06559`  
		Last Modified: Wed, 02 Dec 2026 04:04:54 GMT  
		Size: 78.7 MB (78741571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91f226251d92a344dde7dc2ce53dfa4bb9146de00bc2e11b66b82950c3f767f7`  
		Last Modified: Wed, 02 Dec 2026 20:04:32 GMT  
		Size: 62.3 MB (62281023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f97f61399cc1cdd1288e2ff982acf10c4202fe4630bc006de2c5445d7f54f460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee65a25e500fffd9b930d8c4e1504c23d1741105fb6f199f1dddfc4f6a0fa835`

```dockerfile
```

-	Layers:
	-	`sha256:d0bc1131f41c9722d34d42691774d8097c57746281b59e0c595bdfc9b7140140`  
		Last Modified: Wed, 02 Dec 2026 20:04:29 GMT  
		Size: 5.9 MB (5939620 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87dd9364e347af16289bb9b2035c1afb38ee0b5e64b7f6855846d72cb69b813e`  
		Last Modified: Wed, 02 Dec 2026 20:04:29 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
