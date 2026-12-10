## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:38dd888b1150f84545e5d8dfcd8c59605723143b9f8c2e0443f107956b9e3d20
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:e1980626153577bed7575fe0d802183af70dfe5d7d9324669202f6872a60d3d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144492749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64718768486ff8e2763813123de421f17972fae64a3582a97ad3f50ca372f043`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 10:06:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 09 Dec 2026 10:06:06 GMT
ENV container oci
# Wed, 09 Dec 2026 10:06:07 GMT
COPY dir:8161048e1ac7baef7b7c61a38e8929c57463cd8624f6e899ddae8d163aa72944 in /      
# Wed, 09 Dec 2026 10:06:08 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 10:06:08 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 10:06:08 GMT
COPY dir:086405e85e62dc2f7e64dc701c5e848d1ebef2c430c13b0313f89390a11c1083 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 10:06:08 GMT
COPY dir:086405e85e62dc2f7e64dc701c5e848d1ebef2c430c13b0313f89390a11c1083 in /root/buildinfo/      
# Wed, 09 Dec 2026 10:06:09 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T10:05:37Z" "org.opencontainers.image.revision"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "build-date"="2026-12-09T10:05:37Z" "architecture"="x86_64" "vcs-ref"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "vcs-type"="git" "release"="1796810321"org.opencontainers.image.created=2026-12-09T10:05:37Z,org.opencontainers.image.revision=49f9829ec5e2f65e46bffce2542c01ec02a3e864
# Thu, 10 Dec 2026 00:28:20 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:28:20 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:28:20 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:28:20 GMT
ARG SWIFT_PLATFORM=ubi10
# Thu, 10 Dec 2026 00:28:20 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:28:20 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:28:20 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:20 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:20 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:ba1143523ce7ffc2555b9bb1732aa26b76ecd869aabbd5cbb0f69c3c98db3852`  
		Last Modified: Wed, 09 Dec 2026 11:17:36 GMT  
		Size: 81.3 MB (81282890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da41c2303cf0253d88f6ab1e7b46b52208534daba4eebc939e263b1d5d767c40`  
		Last Modified: Thu, 10 Dec 2026 00:28:39 GMT  
		Size: 63.2 MB (63209859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:6533ac37b4515cf7355ad9883b12351c9d69140f114b689cc296fe4b21b1922f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c45089f09a97a4e71d630e41eddcfabffe5d3c04eed9cc4914da0796ba671e69`

```dockerfile
```

-	Layers:
	-	`sha256:b07aa418587e2c42628e3a21bac8290912c91421520ebc8934ab9e04f3edd4de`  
		Last Modified: Thu, 10 Dec 2026 00:28:36 GMT  
		Size: 5.9 MB (5943246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:934b610b88fa40ae863d3bd681451f2cb7c13de2a27798d685c71ef24f871694`  
		Last Modified: Thu, 10 Dec 2026 00:28:36 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:c0468ec4502cfce2aa235cbfbd01f84140925059cbd66ac20ac23034e4c0552b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141056263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e4390ed1875ae13d0e7af790c6181e3adc5defd3d1ae10dccb0f6fbae676c95`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 09 Dec 2026 10:07:41 GMT
ENV container oci
# Wed, 09 Dec 2026 10:07:44 GMT
COPY dir:2e27dcbc670965912ffb24c251ef6846ce1982210e2a5d01513647121ce5d34f in /      
# Wed, 09 Dec 2026 10:07:45 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 10:07:45 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 10:07:45 GMT
COPY dir:d47ef71ed7dd65d4561fabd8fbfa35ee619272e271771cc481318105f811d441 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 10:07:46 GMT
COPY dir:d47ef71ed7dd65d4561fabd8fbfa35ee619272e271771cc481318105f811d441 in /root/buildinfo/      
# Wed, 09 Dec 2026 10:07:46 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T10:07:04Z" "org.opencontainers.image.revision"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "build-date"="2026-12-09T10:07:04Z" "architecture"="aarch64" "vcs-ref"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "vcs-type"="git" "release"="1796810321"org.opencontainers.image.created=2026-12-09T10:07:04Z,org.opencontainers.image.revision=49f9829ec5e2f65e46bffce2542c01ec02a3e864
# Thu, 10 Dec 2026 00:27:49 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:27:49 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:27:49 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:27:49 GMT
ARG SWIFT_PLATFORM=ubi10
# Thu, 10 Dec 2026 00:27:49 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:27:49 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:27:49 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:49 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:49 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:125b27694bc9f6e46e0f63fbc6d548561d9ed89f8ebb78b55f681e13cb40c993`  
		Last Modified: Wed, 09 Dec 2026 11:17:35 GMT  
		Size: 78.8 MB (78769373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7a61f57642c61885a62fa91cf278b96a9fd37ecc0282a02fde3e1f19168754`  
		Last Modified: Thu, 10 Dec 2026 00:28:09 GMT  
		Size: 62.3 MB (62286890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:9c1890fb58ca9cd974e6d2ec963fbcbc411c91c51c43ec2f420d4f8d0d684c84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d4a638b11880aeb7363aabc8a0b8c200450f49f225836e027759e135a5092fc`

```dockerfile
```

-	Layers:
	-	`sha256:734f5e6c11f10805243be2a7cfd686ac5c24b8d6d11577c5f7c3b5e27b171bcf`  
		Last Modified: Thu, 10 Dec 2026 00:28:05 GMT  
		Size: 5.9 MB (5939648 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de88a4e16b3de55c78b06fde973b0021b7fe4b2e50d937498e7ecd89a3ccb44b`  
		Last Modified: Thu, 10 Dec 2026 00:28:05 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
