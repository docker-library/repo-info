## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:f822b618aa817ffb8249bc7054f9a492fb235cda07be9bf01244cb8e3c92c3da
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:5631514b12c24f659e815834fa1d18ccb753eb6814415789c271976d4b0a98ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374121805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0c2c6130709f36eb5d8d1abaaa0e076964ca4f12237fc5e481bd7fda65341a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 14 Dec 2026 09:38:50 GMT
ENV container oci
# Mon, 14 Dec 2026 09:38:52 GMT
COPY dir:8c7683a24431b304ad567c3921ad0603caf65bc07f7e6b3e556c596305ce6c9a in /      
# Mon, 14 Dec 2026 09:38:52 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:38:52 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:38:52 GMT
COPY dir:19a4731f07a1c2231226367383b22999935c8775b6f08c6ae75e4083782421b0 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:38:53 GMT
COPY dir:19a4731f07a1c2231226367383b22999935c8775b6f08c6ae75e4083782421b0 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:38:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:38:16Z" "org.opencontainers.image.revision"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "build-date"="2026-12-14T09:38:16Z" "architecture"="x86_64" "vcs-ref"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "vcs-type"="git" "release"="1797240951"org.opencontainers.image.created=2026-12-14T09:38:16Z,org.opencontainers.image.revision=c0ed7128efbeae02434f8b0b216332488cfde6b6
# Mon, 14 Dec 2026 21:45:38 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:38 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:38 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 14 Dec 2026 21:45:38 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:38 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 14 Dec 2026 21:45:38 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:38 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:38 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:38 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:46:15 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 14 Dec 2026 21:46:15 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4216add5f37178b5ca101ca894fcf790d342764c2bb6aa4a963525d7968783fd`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 81.3 MB (81300380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:316bb0f93d4c4b2b918728345c260060e2b8e62ea858b3c70e5613419a710056`  
		Last Modified: Mon, 14 Dec 2026 21:48:34 GMT  
		Size: 147.5 MB (147471179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bca67498e91c8d058507f1cf96fb8b847886fc1f418afdf218e3d18e0234cee2`  
		Last Modified: Mon, 14 Dec 2026 21:48:30 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:00af2b814feb29c57461523679bfaf6bf6da5974ee567aa386d58fe2464109f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e825f9c76d3edc099e34bde0451a434c096be3fc576012c0692b00bf48cf49d7`

```dockerfile
```

-	Layers:
	-	`sha256:26efb6db99ef171bcb624af7c3ffc3365355d86e11013cd2fdaa89b8991142aa`  
		Last Modified: Mon, 14 Dec 2026 21:48:31 GMT  
		Size: 14.1 MB (14139028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e37d3a6ef30e50d945b708376786000ec9ea3686d9e49eab7becdeced9d921dd`  
		Last Modified: Mon, 14 Dec 2026 21:48:30 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:4593fe40d7aff104befd33300876b4e8753826ab90d3c4d0fdecd2d8d1312e46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352455222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7accf3a5015962d3fd3542f46713fd763b3fd3d648acf77fe65f49fe04c69aaa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 14 Dec 2026 09:43:47 GMT
ENV container oci
# Mon, 14 Dec 2026 09:43:50 GMT
COPY dir:a73b7b7865600be8e150ce6b32269d3f32234708e3ab68819f84a30141fe005a in /      
# Mon, 14 Dec 2026 09:43:51 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:43:51 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:43:51 GMT
COPY dir:dcce64d777646f9e29d82f6a35588e6b706d384fd66f2f2ea4988fda5d8f7726 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:43:51 GMT
COPY dir:dcce64d777646f9e29d82f6a35588e6b706d384fd66f2f2ea4988fda5d8f7726 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:43:52 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:43:10Z" "org.opencontainers.image.revision"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "build-date"="2026-12-14T09:43:10Z" "architecture"="aarch64" "vcs-ref"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "vcs-type"="git" "release"="1797240951"org.opencontainers.image.created=2026-12-14T09:43:10Z,org.opencontainers.image.revision=c0ed7128efbeae02434f8b0b216332488cfde6b6
# Mon, 14 Dec 2026 21:45:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:05 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:05 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 14 Dec 2026 21:45:05 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:05 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 14 Dec 2026 21:45:05 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:05 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:05 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:05 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:42 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 14 Dec 2026 21:45:43 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:2274c1caab291585545c2c071f5afeacb89198d0d670764b0b6b392d7e254df1`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 78.8 MB (78793884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5180cd8ce4e9b020452cb48fa8d6e59dea14f46ec24f48986d4ee61fadd8a5f`  
		Last Modified: Mon, 14 Dec 2026 21:48:05 GMT  
		Size: 138.8 MB (138830743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87980e8eede5e318b6ea7e3a60bf7b396ac64acb2bab66e3c94c504e6630950d`  
		Last Modified: Mon, 14 Dec 2026 21:48:02 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:57c4408f4929289e2d8e9502cb7a702e228b6ca6127f4610d8221b0cbb9c9570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8288b3f71e6772c2a68bcdf12a72ad977004166b62d13e1671e210e436480b5b`

```dockerfile
```

-	Layers:
	-	`sha256:3b8b10be85c3d3cb9123be67b452ffb2edb5c45a81895aee6253a594a496cb98`  
		Last Modified: Mon, 14 Dec 2026 21:48:02 GMT  
		Size: 14.0 MB (14007594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25755a79d33cef0eca229bd079526ec02c1d4d01d68221933b77d778d4b1c69f`  
		Last Modified: Mon, 14 Dec 2026 21:48:02 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
