## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:29f9c121022157ed7fe30973ffd8718defb6e0d8143b111dcede2f28954e02cf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:ad2db5643322cb89787a4d44a638072877bb944fde90b2ef98b0c6e54eab5bf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354541463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66832fe684ac96b96d44bffffd645a74eb96cba0e68f470b1eabcdaa1d125795`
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
# Tue, 15 Dec 2026 19:10:10 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:10 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:10 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 15 Dec 2026 19:10:10 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:10 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 15 Dec 2026 19:10:10 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:10 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:10 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:10 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:10:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:ceeb9592324c6ecbc2f33fa70ea8c88d6e542bdb2011820509756864b55d1149`  
		Last Modified: Mon, 14 Dec 2026 09:57:39 GMT  
		Size: 80.5 MB (80451828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813e14d309664299e2653e1ba5349ee8dd020bf08fb68cec7925a5808d644622`  
		Last Modified: Tue, 15 Dec 2026 19:13:26 GMT  
		Size: 127.0 MB (127007048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d148022d3d29742d8342b86ae596357ab3c0a78d59713703dd7a97122bf6c08`  
		Last Modified: Tue, 15 Dec 2026 19:13:42 GMT  
		Size: 1.1 GB (1147082413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e7206d3e5402bc1f8c75f5d93f90e44891decc3f813fcdb5561cdc56410695`  
		Last Modified: Tue, 15 Dec 2026 19:13:21 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:9bda78e43af249ab3f650ebc6ab0bdbbbaa2eb25a2c64f5aee0573c8e3c66d6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1432ab5dbd46b404d46239bf32fb4a0184fadfbfbb318829b22b647f2b339d5a`

```dockerfile
```

-	Layers:
	-	`sha256:be851508cbe0308ce5870db021db20b4d2120940d61b14ec2251a88343bc2c82`  
		Last Modified: Tue, 15 Dec 2026 19:13:22 GMT  
		Size: 13.0 MB (12992040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2b6ebebffebe551007bd60e5fe035601d141690882c76eec585dd782fd9b3f7`  
		Last Modified: Tue, 15 Dec 2026 19:13:21 GMT  
		Size: 14.5 KB (14457 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:515d7124a81f9db46c10144077f24e2147a3776c2c58c5073955df77082353fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1342213393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:784125ca4f1a77b07718341a25dd608f3bd3b0ca3ef4db896b18813dce27ae07`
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
# Tue, 15 Dec 2026 19:10:07 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:07 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:07 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 15 Dec 2026 19:10:07 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:07 GMT
ARG SWIFT_PLATFORM=ubi9
# Tue, 15 Dec 2026 19:10:07 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:07 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:07 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:07 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:10:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:5ca4fbf44a1b09ca35e86039ec5cd5de43c3858d328aaa54ecc81142666b2b5d`  
		Last Modified: Mon, 14 Dec 2026 10:11:36 GMT  
		Size: 78.2 MB (78176486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc19d3f26de0d13d6fdc48323cd11a07ee04868b867d81903df0089b4fd04366`  
		Last Modified: Tue, 15 Dec 2026 19:13:11 GMT  
		Size: 120.4 MB (120350683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b49385ea5536bc82d4f546e4d6d87ef2745a3dd9fb1e3325e4d9c7c404d7598d`  
		Last Modified: Tue, 15 Dec 2026 19:13:27 GMT  
		Size: 1.1 GB (1143686050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b6c3b63419d51c4de903174e4a82c258e023d3c1a60ea2784759360a24dc528`  
		Last Modified: Tue, 15 Dec 2026 19:13:07 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:59f7f4ce50319e6196102f9d50ce64c8e9a9164ad58723cf46a09dd3520dfec5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12879321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b64a5f8cac237bce6aa6fa3bf9aeb37dd06a3a0978e55329b1f5882fcb0f804`

```dockerfile
```

-	Layers:
	-	`sha256:f88a57ac13d9df350aae946c3948801d3ae75eaefc672e411754dcd7057d45e6`  
		Last Modified: Tue, 15 Dec 2026 19:13:07 GMT  
		Size: 12.9 MB (12864747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1204fbe16033727832d9602dd5cf66ac646bd3338485ddfb57251fa8e3326f0`  
		Last Modified: Tue, 15 Dec 2026 19:13:07 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
