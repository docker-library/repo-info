## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:bb717c7c76e34aaa0b3753e5f1a1cbf96bcc164a23162d0e2cb5236b06c13762
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:2972194dae5294c5538877ec52ca8c55ba274d83f549a7889d83e8ea9b843d4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.7 MB (140699949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93a4b1ff2333be53c5a6416c0155f3705709b786974010fdf894ede5de33df4a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.openshift.tags="base rhel9"
# Mon, 14 Dec 2026 09:02:57 GMT
ENV container oci
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:8394b92bea8670f13e1dd7e12cd19b8472c6935e4a2edb608331a4e77aaee02a in /      
# Mon, 14 Dec 2026 09:02:59 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:02:59 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:7a85dd6949b76dacfd45e19aae13554e2b24a915d03869627d8f0381bcdbb547 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:7a85dd6949b76dacfd45e19aae13554e2b24a915d03869627d8f0381bcdbb547 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:03:00 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:02:18Z" "org.opencontainers.image.revision"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "build-date"="2026-12-14T09:02:18Z" "architecture"="x86_64" "vcs-ref"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "vcs-type"="git" "release"="1797238858"org.opencontainers.image.created=2026-12-14T09:02:18Z,org.opencontainers.image.revision=52127d5fd99f5b79deb18dbe290639bacaaf5981
# Tue, 15 Dec 2026 19:10:30 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:30 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:30 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:30 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 15 Dec 2026 19:10:30 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:30 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:30 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:30 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:30 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:ceeb9592324c6ecbc2f33fa70ea8c88d6e542bdb2011820509756864b55d1149`  
		Last Modified: Mon, 14 Dec 2026 09:57:39 GMT  
		Size: 80.5 MB (80451828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3334e953cdcf37a5651ab44cbaad8adae41e516644d774715c73e22b7c4b2782`  
		Last Modified: Tue, 15 Dec 2026 19:10:44 GMT  
		Size: 60.2 MB (60248121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:7735f35e6d959514753365c513478bf99d3cf09d943e413b0159384c97ea5635
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca6038a417addeeeb4a1a30504ea5cbd5fc18f3d6a508b50d6a86725ef04f673`

```dockerfile
```

-	Layers:
	-	`sha256:eb48b8c2acccc993199c81a804afaa6b31957003a599318b114abcfe5aab33f1`  
		Last Modified: Tue, 15 Dec 2026 19:10:43 GMT  
		Size: 6.4 MB (6392175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c76b9e3041e81357e7d401ba75bd99e28510f5b419862d5cf5ae77605404ae1`  
		Last Modified: Tue, 15 Dec 2026 19:10:42 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:b758cf4af27d0f4cfd1f49931c6fe5e173b6f3ab4e68ba8c70ff3237cae313d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.7 MB (136657773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9d648666fd5c86e2db4b64d7b69716043456aef80691f042452c97496cf9a58`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.openshift.tags="base rhel9"
# Mon, 14 Dec 2026 09:04:43 GMT
ENV container oci
# Mon, 14 Dec 2026 09:04:47 GMT
COPY dir:e4fce8f030ebe970f581faf478c053f01fe345d9745b8a4cc6555962e0a40fa1 in /      
# Mon, 14 Dec 2026 09:04:47 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:04:47 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:04:47 GMT
COPY dir:48ed0a46f632b3d43fea3d04db1bb6b30e8f784689c9b554bd3fb74cdc47f0eb in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:04:48 GMT
COPY dir:48ed0a46f632b3d43fea3d04db1bb6b30e8f784689c9b554bd3fb74cdc47f0eb in /root/buildinfo/      
# Mon, 14 Dec 2026 09:04:49 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:04:06Z" "org.opencontainers.image.revision"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "build-date"="2026-12-14T09:04:06Z" "architecture"="aarch64" "vcs-ref"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "vcs-type"="git" "release"="1797238858"org.opencontainers.image.created=2026-12-14T09:04:06Z,org.opencontainers.image.revision=52127d5fd99f5b79deb18dbe290639bacaaf5981
# Tue, 15 Dec 2026 19:10:48 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:48 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:48 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:48 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 15 Dec 2026 19:10:48 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:48 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:48 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:48 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:5ca4fbf44a1b09ca35e86039ec5cd5de43c3858d328aaa54ecc81142666b2b5d`  
		Last Modified: Mon, 14 Dec 2026 10:11:36 GMT  
		Size: 78.2 MB (78176486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:106ec7eeeda323351d2da3a52a32dc0af79949ee0651f3b33e634a01ac6b22d7`  
		Last Modified: Tue, 15 Dec 2026 19:11:04 GMT  
		Size: 58.5 MB (58481287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:af8bdb6a438a72ee21f136d9296e9b152648bd03fb47331f24c2b4c1ffdadb3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af82b18a70de2177541c1903405ef88d397c21c48e0efc8c177fe6b0db11bd3`

```dockerfile
```

-	Layers:
	-	`sha256:826ac9d350c0a6ad3c8d92476265209978459e87c8d59b1b1e071dbc8c18e241`  
		Last Modified: Tue, 15 Dec 2026 19:11:03 GMT  
		Size: 6.4 MB (6387974 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178132ce4045274f27b02a9d16c93eea8e700b2f7785a201fe6daf2d627266bf`  
		Last Modified: Tue, 15 Dec 2026 19:11:02 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
