## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:a7591d949fba82ab089783bab326172dd0ccd675c7ea23e8106da8384d920585
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:12eb06e8e975727a279296f77a6da3c65c534fee10484a828ffc49976f7a7444
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354297186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ddde01a2067bd3a0d690fb194ea572e0133e607d6626b0ed732b6ee2d54dbe`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 08:56:09 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 09 Dec 2026 08:56:10 GMT
ENV container oci
# Wed, 09 Dec 2026 08:56:11 GMT
COPY dir:f7bc41c1d8ca7bc59a19a3bef9bc41d81117d31158aad3d0f45f98e5e8d92b8e in /      
# Wed, 09 Dec 2026 08:56:12 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 08:56:12 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 08:56:12 GMT
COPY dir:964559cb3fe7eb61026795d950ccc97177cf6c14951111ae8819504d98b547ba in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 08:56:12 GMT
COPY dir:964559cb3fe7eb61026795d950ccc97177cf6c14951111ae8819504d98b547ba in /root/buildinfo/      
# Wed, 09 Dec 2026 08:56:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T08:55:41Z" "org.opencontainers.image.revision"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "build-date"="2026-12-09T08:55:41Z" "architecture"="x86_64" "vcs-ref"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "vcs-type"="git" "release"="1796806372"org.opencontainers.image.created=2026-12-09T08:55:41Z,org.opencontainers.image.revision=c189ba4d84640498dcd827e5c4d0e9f90744893a
# Thu, 10 Dec 2026 00:26:58 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:26:58 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:26:58 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Thu, 10 Dec 2026 00:26:58 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:26:58 GMT
ARG SWIFT_PLATFORM=ubi9
# Thu, 10 Dec 2026 00:26:58 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:26:58 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:26:58 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:26:58 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:38 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 10 Dec 2026 00:27:38 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4ea09f75c05f04e70109269ce1e70045919abc9db0563e08d38d06cce7569278`  
		Last Modified: Wed, 09 Dec 2026 12:56:25 GMT  
		Size: 80.5 MB (80507495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b71693faed74fcd4c946b7c6e21e055a083f0a93e2bfa904937498f84dc839ae`  
		Last Modified: Thu, 10 Dec 2026 00:30:06 GMT  
		Size: 127.0 MB (127010505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2947632217701571724f25a025501afc295923e8e54d68574b6d6a5f001201c5`  
		Last Modified: Fri, 20 Nov 2026 20:11:40 GMT  
		Size: 1.1 GB (1146779012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c7b2a4439331d1761672eb676e8bda5e184c36e4f2013959aef46871bf52f7f`  
		Last Modified: Thu, 10 Dec 2026 00:30:03 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:f2c59fae8920cc6a3d066262838bdef348029661947f6ae9f13da3fecab12028
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e14573609730cfdae82cde8557fe5bfe58087d88a56bed988f8b259cc8fadd`

```dockerfile
```

-	Layers:
	-	`sha256:cf67411204ef7bf9ce373c843e0225d2cc1fa58579b14e870655eddce77ec7dd`  
		Last Modified: Thu, 10 Dec 2026 00:30:03 GMT  
		Size: 13.0 MB (12992014 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67c10a43520c4693f4b8eda7faedaedbc004621825b3ff7f7d843aa76fec5fe5`  
		Last Modified: Thu, 10 Dec 2026 00:30:03 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:778392678d5fe7cf0bef76383619fe95da50c116fdbf578a7647c9dbdb742a3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1341976015 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c10be2a3d2aa59a58f16c19f79c420b4730654b591e9e5a68ad0641d0f926516`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 08:57:09 GMT
LABEL io.openshift.tags="base rhel9"
# Wed, 09 Dec 2026 08:57:09 GMT
ENV container oci
# Wed, 09 Dec 2026 08:57:12 GMT
COPY dir:623e90bacb8a57aa71e11dfa25743346cc957664a8d4d29e3adae3e90c9239f5 in /      
# Wed, 09 Dec 2026 08:57:13 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 08:57:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 08:57:13 GMT
COPY dir:96ee0f6d2688350d0c8a2d950fee51664a1e20e8bed44bade3d3e955d4743934 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 08:57:14 GMT
COPY dir:96ee0f6d2688350d0c8a2d950fee51664a1e20e8bed44bade3d3e955d4743934 in /root/buildinfo/      
# Wed, 09 Dec 2026 08:57:15 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T08:56:32Z" "org.opencontainers.image.revision"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "build-date"="2026-12-09T08:56:32Z" "architecture"="aarch64" "vcs-ref"="c189ba4d84640498dcd827e5c4d0e9f90744893a" "vcs-type"="git" "release"="1796806372"org.opencontainers.image.created=2026-12-09T08:56:32Z,org.opencontainers.image.revision=c189ba4d84640498dcd827e5c4d0e9f90744893a
# Thu, 10 Dec 2026 00:26:38 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:26:38 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:26:38 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Thu, 10 Dec 2026 00:26:38 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:26:38 GMT
ARG SWIFT_PLATFORM=ubi9
# Thu, 10 Dec 2026 00:26:38 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:26:38 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:26:38 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:26:38 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:24 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 10 Dec 2026 00:27:25 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:c9b96d331f2b2397fa268a9cdc0b9fa8c6f6d02b6379040dd362b89e59797b3e`  
		Last Modified: Wed, 09 Dec 2026 12:53:31 GMT  
		Size: 78.2 MB (78227357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1f61dbdc7dbf00fce522e981233b01c9cf795586e941100e04cb247ec011a14`  
		Last Modified: Thu, 10 Dec 2026 00:29:43 GMT  
		Size: 120.4 MB (120351691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12de8895f71c5059305d4e7fcc8b5820d730c626de2e269a419b35c439017ac0`  
		Last Modified: Fri, 20 Nov 2026 20:07:44 GMT  
		Size: 1.1 GB (1143396793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:133c94d640ad401603e125671bf9aa7e5cd6e65227280eea0c12f05d6e621312`  
		Last Modified: Thu, 10 Dec 2026 00:29:41 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:09860b672a24ac26bf283dda38888d03feffd6cb349e67916d75007c9557ec13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12879295 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74ef3b88fb7510e90b64d70f41587dd764ff75191a41e8e1a5b4e895b999dd99`

```dockerfile
```

-	Layers:
	-	`sha256:fa9196b4ac981426e406936bf61ea9aa50b84d5a6bce87d0e01d440f4be6e77e`  
		Last Modified: Thu, 10 Dec 2026 00:29:41 GMT  
		Size: 12.9 MB (12864721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:344eb79907d6c15e28c386b27ee9221cf47c4f9b57dca90bde7b9fa01ae83a34`  
		Last Modified: Thu, 10 Dec 2026 00:29:40 GMT  
		Size: 14.6 KB (14574 bytes)  
		MIME: application/vnd.in-toto+json
