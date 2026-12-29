## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:87a7aa5c4ce067b4483956a933f9ecdec63361f2157573521bceaf0d157a949e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:851d3f050d8d871152addc03be0191be2616f3244e9f6f145de5bec3097eb6c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.7 MB (140743622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a487ae8c604a73a1d2ef940a01bec370cd69cf884319a288575e750e8444c69`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 11:36:26 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 23 Dec 2026 11:36:26 GMT
ENV container oci
# Wed, 23 Dec 2026 11:36:29 GMT
COPY dir:7bd959c5f918f973a55d10ec09f7d2d58c22bae4be9ca08aca3b79a967efff0c in /      
# Wed, 23 Dec 2026 11:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 11:36:29 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 11:36:29 GMT
COPY dir:4d740b5523de7ee510d0560412e5afd5e5058b115a7a60b689e5a78f41f57349 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 11:36:29 GMT
COPY dir:4d740b5523de7ee510d0560412e5afd5e5058b115a7a60b689e5a78f41f57349 in /root/buildinfo/      
# Wed, 23 Dec 2026 11:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T11:36:00Z" "org.opencontainers.image.revision"="0ed8e0270bf86ccfdef911456632863a712f141f" "build-date"="2026-12-23T11:36:00Z" "architecture"="x86_64" "vcs-ref"="0ed8e0270bf86ccfdef911456632863a712f141f" "vcs-type"="git" "release"="1798025677"org.opencontainers.image.created=2026-12-23T11:36:00Z,org.opencontainers.image.revision=0ed8e0270bf86ccfdef911456632863a712f141f
# Mon, 28 Dec 2026 21:53:48 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:53:48 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:53:48 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:53:48 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 28 Dec 2026 21:53:48 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:53:48 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:53:48 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:48 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:48 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:19a914038929e84796db49c253e0d0dc4c269510f5cb8760de52cbf608237c92`  
		Last Modified: Wed, 23 Dec 2026 13:58:36 GMT  
		Size: 80.5 MB (80485982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9685a9ce8774a18ea58c42989327a02cf4155bd083fde87f5a82d0aa3b3684db`  
		Last Modified: Mon, 28 Dec 2026 21:54:05 GMT  
		Size: 60.3 MB (60257640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:73b5f4cc0b7a6eb3262ee64b000dbccc178c2db8969dd3b773abcbaa1409bc6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.5 MB (6480573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66991943a453f7f85d95ef8b8294c16a150616b8647982792d41f0d0c9ab19a9`

```dockerfile
```

-	Layers:
	-	`sha256:83c96a823ea7970baabf47c9c8640a302bc33940b334a0f5a6397eed619b8164`  
		Last Modified: Mon, 28 Dec 2026 21:54:02 GMT  
		Size: 6.5 MB (6469089 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:74c62994a291651a10d631c2d86c56326a58fb3d31becf9a171ba8c7def2a7de`  
		Last Modified: Mon, 28 Dec 2026 21:54:02 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:c46acfb784c92b15fa8bc70d0334360d1cee85205266cfe37d1afe533a56e9d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.7 MB (136685149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d722713b5f914e813dc1383ac59e05a2120964875de46e668e8ed4c5d2246e61`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 11:38:21 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 23 Dec 2026 11:38:21 GMT
ENV container oci
# Wed, 23 Dec 2026 11:38:25 GMT
COPY dir:8c64a200d0997e63d03de8bf06a60cb3fa6194966cf28d059bb3ec311cbce215 in /      
# Wed, 23 Dec 2026 11:38:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 11:38:25 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 11:38:25 GMT
COPY dir:53bc13389145b5985f860d86224c5a9b2798b94eb3d437eb41cef6bf090181b2 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 11:38:25 GMT
COPY dir:53bc13389145b5985f860d86224c5a9b2798b94eb3d437eb41cef6bf090181b2 in /root/buildinfo/      
# Wed, 23 Dec 2026 11:38:26 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T11:37:51Z" "org.opencontainers.image.revision"="0ed8e0270bf86ccfdef911456632863a712f141f" "build-date"="2026-12-23T11:37:51Z" "architecture"="aarch64" "vcs-ref"="0ed8e0270bf86ccfdef911456632863a712f141f" "vcs-type"="git" "release"="1798025677"org.opencontainers.image.created=2026-12-23T11:37:51Z,org.opencontainers.image.revision=0ed8e0270bf86ccfdef911456632863a712f141f
# Mon, 28 Dec 2026 21:52:44 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:52:44 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:52:44 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:52:44 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 28 Dec 2026 21:52:44 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:52:44 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:52:44 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:52:44 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:52:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:a186963a152764dfa0ac39a36d379f823affa857524cb157c670de3fb453846c`  
		Last Modified: Wed, 23 Dec 2026 14:11:51 GMT  
		Size: 78.2 MB (78212471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eda8525e9a32bd91acadd77046abb499f6b18c48e4b93b2bc58e755bb1a4b1dd`  
		Last Modified: Mon, 28 Dec 2026 21:53:00 GMT  
		Size: 58.5 MB (58472678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:57b1b2354f295486e65ea9b04d85c179ce56fd5572b888bc9e419a8b0b1f2eec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.5 MB (6476458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef6fa2ec6426b14e3bab861db451381cefe54ed11e45c37a950a0055c37850d9`

```dockerfile
```

-	Layers:
	-	`sha256:f095d2ea1bf2ae054f50c3d7469d40c7b22c04599518e324a290c5908a88e2ab`  
		Last Modified: Mon, 28 Dec 2026 21:52:58 GMT  
		Size: 6.5 MB (6464888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66f45e9314ecd45fa513331e7e1b8216ca6f0a9cb5c6475c3e98f3f470811650`  
		Last Modified: Mon, 28 Dec 2026 21:52:58 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
