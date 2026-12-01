## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:489702e7ac4db39b2875c984baaa7c755f8eec120800fdb91e7baa38b40dff77
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:c08dd0aac317c8afadcf397296655321634ff9fc3c4a844e7866ce8eb90fbd56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1363432829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:494654b436149289e1f641755860516eff11ad280a82da766c9f9f98135ed6a9`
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
# Tue, 01 Dec 2026 18:44:28 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:28 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:28 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 01 Dec 2026 18:44:28 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:28 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 01 Dec 2026 18:44:28 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:28 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:28 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:28 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:45:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 01 Dec 2026 18:45:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:e424d973753563fc30aa3163ded73a84f9a8ad7c5f59daab743f54efeec51ccb`  
		Last Modified: Tue, 01 Dec 2026 09:35:09 GMT  
		Size: 80.5 MB (80501204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5cd1f79a352b42d80b68351b7e29543220831a0d02ede38c91b893a0820549e`  
		Last Modified: Tue, 01 Dec 2026 18:47:24 GMT  
		Size: 136.2 MB (136152439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2947632217701571724f25a025501afc295923e8e54d68574b6d6a5f001201c5`  
		Last Modified: Fri, 20 Nov 2026 20:11:40 GMT  
		Size: 1.1 GB (1146779012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82cfec4c78f2a2adb447b6d2dd569f8ff78cb81695a04421440b0e9e2a89745`  
		Last Modified: Tue, 01 Dec 2026 18:47:21 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:fe7811c73522de7b7da42f9e2d9c788ea80151dbcaee6c8e0bcf9b8fd9cbd37d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13009576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f68a2c597ab39b429720bae092dda6abfa484fcdaa759a26ad231229a97c0831`

```dockerfile
```

-	Layers:
	-	`sha256:4f3f606c89234f1ae61faa0a47b63e3532594ac64381a91a2e11812d3d9dfe6c`  
		Last Modified: Tue, 01 Dec 2026 18:47:22 GMT  
		Size: 13.0 MB (12995118 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a527dff90983ccdd1c584ca9e3a95784869665ccc8eb1ef05085690a5f4d71f4`  
		Last Modified: Tue, 01 Dec 2026 18:47:21 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:2b6b1f9acc355d4af11d0bca73461daedf8de48aa1406b29aab3153a02a28e56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1351864057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9a62a0c50478b995003a0c79e6441acc8e9ca5a2c35ad8ae5766e74aae43629`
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
# Tue, 01 Dec 2026 18:44:06 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:06 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:06 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 01 Dec 2026 18:44:06 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:06 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 01 Dec 2026 18:44:06 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:06 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:06 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:06 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 01 Dec 2026 18:44:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:e27cd3f9b4cdb98584a1e177dc96ea91857cb760f4b5ca492d02e4a9cc9d16b6`  
		Last Modified: Tue, 01 Dec 2026 09:40:12 GMT  
		Size: 78.1 MB (78130970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96054135a3b0f3aac62d4998087e7328009075b4caf5f68b09442cdfd0e576f9`  
		Last Modified: Tue, 01 Dec 2026 18:47:09 GMT  
		Size: 130.3 MB (130336119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12de8895f71c5059305d4e7fcc8b5820d730c626de2e269a419b35c439017ac0`  
		Last Modified: Fri, 20 Nov 2026 20:07:44 GMT  
		Size: 1.1 GB (1143396793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf4aeda08617f5c485ff0bcdb30b4154ce4639f35699a1293d2005fac888052`  
		Last Modified: Tue, 01 Dec 2026 18:47:06 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:c3d51c08d11e53c35499cae45b6579917ee97b962615c57fd7d245402f765d78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12880800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f087ee4cdd36707605bbb52b2d50ee0c1225dfe2cca4a3a494ddfb465b594a84`

```dockerfile
```

-	Layers:
	-	`sha256:636d5e01ed19c392b9e7090e2162a3a45cdf9b02ca078a5920803f14a59cdfe5`  
		Last Modified: Tue, 01 Dec 2026 18:47:07 GMT  
		Size: 12.9 MB (12866226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c578e264f1b7996e9b0e22f16b682907603d80fa81487137fe7d8b7c7d60bd1`  
		Last Modified: Tue, 01 Dec 2026 18:47:06 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
