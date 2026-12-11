## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:99909a804ade07c75f074511c2e15cae136739700f667af90d7a8c096d283335
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:da7adbdbb7c26cb1043c2ff8fef82b1e29d102bd48d49944c1dce4fa06b17f1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144501031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbe9eef62ca742b0729f7c3273153ba538b31bb34206b3fdbcc028ab8121c1b6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 10 Dec 2026 06:32:33 GMT
ENV container oci
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:c3ec7b337f1beb15d62e1fcd35b30ea8d43a2f01de3679aa252668ba8f590d7e in /      
# Thu, 10 Dec 2026 06:32:35 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:32:35 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:fefaa5ffe51469207426877401de934ad33f614bfc4f51fd17ff452623fedb8e in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:fefaa5ffe51469207426877401de934ad33f614bfc4f51fd17ff452623fedb8e in /root/buildinfo/      
# Thu, 10 Dec 2026 06:32:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:32:05Z" "org.opencontainers.image.revision"="b541709e64794f713497801fa5d12b2bc093db87" "build-date"="2026-12-10T06:32:05Z" "architecture"="x86_64" "vcs-ref"="b541709e64794f713497801fa5d12b2bc093db87" "vcs-type"="git" "release"="1796883846"org.opencontainers.image.created=2026-12-10T06:32:05Z,org.opencontainers.image.revision=b541709e64794f713497801fa5d12b2bc093db87
# Fri, 11 Dec 2026 00:33:45 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:33:45 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:33:45 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:33:45 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 11 Dec 2026 00:33:45 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:33:45 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:33:45 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:45 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:45 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:8c2f7db41e930a1dcefcb2f0734552a317a833787ece5d0a228020f142ed68b6`  
		Last Modified: Thu, 10 Dec 2026 09:13:35 GMT  
		Size: 81.3 MB (81291193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92e08ba85ba6dd9c5543c4c3b73180167242fdc1002baf4886d0143acc71a1fc`  
		Last Modified: Fri, 11 Dec 2026 00:34:04 GMT  
		Size: 63.2 MB (63209838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:7645b5e52a6dab11f838c6aef79e173c3b52a21fe7fc32a574675577606f34ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86f087b27650079eb4d619cb4ff013537c51c4961cfe67cd96b35f9fc37d4937`

```dockerfile
```

-	Layers:
	-	`sha256:533e7a251cd78a8e0701feeffa4e4f356aad8d3c543e3e2cf501522d47c98505`  
		Last Modified: Fri, 11 Dec 2026 00:34:01 GMT  
		Size: 5.9 MB (5943252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3822e9ca37760b1aaeb0d400c9c5744c161c16addeed01b733380e58add19186`  
		Last Modified: Fri, 11 Dec 2026 00:34:00 GMT  
		Size: 11.7 KB (11719 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:962e984a08210e706cc37632640070768e48e98c6de055f4c76e7bfc979ed997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141072382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80ce201fc5af730bba17e6225ddaf3ef974a2d00274cc129582009feee7fa929`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 10 Dec 2026 06:34:13 GMT
ENV container oci
# Thu, 10 Dec 2026 06:34:16 GMT
COPY dir:41ae965fd5baa63ce00ee82869cc89931e262e7e215b79f5e1fdee4474f1abd6 in /      
# Thu, 10 Dec 2026 06:34:16 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:34:16 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:34:17 GMT
COPY dir:ba7c2718ce32e2889dd00f19380276089dc6ef6b6bc83cf764bce68d26a8f009 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:34:17 GMT
COPY dir:ba7c2718ce32e2889dd00f19380276089dc6ef6b6bc83cf764bce68d26a8f009 in /root/buildinfo/      
# Thu, 10 Dec 2026 06:34:18 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:33:35Z" "org.opencontainers.image.revision"="b541709e64794f713497801fa5d12b2bc093db87" "build-date"="2026-12-10T06:33:35Z" "architecture"="aarch64" "vcs-ref"="b541709e64794f713497801fa5d12b2bc093db87" "vcs-type"="git" "release"="1796883846"org.opencontainers.image.created=2026-12-10T06:33:35Z,org.opencontainers.image.revision=b541709e64794f713497801fa5d12b2bc093db87
# Fri, 11 Dec 2026 00:33:00 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:33:00 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:33:00 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:33:00 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 11 Dec 2026 00:33:00 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:33:00 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:33:00 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:00 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:00 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:f8824b51981e33cdf336202ac82b4fdd54b194c0405b84699cf1f661a59f74e2`  
		Last Modified: Thu, 10 Dec 2026 09:13:35 GMT  
		Size: 78.8 MB (78791312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0797448e2ca4bcdaa90081729cf25d960bae42983b9a08216f20da8e1bf329e`  
		Last Modified: Fri, 11 Dec 2026 00:33:19 GMT  
		Size: 62.3 MB (62281070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:fefcb579d874ba719c1c440c74bf79998e5b0f8a9c250cf3b15fc2f86b22a5b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951459 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69e6559cfe84c01750fc4a2ef1639ad5e7db882cde997ea8419b7fd662ae7642`

```dockerfile
```

-	Layers:
	-	`sha256:0f6308f1ce9380ec7989c391384651417c839f4c6c2b96349d7a9264dc563108`  
		Last Modified: Fri, 11 Dec 2026 00:33:16 GMT  
		Size: 5.9 MB (5939654 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ef223bfe4105093e67e4649f8e6b2754e2fd24e2a5f039fb8cafce2e0f69ca1`  
		Last Modified: Fri, 11 Dec 2026 00:33:16 GMT  
		Size: 11.8 KB (11805 bytes)  
		MIME: application/vnd.in-toto+json
