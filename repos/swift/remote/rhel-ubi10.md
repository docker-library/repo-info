## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:662638aa0c968b48c16aaab37e34618eb3652a08de5fc581445e8f706fb8540f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:a511719e9435cb4120ba3768afdb1bcc2c1fafb3d581eba0a295177a96f9b92e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374472624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5078187fd443cbb89435dfff3a31bafc6828ebd360f8fa5755b6315ec5c3e5f8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:46:31 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 17 Dec 2026 08:46:31 GMT
ENV container oci
# Thu, 17 Dec 2026 08:46:33 GMT
COPY dir:51cf31e4ca4d8cd075b468efa64ea38a516a675ae6cb02e84cd61975537a4850 in /      
# Thu, 17 Dec 2026 08:46:33 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:46:33 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:46:33 GMT
COPY dir:53dae0da573d9f1fcb130295e19b7e6422787ba44e993fc4cf7ab4f7908c6e21 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:46:33 GMT
COPY dir:53dae0da573d9f1fcb130295e19b7e6422787ba44e993fc4cf7ab4f7908c6e21 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:46:34 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:46:03Z" "org.opencontainers.image.revision"="d77ad518c9cb74890a7ba94efe7fd205805d00c0" "build-date"="2026-12-17T08:46:03Z" "architecture"="x86_64" "vcs-ref"="d77ad518c9cb74890a7ba94efe7fd205805d00c0" "vcs-type"="git" "release"="1797496979"org.opencontainers.image.created=2026-12-17T08:46:03Z,org.opencontainers.image.revision=d77ad518c9cb74890a7ba94efe7fd205805d00c0
# Fri, 18 Dec 2026 21:31:53 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:31:53 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:31:53 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 18 Dec 2026 21:31:53 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:31:53 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 18 Dec 2026 21:31:53 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:31:53 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:31:53 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:53 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:32:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 18 Dec 2026 21:32:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:34845718077e1dbfcb8e38ac5971c81d43a82f1184e067b91f061b3f86ee8006`  
		Last Modified: Thu, 17 Dec 2026 10:34:54 GMT  
		Size: 81.3 MB (81294426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8cfccfabc03613f0558e6c49abc2a68edfb349b7a1d5fb50b18ed55127da45d`  
		Last Modified: Fri, 18 Dec 2026 21:35:12 GMT  
		Size: 147.5 MB (147495493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b3ff13bb71b5461f5d9ef86c5b154b52427fc40028cd3a252faa63300846d36`  
		Last Modified: Tue, 15 Dec 2026 19:13:52 GMT  
		Size: 1.1 GB (1145682533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17b74de3e4b30532e33fd5848ad1ae449b1c057fea8f7d1ac50926e4e31107b7`  
		Last Modified: Fri, 18 Dec 2026 21:35:08 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:74c6cd210acda915e9869c8648760273e19452e573dff7027e6133c391261e99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.3 MB (14297962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ea95944d8882ffb36840f0d5f15f2db9b95eef8fd8f4230eeb7bf4a1ee313f3`

```dockerfile
```

-	Layers:
	-	`sha256:1254aa8765f98ae1bd77399ffa81d9e05360e0a0ca2bf1644df8174d8a83b923`  
		Last Modified: Fri, 18 Dec 2026 21:35:09 GMT  
		Size: 14.3 MB (14283422 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d130c6446e3e242bf52568f3e1c60130ffac03daae235cc62796e8c2236c777b`  
		Last Modified: Fri, 18 Dec 2026 21:35:08 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:d3c454cb12e5fcbfe918b5120190a3fc004d84eab46b377c734d98665d08039d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352757422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cf20ac5178d7f13c599033e59cd7637ee99d39be2713da49379d1d671fd4833`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:28 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:29 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Thu, 17 Dec 2026 08:49:29 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:49:29 GMT
LABEL io.openshift.tags="base rhel10"
# Thu, 17 Dec 2026 08:49:29 GMT
ENV container oci
# Thu, 17 Dec 2026 08:49:32 GMT
COPY dir:8896096384b9f89a1afe2a0d4e99d3475258903f11343f85c8db617a5eb4cef7 in /      
# Thu, 17 Dec 2026 08:49:32 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:49:32 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:49:32 GMT
COPY dir:f3450447e555fe6d7a5fb05717d920932bf8f3b23838b89f4c986a2e2500e738 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:49:33 GMT
COPY dir:f3450447e555fe6d7a5fb05717d920932bf8f3b23838b89f4c986a2e2500e738 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:49:34 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:48:52Z" "org.opencontainers.image.revision"="d77ad518c9cb74890a7ba94efe7fd205805d00c0" "build-date"="2026-12-17T08:48:52Z" "architecture"="aarch64" "vcs-ref"="d77ad518c9cb74890a7ba94efe7fd205805d00c0" "vcs-type"="git" "release"="1797496979"org.opencontainers.image.created=2026-12-17T08:48:52Z,org.opencontainers.image.revision=d77ad518c9cb74890a7ba94efe7fd205805d00c0
# Fri, 18 Dec 2026 21:30:49 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:30:49 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:30:49 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 18 Dec 2026 21:30:49 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:30:49 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 18 Dec 2026 21:30:49 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:30:49 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:30:49 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:30:49 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 18 Dec 2026 21:31:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:d39c2ea452f9eb02a16e280195b8128fb45a62337e176a384a37ecd736b17ffa`  
		Last Modified: Thu, 17 Dec 2026 10:36:08 GMT  
		Size: 78.8 MB (78763344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3667fa3f99b36d654fd1c136599d1af35c80563b7481a1bf552c439e3e1599c2`  
		Last Modified: Fri, 18 Dec 2026 21:33:54 GMT  
		Size: 138.8 MB (138839204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d41d8816ad12db0984b8183cc6e779a0b7e0a5a28899998b2be0734362f867`  
		Last Modified: Tue, 15 Dec 2026 19:13:50 GMT  
		Size: 1.1 GB (1135154700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f528a9833f2f27494575590c5c50ee0ac93942f1aa88187b27f4612a89fd5ac7`  
		Last Modified: Fri, 18 Dec 2026 21:33:51 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:1e6a4c0c9fba3864fc3eb2f968603461d9e94181b23cbd7c7953cf6b40fd0920
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14170271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15d72d6431b7ea3e64af022a47cb7f617fff6238612145a28eca2dce8920146c`

```dockerfile
```

-	Layers:
	-	`sha256:7e5f5fc57c8b5fe5a41f3216b6ae5fec7e536d132ad9d79099a8503c2adf4d91`  
		Last Modified: Fri, 18 Dec 2026 21:33:51 GMT  
		Size: 14.2 MB (14155615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f28524dcc1c60020fee1970cecb8be6647b08bd5124fc726d55e03beb3c5640`  
		Last Modified: Fri, 18 Dec 2026 21:33:51 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
