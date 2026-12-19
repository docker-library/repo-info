## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:111e7e0f087024d5c00f2fe40aab0bd2623ab106db61df31fa6e10c9900300e5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:1a278c192922bcdb2ae5a44cb194c16d4af424189d32a93d7ad5982200a6b69a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354604134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8d02c3b5b73ebc0b9f20971621817da5dcde8fd8cbb9e1fc06fd1b9713f1882`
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
# Fri, 18 Dec 2026 21:31:29 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:31:29 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:31:29 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 18 Dec 2026 21:31:29 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:31:29 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 18 Dec 2026 21:31:29 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:31:29 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:31:29 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:29 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:32:09 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 18 Dec 2026 21:32:09 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:085bfb84b4ea37c983c86012e2fdd1924622c1624b8ad5560fbe87559ba7210f`  
		Last Modified: Thu, 17 Dec 2026 09:32:43 GMT  
		Size: 80.5 MB (80504759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cc06af9bb192fd46ee1fe9ba47972a46f0316e004d34cc42af0dff898dc97da`  
		Last Modified: Fri, 18 Dec 2026 21:34:28 GMT  
		Size: 127.0 MB (127016788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d148022d3d29742d8342b86ae596357ab3c0a78d59713703dd7a97122bf6c08`  
		Last Modified: Tue, 15 Dec 2026 19:13:42 GMT  
		Size: 1.1 GB (1147082413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa521dbcd3b85302b2e338e6039ec8a09da69edf75034929cb25f7631e28a74b`  
		Last Modified: Fri, 18 Dec 2026 21:34:25 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:9b7ea52431a39aee27724f9a5a8ef89224aad859c6be985a05a4722cb8cfa5f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13131713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad0a3f881d49eee9daac3f27070d06e236153b00412ff4c0d215dd2a634a59fc`

```dockerfile
```

-	Layers:
	-	`sha256:749e770915220ec4cab9d32e7eaf2c30abd37444d5446e8053d732ea95fe7821`  
		Last Modified: Fri, 18 Dec 2026 21:34:26 GMT  
		Size: 13.1 MB (13117255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b3543def35d708ee1a378a7883962c745012cacf483079aafe7d0fae4230e34`  
		Last Modified: Fri, 18 Dec 2026 21:34:25 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:9e68c418be7f579170109cd4c4177f833252f18ac53c1870c426c42837e5a28b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1342215510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76a996dcca27612582256dae85d9fdab4cdb92deabf65328ac10c543f34770ef`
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
# Fri, 18 Dec 2026 21:29:41 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:29:41 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:29:41 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 18 Dec 2026 21:29:41 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:29:41 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 18 Dec 2026 21:29:41 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:29:41 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:29:41 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:29:41 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:30:27 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 18 Dec 2026 21:30:27 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:8ba7e4041aa056082c4bf07fe0deff0cc4376eb35d35100650e3a5d62894c5fa`  
		Last Modified: Thu, 17 Dec 2026 09:31:45 GMT  
		Size: 78.2 MB (78178277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e50312f1f55baf9a5c89172c8d0a72c790c58730396151d5cf79e70bee6020b6`  
		Last Modified: Fri, 18 Dec 2026 21:32:48 GMT  
		Size: 120.4 MB (120351008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b49385ea5536bc82d4f546e4d6d87ef2745a3dd9fb1e3325e4d9c7c404d7598d`  
		Last Modified: Tue, 15 Dec 2026 19:13:27 GMT  
		Size: 1.1 GB (1143686050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0e9623bd2ac93c65fb500169ff574262ef2fec663016ba334db8319d9aba785`  
		Last Modified: Fri, 18 Dec 2026 21:32:45 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:0a22aa6860afaae414a4f9db1f332c56704798327961c0720aefd01cbfa182e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13005430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30455aaa13103e101823fa4bdfbc665c0101c7f860a8abfe16cf460d094f2f26`

```dockerfile
```

-	Layers:
	-	`sha256:ef6bdf17166521d5ac3bc8901170cbac5753b46212f64240f2f4897825010a5c`  
		Last Modified: Fri, 18 Dec 2026 21:32:46 GMT  
		Size: 13.0 MB (12990856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c098dfb8409a2b6899a7db075e43d64d9fcc859b0af417f444b98e0f0bfd3567`  
		Last Modified: Fri, 18 Dec 2026 21:32:45 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
