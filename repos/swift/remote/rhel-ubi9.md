## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:7622fc8d47fda5c990b39db2f61f6d4bd21a742610d19b4f4e3b2fddac2328ad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:565e4ed009d3045a18c8a07d13c43f74776230b04bf0e7a07822a2775e4df6fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354606588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:489b07357c71be319da78832f1a4fe3c84b860fefac21949ac1bd969bdc59b3a`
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
# Mon, 28 Dec 2026 21:53:26 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:53:26 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:53:26 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 28 Dec 2026 21:53:26 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:53:26 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 28 Dec 2026 21:53:26 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:53:26 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:53:26 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:53:26 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:54:06 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 28 Dec 2026 21:54:06 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:19a914038929e84796db49c253e0d0dc4c269510f5cb8760de52cbf608237c92`  
		Last Modified: Wed, 23 Dec 2026 13:58:36 GMT  
		Size: 80.5 MB (80485982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:234987cf0013c0c0cc43909f9c7d136353775f105689a5fb641f450562c022d1`  
		Last Modified: Mon, 28 Dec 2026 21:56:22 GMT  
		Size: 127.0 MB (127038018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d148022d3d29742d8342b86ae596357ab3c0a78d59713703dd7a97122bf6c08`  
		Last Modified: Tue, 15 Dec 2026 19:13:42 GMT  
		Size: 1.1 GB (1147082413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc4720759a306a8484c958ff110be0161c6e1e6cdff72475352fdb7cb6b441d`  
		Last Modified: Mon, 28 Dec 2026 21:56:18 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:9f6856876a157e4cd539e34c2bb8f2d06b2218d096681610d9e1dfc46d801e82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13131723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96664e348e4327cf7cded8f37ad8c66593b6607865f134884e92eea90ff2d44a`

```dockerfile
```

-	Layers:
	-	`sha256:2c5c675e3be0f928597edec770da8bb622b6ab8cea8a9d3da91dedc26b711ee4`  
		Last Modified: Mon, 28 Dec 2026 21:56:19 GMT  
		Size: 13.1 MB (13117265 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:567a9de75141180ba6d225f3a803dc2c4e0f8f9014765bb7f66dd2d2386566fc`  
		Last Modified: Mon, 28 Dec 2026 21:56:19 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:7bae0daf4360a53c041a5f9cd18d2f17e6dcce8e258bac82355fe4a539324734
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1342234409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8dc9737fdbbf33e7c5f18991504f37700e240edfc127ad9585f34281f82cef3`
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
# Mon, 28 Dec 2026 21:52:11 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 28 Dec 2026 21:52:11 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 28 Dec 2026 21:52:11 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 28 Dec 2026 21:52:11 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 28 Dec 2026 21:52:11 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 28 Dec 2026 21:52:11 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Mon, 28 Dec 2026 21:52:11 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Mon, 28 Dec 2026 21:52:11 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:52:11 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 28 Dec 2026 21:52:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 28 Dec 2026 21:52:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:a186963a152764dfa0ac39a36d379f823affa857524cb157c670de3fb453846c`  
		Last Modified: Wed, 23 Dec 2026 14:11:51 GMT  
		Size: 78.2 MB (78212471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b63a436889c675f1cc3a5032e9268a18b46c3f63c2bc139b8dbce47948151ea`  
		Last Modified: Mon, 28 Dec 2026 21:55:12 GMT  
		Size: 120.3 MB (120335714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b49385ea5536bc82d4f546e4d6d87ef2745a3dd9fb1e3325e4d9c7c404d7598d`  
		Last Modified: Tue, 15 Dec 2026 19:13:27 GMT  
		Size: 1.1 GB (1143686050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e32dd252cffe23112b7daeb65ba784a807e0246232986a0472624fb227e2254`  
		Last Modified: Mon, 28 Dec 2026 21:55:09 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:db164e65e3c12427233ef09ae643c53ba2f2e0be870a2ce21a173974f20cdb41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13005440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef0c4b094376942672599fc681bfb70684c7a412ee8c9d0e941335bf20746995`

```dockerfile
```

-	Layers:
	-	`sha256:9da8b855373b211a17418bdb4ca7f8c48d69ebe6fc019322042434e3a172db5d`  
		Last Modified: Mon, 28 Dec 2026 21:55:10 GMT  
		Size: 13.0 MB (12990866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d6d0b103bc5ef3ffef9edfd01e427d679e5b3453382eef4d76662ed22fdd4f3`  
		Last Modified: Mon, 28 Dec 2026 21:55:09 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
