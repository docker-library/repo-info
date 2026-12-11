## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:c07497189f2243c6026abe01fac162e4317e5317a21e30991489b8d2a452b15e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:c6da4ef35b5f3b1cf815c0f78e511ee7945d7583ce5b5b29b527a575b739bc02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374105882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d42d6b3dafa6b6de2d7663f1928909a41ee57fcb33266f832b3c6dda921d2c3d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:32:33 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 10 Dec 2026 06:32:33 GMT
ENV container oci
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:c3ec7b337f1beb15d62e1fcd35b30ea8d43a2f01de3679aa252668ba8f590d7e in /      
# Thu, 10 Dec 2026 06:32:35 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:32:35 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:fefaa5ffe51469207426877401de934ad33f614bfc4f51fd17ff452623fedb8e in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:32:35 GMT
COPY dir:fefaa5ffe51469207426877401de934ad33f614bfc4f51fd17ff452623fedb8e in /root/buildinfo/      
# Thu, 10 Dec 2026 06:32:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:32:05Z" "org.opencontainers.image.revision"="b541709e64794f713497801fa5d12b2bc093db87" "build-date"="2026-12-10T06:32:05Z" "architecture"="x86_64" "vcs-ref"="b541709e64794f713497801fa5d12b2bc093db87" "vcs-type"="git" "release"="1796883846"org.opencontainers.image.created=2026-12-10T06:32:05Z,org.opencontainers.image.revision=b541709e64794f713497801fa5d12b2bc093db87
# Fri, 11 Dec 2026 00:33:21 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:33:21 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:33:21 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 11 Dec 2026 00:33:21 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:33:21 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 11 Dec 2026 00:33:21 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:33:21 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:33:21 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:21 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:59 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 11 Dec 2026 00:33:59 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:8c2f7db41e930a1dcefcb2f0734552a317a833787ece5d0a228020f142ed68b6`  
		Last Modified: Thu, 10 Dec 2026 09:13:35 GMT  
		Size: 81.3 MB (81291193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b320603923f2a713f8caa2255993ef7d3010b9fd66919f8a205debd292c2630f`  
		Last Modified: Fri, 11 Dec 2026 00:36:22 GMT  
		Size: 147.5 MB (147464444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:885295d538d26db88f12addc48f0ee52cefde3b6721d5a72fe96a9a8f0c12379`  
		Last Modified: Fri, 11 Dec 2026 00:36:19 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:09c57e71f7ec6de223c40c13a5ada7f55fbff7f4e11487632a6ef6e422838a71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af821e41cbd180cbfa5e665d3f69927ce6e6f8545f3a751e360dabf39cb22669`

```dockerfile
```

-	Layers:
	-	`sha256:dd1d84eabae978a7b9d79696c6693b2109ddb05fdbb7f3564dd458d2848b5e3f`  
		Last Modified: Fri, 11 Dec 2026 00:36:19 GMT  
		Size: 14.1 MB (14139036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:500949316933322e0a9dc4cd90c8ea0adcb60b2bc21e8deba4281c67539705be`  
		Last Modified: Fri, 11 Dec 2026 00:36:19 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:95798de2e944ed382feb7a39d9ae396c2d18b711a51b8b9e03c812c4e429788d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352444514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98711466099e312ed34bb7c8491bcbd26d0d59c5fff80fb61d32fc2fad149ce8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:34:12 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:34:13 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 10 Dec 2026 06:34:13 GMT
ENV container oci
# Thu, 10 Dec 2026 06:34:16 GMT
COPY dir:41ae965fd5baa63ce00ee82869cc89931e262e7e215b79f5e1fdee4474f1abd6 in /      
# Thu, 10 Dec 2026 06:34:16 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:34:16 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:34:17 GMT
COPY dir:ba7c2718ce32e2889dd00f19380276089dc6ef6b6bc83cf764bce68d26a8f009 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:34:17 GMT
COPY dir:ba7c2718ce32e2889dd00f19380276089dc6ef6b6bc83cf764bce68d26a8f009 in /root/buildinfo/      
# Thu, 10 Dec 2026 06:34:18 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:33:35Z" "org.opencontainers.image.revision"="b541709e64794f713497801fa5d12b2bc093db87" "build-date"="2026-12-10T06:33:35Z" "architecture"="aarch64" "vcs-ref"="b541709e64794f713497801fa5d12b2bc093db87" "vcs-type"="git" "release"="1796883846"org.opencontainers.image.created=2026-12-10T06:33:35Z,org.opencontainers.image.revision=b541709e64794f713497801fa5d12b2bc093db87
# Fri, 11 Dec 2026 00:32:39 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:32:39 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:32:39 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 11 Dec 2026 00:32:39 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:32:39 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 11 Dec 2026 00:32:39 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:32:39 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:32:39 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:32:39 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:16 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 11 Dec 2026 00:33:16 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:f8824b51981e33cdf336202ac82b4fdd54b194c0405b84699cf1f661a59f74e2`  
		Last Modified: Thu, 10 Dec 2026 09:13:35 GMT  
		Size: 78.8 MB (78791312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:256cdd260013e3b601336f9c175da40268eed2bbf91de5cec7fa3c8c6b047593`  
		Last Modified: Fri, 11 Dec 2026 00:35:39 GMT  
		Size: 138.8 MB (138822607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d11a53f9a619ba3d0be195d98c7acc943a68969546ce203ddf787e7d34ed0fda`  
		Last Modified: Fri, 11 Dec 2026 00:35:36 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:031c2b27d86e960798be9b558783fea29f058155f6f816707da2bdd3a742fa27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4949f3179b7ca367c6a08bd3057e3cd5238bacb64162cc1bb940cf7c703f09d`

```dockerfile
```

-	Layers:
	-	`sha256:903a7790d9a7c2a9b4f84f1d4564333e37a3900c1f8dad05c627411c247cfddc`  
		Last Modified: Fri, 11 Dec 2026 00:35:36 GMT  
		Size: 14.0 MB (14007602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3996d293ad01edd9305e388ea2312f21cacd7f00a5f807cbb864d6eaf1021f8b`  
		Last Modified: Fri, 11 Dec 2026 00:35:36 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
