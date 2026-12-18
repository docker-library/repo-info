## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:42647444815a3599d24d613e93691218d24362bad8ae749c6e8e60be15d1814d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:9bf5972a6a933607a3000a6daa39dafb3575ac7028ebb7ed977d09ce8dcba5a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.8 MB (140754524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8041cd2b29cccb60644df8959729a6ada14c087ff3310f5e9bad009cef438c7d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:30:13 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Thu, 17 Dec 2026 08:30:14 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:30:14 GMT
LABEL io.openshift.tags="base rhel9"
# Thu, 17 Dec 2026 08:30:14 GMT
ENV container oci
# Thu, 17 Dec 2026 08:30:15 GMT
COPY dir:b46a7b3d9823963b9943d935dd76450c2efa86e44f67c3747af802c8fc54f01f in /      
# Thu, 17 Dec 2026 08:30:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:30:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:30:16 GMT
COPY dir:7b3e5ce153c7f840ad6230d65e9f82e498d3e13ba892d9395c9b4c79de4cca09 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:30:16 GMT
COPY dir:7b3e5ce153c7f840ad6230d65e9f82e498d3e13ba892d9395c9b4c79de4cca09 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:30:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:29:46Z" "org.opencontainers.image.revision"="e1f818f2d60b33ff4f6a972da7551a1214200bc9" "build-date"="2026-12-17T08:29:46Z" "architecture"="x86_64" "vcs-ref"="e1f818f2d60b33ff4f6a972da7551a1214200bc9" "vcs-type"="git" "release"="1797496107"org.opencontainers.image.created=2026-12-17T08:29:46Z,org.opencontainers.image.revision=e1f818f2d60b33ff4f6a972da7551a1214200bc9
# Fri, 18 Dec 2026 21:31:57 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:31:57 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:31:57 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:31:57 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 18 Dec 2026 21:31:57 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:31:57 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:31:57 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:57 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:57 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:085bfb84b4ea37c983c86012e2fdd1924622c1624b8ad5560fbe87559ba7210f`  
		Last Modified: Thu, 17 Dec 2026 09:32:43 GMT  
		Size: 80.5 MB (80504759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da0600997a1f17fe3f801b362716e9c09159099d92044fbe7c7843268bcdabcd`  
		Last Modified: Fri, 18 Dec 2026 21:32:13 GMT  
		Size: 60.2 MB (60249765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:11cd5e51fc3079e18a6a840639052c21ecaca3978aae356baf58317fc8ecae50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.5 MB (6480563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98f48d5a716052aae913eac5a24c54917d00e9b7c80c06307faedd64ca72eec2`

```dockerfile
```

-	Layers:
	-	`sha256:6d4fe77d2137be0dee7bf8fb82f84b5031afc65cf1417e7d84c5a8138cdc30ad`  
		Last Modified: Fri, 18 Dec 2026 21:32:11 GMT  
		Size: 6.5 MB (6469079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:35a4a2a6a81c45338359fc702e221c912fe73c207a112855b1378603fb07c175`  
		Last Modified: Fri, 18 Dec 2026 21:32:11 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:b318265f40da1f661e61717ab9604c35f48b8398ee0cde1ae8ccc0b1cee782bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.7 MB (136659434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc6479eaba6ffd769b5eb6ef6c7a7cd82027e28775c79b2a35b5604f88415d12`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 08:32:14 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:32:14 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:32:14 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:32:14 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:32:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:32:15 GMT
LABEL io.openshift.tags="base rhel9"
# Thu, 17 Dec 2026 08:32:15 GMT
ENV container oci
# Thu, 17 Dec 2026 08:32:18 GMT
COPY dir:768e925a3b572ae3e2f1c784f01a6e223ae6ad715547654d68bd9a04b0bab061 in /      
# Thu, 17 Dec 2026 08:32:18 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:32:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:32:19 GMT
COPY dir:6dbcb625c315978e7c7b1b5f30b03ace6f09f7a9597e6ccfda4278a95b74ca35 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:32:19 GMT
COPY dir:6dbcb625c315978e7c7b1b5f30b03ace6f09f7a9597e6ccfda4278a95b74ca35 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:32:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:31:38Z" "org.opencontainers.image.revision"="e1f818f2d60b33ff4f6a972da7551a1214200bc9" "build-date"="2026-12-17T08:31:38Z" "architecture"="aarch64" "vcs-ref"="e1f818f2d60b33ff4f6a972da7551a1214200bc9" "vcs-type"="git" "release"="1797496107"org.opencontainers.image.created=2026-12-17T08:31:38Z,org.opencontainers.image.revision=e1f818f2d60b33ff4f6a972da7551a1214200bc9
# Fri, 18 Dec 2026 21:30:59 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:30:59 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:30:59 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:30:59 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 18 Dec 2026 21:30:59 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:30:59 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:30:59 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:30:59 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:30:59 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:8ba7e4041aa056082c4bf07fe0deff0cc4376eb35d35100650e3a5d62894c5fa`  
		Last Modified: Thu, 17 Dec 2026 09:31:45 GMT  
		Size: 78.2 MB (78178277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4c120aa5dd8be370767fdca424b4e8ee76c0f982af0265a729cd91922481a35`  
		Last Modified: Fri, 18 Dec 2026 21:31:15 GMT  
		Size: 58.5 MB (58481157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:09c2439ff9bfe8a9078636c478baa8efbf4208f9e21fb9d018c5dba9d50f44a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.5 MB (6476448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a2869eff736bd9c43c82170a6bb8064518bea4649f43015e6955b9278fa4a50`

```dockerfile
```

-	Layers:
	-	`sha256:15a514e67bf07e8450e35c13cb28c155bce356b1c713b068515021cdf615fac1`  
		Last Modified: Fri, 18 Dec 2026 21:31:13 GMT  
		Size: 6.5 MB (6464878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4679cfff5af41bb64bc77f72ffc4be40852214792f711080ceb8ddf42727fefa`  
		Last Modified: Fri, 18 Dec 2026 21:31:13 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
