## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:d563fd4991b2634eecd608ae4386f7df8527760a4b724370a92b4c012c529bd8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:3b0a2850d80e135ab78b74bdbced44434933d7781bdede42a3035547a8d393c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374113205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6a408a12ffc5ee0d9c08e405ae1a339d8b5850763f25a5a83ddbed9977ce4da`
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
# Tue, 08 Dec 2026 17:58:12 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 08 Dec 2026 17:58:12 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 08 Dec 2026 17:58:12 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 08 Dec 2026 17:58:12 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 08 Dec 2026 17:58:12 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 08 Dec 2026 17:58:12 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 08 Dec 2026 17:58:12 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 08 Dec 2026 17:58:12 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:12 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 08 Dec 2026 17:58:51 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:710bd3897bca3deb157ba79e1d7b345202472c5729c06ea222aa97377f152685`  
		Last Modified: Mon, 07 Dec 2026 12:21:14 GMT  
		Size: 81.3 MB (81299785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0956ef4238f27f978a8e0b73a79e97fe7fa2064470774015984d980eae3e230d`  
		Last Modified: Tue, 08 Dec 2026 18:01:28 GMT  
		Size: 147.5 MB (147463175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dac25f03cbb8dd27380ca94c1926d825c6dce7ee07f66be5ff4f809c9dd487ff`  
		Last Modified: Tue, 08 Dec 2026 18:01:25 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:4e548244f045495932d73c4792ad36b21b220099561d6d12286eae7a507e9272
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d9e9b17efe64965d65b05b15299c59a33e916902696a5cb3848f99d2ee5cb6a`

```dockerfile
```

-	Layers:
	-	`sha256:367d9aeb6a9655b8a2549f40d06d691cf8992603c4e1ec7c6e5cd3a2d85e8989`  
		Last Modified: Tue, 08 Dec 2026 18:01:25 GMT  
		Size: 14.1 MB (14139012 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28e20f82a5e71b0decd500fcd6140dc4f820d29b80c268054a1ed86d21834bf4`  
		Last Modified: Tue, 08 Dec 2026 18:01:24 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:03dffc81db1c6fc342ba44c6bbdf53dc56e203ec4473438e40a338946eb81ff2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352442831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e2fb827626114b470b1543f89eb39433ab7508553e86f7865fc7d32ba04e291`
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
# Tue, 08 Dec 2026 17:58:16 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 08 Dec 2026 17:58:16 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 08 Dec 2026 17:58:16 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 08 Dec 2026 17:58:16 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 08 Dec 2026 17:58:16 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 08 Dec 2026 17:58:16 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 08 Dec 2026 17:58:16 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 08 Dec 2026 17:58:16 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:16 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 08 Dec 2026 17:58:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 08 Dec 2026 17:58:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:85a15253a4aafbf3e55b9a64506b96c45217d9662c30b3d7ed7ba12ef7928801`  
		Last Modified: Mon, 07 Dec 2026 12:21:29 GMT  
		Size: 78.8 MB (78780121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db6064adb19f0576adaead11867f13fe6d0974f07834da74abe214019ad66332`  
		Last Modified: Tue, 08 Dec 2026 18:01:16 GMT  
		Size: 138.8 MB (138832115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51fad7761cb290427c72ba4d141eba5af3d9838533496dae783866ebabcb4157`  
		Last Modified: Tue, 08 Dec 2026 18:01:12 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:84767fce13462313857092654f25c3e25d472c2b082d69e691491cbf09b47c3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ddd36dabfa91f17adcb82f8c6d202117916f09e844f3e63cb2690a8ffaaeff2`

```dockerfile
```

-	Layers:
	-	`sha256:42bc82258e9481c919a7ceb609dfbc3d1f3c11fbdf1a446906514d3ceefbd0d3`  
		Last Modified: Tue, 08 Dec 2026 18:01:13 GMT  
		Size: 14.0 MB (14007578 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fe5a8a0c498e45c16552f807aa7fe948ed260386cdd06268d02eb4cd2884ec1`  
		Last Modified: Tue, 08 Dec 2026 18:01:12 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
