## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:9d660ccae87c03710bd5cbced18d11f9cbe2351c799974d956578d695bae4d7e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:afafc66c6176037a460be26ac5894d36649adb8740bae8145ca8af74ecee998d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144541525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e564d83628734d021186c7acf445afcdb77b946d72503539ae330e47442e504`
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
# Mon, 28 Dec 2026 21:54:07 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:54:07 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:54:07 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:54:07 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 28 Dec 2026 21:54:07 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:54:07 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:54:07 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:54:07 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:54:07 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:78b638e118ab29720b6d18a52b1858e0e69ddb55dec6a40fc3dae8a19a205a0b`  
		Last Modified: Tue, 22 Dec 2026 09:45:00 GMT  
		Size: 81.3 MB (81308101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:936ec735d50c9d9ac96f3c0f58509dd94c3bf3d260bad42256e02f17e2b24289`  
		Last Modified: Mon, 28 Dec 2026 21:54:24 GMT  
		Size: 63.2 MB (63233424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:6b5b73a2f7fd629e4eb35a3720316e07cd63de92b1a8ab4a0a142bf21ed36e71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6031552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11437e88f05edaa109dd60ba58974a10e49af8ea5068fafef23e38707f4c9066`

```dockerfile
```

-	Layers:
	-	`sha256:065152ee78e73873fc168e0e9f174d609a13f8a0cedcf3b6f46ecbf1af3570f8`  
		Last Modified: Mon, 28 Dec 2026 21:54:22 GMT  
		Size: 6.0 MB (6019832 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33fd741c4a0e67193e73593e5cd73041a3456c6191c4bc213bc6b3c0ed487541`  
		Last Modified: Mon, 28 Dec 2026 21:54:21 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:c98d9cd8c0f808f0e151d1d25be37ad05599dd3fc727dd110e14ba434102d647
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141088128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47d26fe7ff75e9aa92602afaa50a3ace1055f1b4fee467ba8393e1b6c1036980`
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
# Mon, 28 Dec 2026 21:53:06 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:53:06 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:53:06 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:53:06 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 28 Dec 2026 21:53:06 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:53:06 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:53:06 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:06 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:06 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4b0739fa1ad93192a5f8cd802fd23a14337bedf1fd02932a6dd0f58906488c4d`  
		Last Modified: Tue, 22 Dec 2026 09:45:00 GMT  
		Size: 78.8 MB (78781371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eddd936200f96cd44b4b4bcb90f2c4634cf8c0bb41806a070c864f60a56e6d2`  
		Last Modified: Mon, 28 Dec 2026 21:53:24 GMT  
		Size: 62.3 MB (62306757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:6099c17f2f3c6ff41f6f9b86b2b0509a14d604fb468c67667ad67e5d8223636f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6028040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b1cccc2b2515995588d948966c749e55f0c5b365356e9fb900c598f8606d869`

```dockerfile
```

-	Layers:
	-	`sha256:256816d49cdbc6c14c4cd9660be8f7c568159ea47d1b07d497fed7d2a5599486`  
		Last Modified: Mon, 28 Dec 2026 21:53:21 GMT  
		Size: 6.0 MB (6016234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb4ea8166b81d8c5eec1530f0c391053bacb150438facd5dba6782a9f041edac`  
		Last Modified: Mon, 28 Dec 2026 21:53:21 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
