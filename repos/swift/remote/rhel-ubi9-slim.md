## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:aa18a504cdfbfdeb9830d8965c7c8643af88f9058febbdd429047cd67432a31f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:13524ff6cd49bc75ed370326e4d9d98072502693eef9777f68c422ba6c4ec7d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.8 MB (140760089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86d8a1d78269331bdd5dcd2e5fc5835bc92230b18b894fa470a3f52b1caee864`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 09 Dec 2026 08:56:10 GMT
ENV container oci
# Wed, 09 Dec 2026 08:56:11 GMT
COPY dir:f7bc41c1d8ca7bc59a19a3bef9bc41d81117d31158aad3d0f45f98e5e8d92b8e in /      
# Wed, 09 Dec 2026 08:56:12 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 08:56:12 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 08:56:12 GMT
COPY dir:964559cb3fe7eb61026795d950ccc97177cf6c14951111ae8819504d98b547ba in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 08:56:12 GMT
COPY dir:964559cb3fe7eb61026795d950ccc97177cf6c14951111ae8819504d98b547ba in /root/buildinfo/      
# Wed, 09 Dec 2026 08:56:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T08:55:41Z" "org.opencontainers.image.revision"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "build-date"="2026-12-09T08:55:41Z" "architecture"="x86_64" "vcs-ref"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "vcs-type"="git" "release"="1796806372"org.opencontainers.image.created=2026-12-09T08:55:41Z,org.opencontainers.image.revision=c189ba4d84640498dcd827e5c4d0e9f90744893a
# Thu, 10 Dec 2026 00:28:12 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:28:12 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:28:12 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:28:12 GMT
ARG SWIFT_PLATFORM=ubi9
# Thu, 10 Dec 2026 00:28:12 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:28:12 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:28:12 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:12 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:12 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4ea09f75c05f04e70109269ce1e70045919abc9db0563e08d38d06cce7569278`  
		Last Modified: Wed, 09 Dec 2026 12:56:25 GMT  
		Size: 80.5 MB (80507495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef8791b05a77bccc6ba629a1ad4f5827427efab6da9250134ee69c07ef7139b5`  
		Last Modified: Thu, 10 Dec 2026 00:28:28 GMT  
		Size: 60.3 MB (60252594 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:fd19c919b32ec2b9497f8bddcb0e1d3b63cde4409c2d1e7a7ca77423169bb062
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2046029f5156cf4488b05b210a973d048f2a0bc8ded49b30825dc5a34b9b622d`

```dockerfile
```

-	Layers:
	-	`sha256:7ed635f57bb39b1e7d27cd0d30dc6d7ee2f945e3ea9ca5928173aac537e9d9eb`  
		Last Modified: Thu, 10 Dec 2026 00:28:26 GMT  
		Size: 6.4 MB (6392149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:191e122de1f6ec63efd902cab15794d240906aa5c0ed6db1cb94dff9628f9279`  
		Last Modified: Thu, 10 Dec 2026 00:28:25 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:cc67ebbc32b51b10141264a362b5e97558bd09f1aef436dd3fa3260a8a384f65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.7 MB (136693995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa9c1fb714f13eb86abf86935db943b28cea1fc30ea985186be87ea2f052da1f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 09 Dec 2026 08:57:09 GMT
ENV container oci
# Wed, 09 Dec 2026 08:57:12 GMT
COPY dir:623e90bacb8a57aa71e11dfa25743346cc957664a8d4d29e3adae3e90c9239f5 in /      
# Wed, 09 Dec 2026 08:57:13 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 08:57:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 08:57:13 GMT
COPY dir:96ee0f6d2688350d0c8a2d950fee51664a1e20e8bed44bade3d3e955d4743934 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 08:57:14 GMT
COPY dir:96ee0f6d2688350d0c8a2d950fee51664a1e20e8bed44bade3d3e955d4743934 in /root/buildinfo/      
# Wed, 09 Dec 2026 08:57:15 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T08:56:32Z" "org.opencontainers.image.revision"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "build-date"="2026-12-09T08:56:32Z" "architecture"="aarch64" "vcs-ref"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "vcs-type"="git" "release"="1796806372"org.opencontainers.image.created=2026-12-09T08:56:32Z,org.opencontainers.image.revision=c189ba4d84640498dcd827e5c4d0e9f90744893a
# Thu, 10 Dec 2026 00:27:41 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:27:41 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:27:41 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:27:41 GMT
ARG SWIFT_PLATFORM=ubi9
# Thu, 10 Dec 2026 00:27:41 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:27:41 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:27:41 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:41 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:41 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:c9b96d331f2b2397fa268a9cdc0b9fa8c6f6d02b6379040dd362b89e59797b3e`  
		Last Modified: Wed, 09 Dec 2026 12:53:31 GMT  
		Size: 78.2 MB (78227357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d0558e3a7aa838198a5f6ac87e1b9f990ed16b9b206e01d3329026f649b87e9`  
		Last Modified: Thu, 10 Dec 2026 00:27:58 GMT  
		Size: 58.5 MB (58466638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:e68744fb8973c3411210d1545f29ad43556381e5737dc6e07d7ffd69077aac3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da31c01654d7bc3d04289d78600a880b185e3b94d9f246aefb513b93746eda85`

```dockerfile
```

-	Layers:
	-	`sha256:2bf09caaf0ae8840d69103f1bbb6e4279781c45638831190a2a9e730bff2594c`  
		Last Modified: Thu, 10 Dec 2026 00:27:56 GMT  
		Size: 6.4 MB (6387948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b4273aec0cf1245c312d858916936eb8ffbf90acaaea173c92b8b9372749c6f`  
		Last Modified: Thu, 10 Dec 2026 00:27:55 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
