## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:f6661a5b045ea6d3db0c43e711dab778f3ec5ac52e0bce63985400b9a5494ce3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:ca8df2dbeb6ef2ae6c6f5f1a926926aa6daae65796c53d9c055e710b842af76a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144505795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ade1419956e762ce5604a38b22d78efe99787029a8de1e2b584455e376c4d3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:19:49 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 07 Dec 2026 09:19:50 GMT
ENV container oci
# Mon, 07 Dec 2026 09:19:51 GMT
COPY dir:67db441b4bc347f65d5d9b414738136d06ce7aba07b7396f8918cc297af38803 in /      
# Mon, 07 Dec 2026 09:19:51 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:19:51 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:19:52 GMT
COPY dir:395abc6c5d06d18120c48000a9ce1cf81b2b74d8c27303ca25153c844e1e9838 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:19:52 GMT
COPY dir:395abc6c5d06d18120c48000a9ce1cf81b2b74d8c27303ca25153c844e1e9838 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:19:53 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:19:20Z" "org.opencontainers.image.revision"="c224a3b7c2432b2b8662f2bf4246210a8362b633" "build-date"="2026-12-07T09:19:20Z" "architecture"="x86_64" "vcs-ref"="c224a3b7c2432b2b8662f2bf4246210a8362b633" "vcs-type"="git" "release"="1796634620"org.opencontainers.image.created=2026-12-07T09:19:20Z,org.opencontainers.image.revision=c224a3b7c2432b2b8662f2bf4246210a8362b633
# Tue, 08 Dec 2026 17:58:28 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 08 Dec 2026 17:58:28 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 08 Dec 2026 17:58:28 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 08 Dec 2026 17:58:28 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 08 Dec 2026 17:58:28 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 08 Dec 2026 17:58:28 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 08 Dec 2026 17:58:28 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:28 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:28 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:710bd3897bca3deb157ba79e1d7b345202472c5729c06ea222aa97377f152685`  
		Last Modified: Mon, 07 Dec 2026 12:21:14 GMT  
		Size: 81.3 MB (81299785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4041419955f29de013824ce319bf1eeb9043e51e69900b05b99605be4ae57bf1`  
		Last Modified: Tue, 08 Dec 2026 17:58:46 GMT  
		Size: 63.2 MB (63206010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:b3b3647061e363cb2eae52fd8ea02635927fe6ef71613b2362350e3050ce82e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a03f3263217cb9b0b41f6c07bbefec0e32f2fb32d4118d1f8ede3cc5de0c883`

```dockerfile
```

-	Layers:
	-	`sha256:1b593058effa3fed377b1037bf12d4ba1b9e6026c1691e5ebc9e6f3625af6d8a`  
		Last Modified: Tue, 08 Dec 2026 17:58:43 GMT  
		Size: 5.9 MB (5943234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9efbe12a697da31b4a9d98680ef7c0669fc4067894ed2ca546494d968b49794a`  
		Last Modified: Tue, 08 Dec 2026 17:58:43 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:238ad3815fcadae9844de3ec6de7c3233dd94e2dc3e86bc641f2feb9731e1c5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141069554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7168dc2097c805d100d3e3ec8cde6ae35690d8e86de158f9d3f7c30eba43dec7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 07 Dec 2026 09:21:53 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:21:54 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 07 Dec 2026 09:21:54 GMT
ENV container oci
# Mon, 07 Dec 2026 09:21:57 GMT
COPY dir:cff64ce5bd58a6cf8829b07002ab6db9a1d7ceeb811b1f5f513a10f09db93dc5 in /      
# Mon, 07 Dec 2026 09:21:57 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:21:58 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:21:58 GMT
COPY dir:a90db3e66a2808c9e2308fd0ccf89888cbc764a82de36baf3340aa1c4f7b5847 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:21:58 GMT
COPY dir:a90db3e66a2808c9e2308fd0ccf89888cbc764a82de36baf3340aa1c4f7b5847 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:21:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:21:16Z" "org.opencontainers.image.revision"="c224a3b7c2432b2b8662f2bf4246210a8362b633" "build-date"="2026-12-07T09:21:16Z" "architecture"="aarch64" "vcs-ref"="c224a3b7c2432b2b8662f2bf4246210a8362b633" "vcs-type"="git" "release"="1796634620"org.opencontainers.image.created=2026-12-07T09:21:16Z,org.opencontainers.image.revision=c224a3b7c2432b2b8662f2bf4246210a8362b633
# Tue, 08 Dec 2026 17:58:43 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 08 Dec 2026 17:58:43 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 08 Dec 2026 17:58:43 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 08 Dec 2026 17:58:43 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 08 Dec 2026 17:58:43 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 08 Dec 2026 17:58:43 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 08 Dec 2026 17:58:43 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:43 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:43 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:85a15253a4aafbf3e55b9a64506b96c45217d9662c30b3d7ed7ba12ef7928801`  
		Last Modified: Mon, 07 Dec 2026 12:21:29 GMT  
		Size: 78.8 MB (78780121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8410529a8a727dd71336575d8c32efd99db36966f90a35a833ab9e58336ff1a6`  
		Last Modified: Tue, 08 Dec 2026 17:59:01 GMT  
		Size: 62.3 MB (62289433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f48810877867c67deaa01897be855d66cdf6659197537dd8211eb2b19d835207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce7c2070c73df81da59f0d3961f5e18990d05966fdd15101bd1c6561d22aa9bc`

```dockerfile
```

-	Layers:
	-	`sha256:cff0c89ce0196cfec04f4c76ec6964d963071e75c437160724ca29c39267ad9b`  
		Last Modified: Tue, 08 Dec 2026 17:58:59 GMT  
		Size: 5.9 MB (5939636 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d6eeae384d9d8969fc155a1e8439c4e333cc7a9d908272fb6e0eb14da2bd4cb`  
		Last Modified: Tue, 08 Dec 2026 17:58:59 GMT  
		Size: 11.8 KB (11805 bytes)  
		MIME: application/vnd.in-toto+json
