## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:ac65ae88503bb3b0143df6c4e945a4bd18619b34f9cbc7bc50b7ef5bf27075c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:3e5e3e515242c00ae31adaa9d08636dd1ad50e41a0f34a94584fd8b20e9cbde3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374489142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a74b0c956d8cca1ccec1619ff36ad0e73cd8684d3c090d5017ca1b93ed0e04b4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 05:12:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 05:12:04 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 05:12:04 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 05:12:04 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 05:12:05 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 05:12:05 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 05:12:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Tue, 22 Dec 2026 05:12:05 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 05:12:05 GMT
LABEL io.openshift.tags="base rhel10"
# Tue, 22 Dec 2026 05:12:05 GMT
ENV container oci
# Tue, 22 Dec 2026 05:12:08 GMT
COPY dir:a5d3d68fe873c0929db072c78b13edc63cebb5282667b0c273818123556632fe in /      
# Tue, 22 Dec 2026 05:12:08 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 05:12:08 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 05:12:08 GMT
COPY dir:42926350573bcc96d891095a101c644f3fe3496b39fea31582be12833d9e4cb8 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 05:12:08 GMT
COPY dir:42926350573bcc96d891095a101c644f3fe3496b39fea31582be12833d9e4cb8 in /root/buildinfo/      
# Tue, 22 Dec 2026 05:12:09 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T05:11:23Z" "org.opencontainers.image.revision"="342964ff51d709a121711ea9b5f920f3212b573a" "build-date"="2026-12-22T05:11:23Z" "architecture"="x86_64" "vcs-ref"="342964ff51d709a121711ea9b5f920f3212b573a" "vcs-type"="git" "release"="1797916092"org.opencontainers.image.created=2026-12-22T05:11:23Z,org.opencontainers.image.revision=342964ff51d709a121711ea9b5f920f3212b573a
# Mon, 28 Dec 2026 21:53:45 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:53:45 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:53:45 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 28 Dec 2026 21:53:45 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:53:45 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 28 Dec 2026 21:53:45 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:53:45 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:53:45 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:45 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:54:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 28 Dec 2026 21:54:23 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:78b638e118ab29720b6d18a52b1858e0e69ddb55dec6a40fc3dae8a19a205a0b`  
		Last Modified: Tue, 22 Dec 2026 09:45:00 GMT  
		Size: 81.3 MB (81308101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b61f21789be82dad126cd4cf92cc476da7c06d037abe62201e6f28426ef91c0e`  
		Last Modified: Mon, 28 Dec 2026 21:56:43 GMT  
		Size: 147.5 MB (147498334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b3ff13bb71b5461f5d9ef86c5b154b52427fc40028cd3a252faa63300846d36`  
		Last Modified: Tue, 15 Dec 2026 19:13:52 GMT  
		Size: 1.1 GB (1145682533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b1096e3b1090594e9255f5b6f43612da27db9bdc829f72a997c0e0ad94b8b7b`  
		Last Modified: Mon, 28 Dec 2026 21:56:39 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:d15ad6ae73008b7292db2da3843709c8fce8505e25c8ae4741b2a563a27ffbff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 MB (14297970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b42673d699433cb7b11c224c65611a24cc24ab7434a89bcca8f88702c76b521`

```dockerfile
```

-	Layers:
	-	`sha256:55b6185548de7e806f83febba418c74c9e6dee2771d3272e7e8d1188e5f654ad`  
		Last Modified: Mon, 28 Dec 2026 21:56:40 GMT  
		Size: 14.3 MB (14283430 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3cd966cfd4684c594be28147e6b2e43bf02862cd0772b8a818b0ac07e55dc3ec`  
		Last Modified: Mon, 28 Dec 2026 21:56:39 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:e168917636c9396455f7f97227febf051e015ff968b639ad1e033e7eada2eea3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352777849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8dc3c65564c41434c3e3236026970e45287b4b1cd10b890d3a815450d3c20b23`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 05:14:49 GMT
LABEL io.openshift.tags="base rhel10"
# Tue, 22 Dec 2026 05:14:49 GMT
ENV container oci
# Tue, 22 Dec 2026 05:14:53 GMT
COPY dir:2f8502e1b93736cc33dedf9b692134947fbe955229cfd9c6e851c98035e57133 in /      
# Tue, 22 Dec 2026 05:14:53 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 05:14:53 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 05:14:53 GMT
COPY dir:f4adf9d4b83f91c4c4e8bce96f436dd0aa87d173bad4075d615dee438ac1ab8b in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 05:14:53 GMT
COPY dir:f4adf9d4b83f91c4c4e8bce96f436dd0aa87d173bad4075d615dee438ac1ab8b in /root/buildinfo/      
# Tue, 22 Dec 2026 05:14:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T05:14:16Z" "org.opencontainers.image.revision"="342964ff51d709a121711ea9b5f920f3212b573a" "build-date"="2026-12-22T05:14:16Z" "architecture"="aarch64" "vcs-ref"="342964ff51d709a121711ea9b5f920f3212b573a" "vcs-type"="git" "release"="1797916092"org.opencontainers.image.created=2026-12-22T05:14:16Z,org.opencontainers.image.revision=342964ff51d709a121711ea9b5f920f3212b573a
# Mon, 28 Dec 2026 21:52:47 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:52:47 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:52:47 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 28 Dec 2026 21:52:47 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:52:47 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 28 Dec 2026 21:52:47 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:52:47 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:52:47 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:52:47 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:25 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 28 Dec 2026 21:53:25 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4b0739fa1ad93192a5f8cd802fd23a14337bedf1fd02932a6dd0f58906488c4d`  
		Last Modified: Tue, 22 Dec 2026 09:45:00 GMT  
		Size: 78.8 MB (78781371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d19ae65fa071ecb1b46140db99a553f15ffba8d5d488767e4e6d7fd9b2ffcfb`  
		Last Modified: Mon, 28 Dec 2026 21:55:47 GMT  
		Size: 138.8 MB (138841604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d41d8816ad12db0984b8183cc6e779a0b7e0a5a28899998b2be0734362f867`  
		Last Modified: Tue, 15 Dec 2026 19:13:50 GMT  
		Size: 1.1 GB (1135154700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:237215db8e2d2e70d7f4494a95d47a8905988e78aa51c188011a5476cdb71d1e`  
		Last Modified: Mon, 28 Dec 2026 21:55:44 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:d952d3cf6a55f083e03a010857bde64f6cbb8e4c0037ebf61f57ba731301f54d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14170279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c28d0fd1a67a1323faed7d610f3c34b04f770c20bc91f3641e9e042dc0a77e5`

```dockerfile
```

-	Layers:
	-	`sha256:7b9b70e57eca2c04afc52339e882c5a76da1d271d323f4fa60e8d43be6a7ce19`  
		Last Modified: Mon, 28 Dec 2026 21:55:44 GMT  
		Size: 14.2 MB (14155623 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d21673d2aac9935663947af473f0e38a68db9ba29f731d2a01608d9e3cb9ea1`  
		Last Modified: Mon, 28 Dec 2026 21:55:44 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
