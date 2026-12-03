## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:ca3aab10a649501052b866f0c78e69df2d23689f77e2ad3555f84930baf829c7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:b2476a806abd2ab81ab650c4f1f26ff17742d9406d4e2aee99f6eca83cecb7a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374087666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8fb83ff1e4a3f3e40636360c9cbe9bcd37f88a73c8fc41f21515ca71aead527`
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
# Wed, 02 Dec 2026 20:04:30 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:04:30 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:04:30 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Wed, 02 Dec 2026 20:04:30 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:04:30 GMT
ARG SWIFT_PLATFORM=ubi10
# Wed, 02 Dec 2026 20:04:30 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:04:30 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:04:30 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:30 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:05:10 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 02 Dec 2026 20:05:10 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:7ff264494134ce4aed4b447751c7699a9679e83933fc0b0c334cd32e932a8ecd`  
		Last Modified: Wed, 02 Dec 2026 04:04:05 GMT  
		Size: 81.3 MB (81285910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1d7520dd34da51550cce0c62a79821d4cdfae2cdf6c9d2f98d633a556cb319f`  
		Last Modified: Wed, 02 Dec 2026 20:07:41 GMT  
		Size: 147.5 MB (147451511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed51a7fa8fedfbdd9779b97649f52f13ea371b41c10e10a20db898d5556f199e`  
		Last Modified: Wed, 02 Dec 2026 20:07:37 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:743c6ad032fe53ebe3024eb95a3a9d75082c06a81a652a03b973c8e7ecfa6394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aaf9ce46d40a19803b5e3c258741fcd7341a2b0370ace29c9909d04c8ea7f4b4`

```dockerfile
```

-	Layers:
	-	`sha256:b35fd3a79f5fe5902dccf895e710d77b69dadda05e06fc5202f754f0e357876b`  
		Last Modified: Wed, 02 Dec 2026 20:07:38 GMT  
		Size: 14.1 MB (14138996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc3ef0806309c3c91376de9022524e332a02dd8eaa468ba17b9147d6c314c3e8`  
		Last Modified: Wed, 02 Dec 2026 20:07:37 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:a515ebdd79551e21a8ce8c6fd79c59578df365ca089da92f81130f962e5baa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352384292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efeb2cc1049e224fa13e39a0fdac862b8f3e43b6e13b73bd391671374d17e7ce`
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
# Wed, 02 Dec 2026 20:03:46 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 02 Dec 2026 20:03:46 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 02 Dec 2026 20:03:46 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Wed, 02 Dec 2026 20:03:46 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 02 Dec 2026 20:03:46 GMT
ARG SWIFT_PLATFORM=ubi10
# Wed, 02 Dec 2026 20:03:46 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 02 Dec 2026 20:03:46 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 02 Dec 2026 20:03:46 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:03:46 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 02 Dec 2026 20:04:25 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 02 Dec 2026 20:04:25 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:a8a3bffe44889ce2305a70ad4c29f7d91b519e4fdbba50bad7e51dc78be06559`  
		Last Modified: Wed, 02 Dec 2026 04:04:54 GMT  
		Size: 78.7 MB (78741571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:796d39fed30e968337fd628745cf7bde36186cb51c61f8ac2b484cebd01391c8`  
		Last Modified: Wed, 02 Dec 2026 20:06:50 GMT  
		Size: 138.8 MB (138812127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f772d7ab72cceb520e5868bb842ef5ab418ab519dcc24867479edc2c0d927f43`  
		Last Modified: Wed, 02 Dec 2026 20:06:46 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:77292d7cc5111a5f45332ecc69674d47c779098bca287345c73c1af6915dfc15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87f29e96200e81058c435e709e5a910c2d06ddc94b43dca9acbc51fa6be0d58b`

```dockerfile
```

-	Layers:
	-	`sha256:f050e54f0f3f615b93830a39f364065c0d92ffc35b8bc529b00713d9d9db070b`  
		Last Modified: Wed, 02 Dec 2026 20:06:47 GMT  
		Size: 14.0 MB (14007562 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff73ed3f8c8c8494b3b4372f5fe9731b67a965bbe2899fb6a9576b442a29e7d9`  
		Last Modified: Wed, 02 Dec 2026 20:06:46 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
