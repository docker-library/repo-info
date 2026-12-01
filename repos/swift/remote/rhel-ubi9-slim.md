## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:7b1e55b01c24ae72321cb743f7a986f28bc9e333e7732af6a721efc17d169213
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:23706ed4931ebadea7083f742c2684d001e408de81fe08bb9318458bb247b90b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.7 MB (140681828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22824afa2c5d8c65a05c32042fd9b1108bca06316b906aa4dc7bd7b37efebbf3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 08:49:08 GMT
LABEL io.openshift.tags="base rhel9"
# Tue, 01 Dec 2026 08:49:08 GMT
ENV container oci
# Tue, 01 Dec 2026 08:49:10 GMT
COPY dir:24ea3bbccb8354755e44c8ca6539accc07570bbe6a9673edb3589fdd52a80452 in /      
# Tue, 01 Dec 2026 08:49:10 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 08:49:10 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 08:49:10 GMT
COPY dir:716277f8e9885c9714bc7b8cda24855ca69a439ed5f8fa5c4110bdb5fbc9385c in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 08:49:10 GMT
COPY dir:716277f8e9885c9714bc7b8cda24855ca69a439ed5f8fa5c4110bdb5fbc9385c in /root/buildinfo/      
# Tue, 01 Dec 2026 08:49:11 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T08:48:43Z" "org.opencontainers.image.revision"="a6b19ee006e01329d4a19c437e7de2f41b624de2" "build-date"="2026-12-01T08:48:43Z" "architecture"="x86_64" "vcs-ref"="a6b19ee006e01329d4a19c437e7de2f41b624de2" "vcs-type"="git" "release"="1796114847"org.opencontainers.image.created=2026-12-01T08:48:43Z,org.opencontainers.image.revision=a6b19ee006e01329d4a19c437e7de2f41b624de2
# Tue, 01 Dec 2026 18:44:50 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:50 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:50 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:50 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 01 Dec 2026 18:44:50 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:50 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:50 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:50 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:50 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:e424d973753563fc30aa3163ded73a84f9a8ad7c5f59daab743f54efeec51ccb`  
		Last Modified: Tue, 01 Dec 2026 09:35:09 GMT  
		Size: 80.5 MB (80501204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d6bc36b0629e2fa4e00846e7bc46b74c01df02a7db3d51cf62325f18037f45b`  
		Last Modified: Tue, 01 Dec 2026 18:45:07 GMT  
		Size: 60.2 MB (60180624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:1c39b3509f9a8c2d5b144f0dab682d2455f6ea09017878565e287751f4ba79e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c308e8093cd2ac01ea3442b7a90a7d316de76ffa06774ad2d83630b26c813c6d`

```dockerfile
```

-	Layers:
	-	`sha256:05bbc97036909b53de236c6a6f31fbbbfc1a94332477b4a120407fcfe62f969e`  
		Last Modified: Tue, 01 Dec 2026 18:45:04 GMT  
		Size: 6.4 MB (6392105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2663b3abba597c3027300ef5cf65e57bc333b3c24450d907388597e6ecea6e7`  
		Last Modified: Tue, 01 Dec 2026 18:45:04 GMT  
		Size: 11.5 KB (11482 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:2460a992049c46c752398e7c75d3acf37a8c1ed3c9b18d3fefaa41ab0d25926a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.6 MB (136558373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f176d351a30077cf7b57120058a613badb01fb8f57cc8459644255c0dc8ef94`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 08:51:01 GMT
LABEL io.openshift.tags="base rhel9"
# Tue, 01 Dec 2026 08:51:01 GMT
ENV container oci
# Tue, 01 Dec 2026 08:51:05 GMT
COPY dir:b8ace45d17855feab45a22d26711d3a07baf6599c6cfcd3dfabb68d2ad880554 in /      
# Tue, 01 Dec 2026 08:51:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 08:51:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 08:51:05 GMT
COPY dir:4a102da097961b673d621b2a660ded63ae62e104725242a5e3f70ce0da514f33 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 08:51:06 GMT
COPY dir:4a102da097961b673d621b2a660ded63ae62e104725242a5e3f70ce0da514f33 in /root/buildinfo/      
# Tue, 01 Dec 2026 08:51:07 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T08:50:30Z" "org.opencontainers.image.revision"="a6b19ee006e01329d4a19c437e7de2f41b624de2" "build-date"="2026-12-01T08:50:30Z" "architecture"="aarch64" "vcs-ref"="a6b19ee006e01329d4a19c437e7de2f41b624de2" "vcs-type"="git" "release"="1796114847"org.opencontainers.image.created=2026-12-01T08:50:30Z,org.opencontainers.image.revision=a6b19ee006e01329d4a19c437e7de2f41b624de2
# Tue, 01 Dec 2026 18:44:32 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:32 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:32 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:32 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 01 Dec 2026 18:44:32 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:32 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:32 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:32 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:e27cd3f9b4cdb98584a1e177dc96ea91857cb760f4b5ca492d02e4a9cc9d16b6`  
		Last Modified: Tue, 01 Dec 2026 09:40:12 GMT  
		Size: 78.1 MB (78130970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06fb0db3c3b9561286c7425387f5425882e236fa87308d4d25c63cdff894ff5b`  
		Last Modified: Tue, 01 Dec 2026 18:44:49 GMT  
		Size: 58.4 MB (58427403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f0be2cb8625b5ad87929b2cb9a6d41183dde8428590c26c333ddcccc1ab9c2f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e03cc86b12703ab8f5686a9e8ffb4f5038a807caa4b905b5387d84021a912964`

```dockerfile
```

-	Layers:
	-	`sha256:f3fadb363d41baf26bedd89c07864dd24f2825a10c940c7088c5eb734777ff55`  
		Last Modified: Tue, 01 Dec 2026 18:44:47 GMT  
		Size: 6.4 MB (6387904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bfff7dba9b861f8ec75304016c6e2bfa5f650a72e262b3ec7e6aeee5b6ea935e`  
		Last Modified: Tue, 01 Dec 2026 18:44:47 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
