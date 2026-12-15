## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:25c4c334850779f2772d47142d0959cb1b42337c260feaca7f4d098567fd3c11
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:5215ee7c0b0ee51211ad0562c983fd2d3c49ea26aef3494a7507e549b3d85869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354253523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e63201e026cb4cae8c0c80d5f7df055c24bc989554ab95388158e397dffee7ae`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Mon, 14 Dec 2026 09:02:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:02:57 GMT
LABEL io.openshift.tags="base rhel9"
# Mon, 14 Dec 2026 09:02:57 GMT
ENV container oci
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:8394b92bea8670f13e1dd7e12cd19b8472c6935e4a2edb608331a4e77aaee02a in /      
# Mon, 14 Dec 2026 09:02:59 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:02:59 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:7a85dd6949b76dacfd45e19aae13554e2b24a915d03869627d8f0381bcdbb547 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:02:59 GMT
COPY dir:7a85dd6949b76dacfd45e19aae13554e2b24a915d03869627d8f0381bcdbb547 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:03:00 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:02:18Z" "org.opencontainers.image.revision"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "build-date"="2026-12-14T09:02:18Z" "architecture"="x86_64" "vcs-ref"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "vcs-type"="git" "release"="1797238858"org.opencontainers.image.created=2026-12-14T09:02:18Z,org.opencontainers.image.revision=52127d5fd99f5b79deb18dbe290639bacaaf5981
# Mon, 14 Dec 2026 21:45:03 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:03 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:03 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 14 Dec 2026 21:45:03 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:03 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 14 Dec 2026 21:45:03 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:03 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:03 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:03 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 14 Dec 2026 21:45:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:ceeb9592324c6ecbc2f33fa70ea8c88d6e542bdb2011820509756864b55d1149`  
		Last Modified: Mon, 14 Dec 2026 09:57:39 GMT  
		Size: 80.5 MB (80451828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e79da144c03f9244fb1b95755082234ddedc4c26eacd2f8097fbf4d0fe9aa093`  
		Last Modified: Mon, 14 Dec 2026 21:48:10 GMT  
		Size: 127.0 MB (127022509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2947632217701571724f25a025501afc295923e8e54d68574b6d6a5f001201c5`  
		Last Modified: Fri, 20 Nov 2026 20:11:40 GMT  
		Size: 1.1 GB (1146779012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89fabae29505b572550f3dde96635dd9faccc960e621dc55f3a66f28a88eca00`  
		Last Modified: Mon, 14 Dec 2026 21:48:07 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:33ef3ffc9d840b82fd6ec273fe340e00484873d6cc8577e3597bad811563a479
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca48fcc29caae458e66498932775d49b29abc9325761262c99fff06d5471523c`

```dockerfile
```

-	Layers:
	-	`sha256:a74d9dcd3a19177beadac6af9b9021d478ca7786ccced716073f9c6accf19e76`  
		Last Modified: Mon, 14 Dec 2026 21:48:08 GMT  
		Size: 13.0 MB (12992040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:55e7462de487897ad29bc63ec843e31873bac256d03ca1b9edab4fff3754424e`  
		Last Modified: Mon, 14 Dec 2026 21:48:07 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:53956e45bcd0f8c68385f3ad261436c698fecd7ede490c9f20785323406a9864
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1341906597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:116c3780aa3e62b42f62ceba0376a5fa5cf8e87fb847fcbee14119110dd7ede9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:04:43 GMT
LABEL io.openshift.tags="base rhel9"
# Mon, 14 Dec 2026 09:04:43 GMT
ENV container oci
# Mon, 14 Dec 2026 09:04:47 GMT
COPY dir:e4fce8f030ebe970f581faf478c053f01fe345d9745b8a4cc6555962e0a40fa1 in /      
# Mon, 14 Dec 2026 09:04:47 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:04:47 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:04:47 GMT
COPY dir:48ed0a46f632b3d43fea3d04db1bb6b30e8f784689c9b554bd3fb74cdc47f0eb in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:04:48 GMT
COPY dir:48ed0a46f632b3d43fea3d04db1bb6b30e8f784689c9b554bd3fb74cdc47f0eb in /root/buildinfo/      
# Mon, 14 Dec 2026 09:04:49 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:04:06Z" "org.opencontainers.image.revision"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "build-date"="2026-12-14T09:04:06Z" "architecture"="aarch64" "vcs-ref"="52127d5fd99f5b79deb18dbe290639bacaaf5981" "vcs-type"="git" "release"="1797238858"org.opencontainers.image.created=2026-12-14T09:04:06Z,org.opencontainers.image.revision=52127d5fd99f5b79deb18dbe290639bacaaf5981
# Mon, 14 Dec 2026 21:44:59 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:44:59 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:44:59 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Mon, 14 Dec 2026 21:44:59 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:44:59 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 14 Dec 2026 21:44:59 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:44:59 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:44:59 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:44:59 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:40 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Mon, 14 Dec 2026 21:45:40 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:5ca4fbf44a1b09ca35e86039ec5cd5de43c3858d328aaa54ecc81142666b2b5d`  
		Last Modified: Mon, 14 Dec 2026 10:11:36 GMT  
		Size: 78.2 MB (78176486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24f3a1844fd6b1b0976603a49889b2213172cc315e383ebd0fe4795d9797154d`  
		Last Modified: Mon, 14 Dec 2026 21:47:59 GMT  
		Size: 120.3 MB (120333144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12de8895f71c5059305d4e7fcc8b5820d730c626de2e269a419b35c439017ac0`  
		Last Modified: Fri, 20 Nov 2026 20:07:44 GMT  
		Size: 1.1 GB (1143396793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32dfc435aa7c20b4c00488a37eb7ca58532d75025fe3df81aee9beff22badd72`  
		Last Modified: Mon, 14 Dec 2026 21:47:56 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:498d79c3fd19e87696cfa9ad39b196dd908eab7c8426e406ee3106f63cd1d731
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12879320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a57c4284e259b1e7413a122863e18310e66abddc7c1a8257bd43dbb1eb54618`

```dockerfile
```

-	Layers:
	-	`sha256:d8e3e6418e78c72a538c97456d43a796c3bd513140f6f538c806c3d7eb3d1a0a`  
		Last Modified: Mon, 14 Dec 2026 21:47:57 GMT  
		Size: 12.9 MB (12864747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f410d18dc86adf27d6a5d15f41ab9986cb44846f7cebf332a646acc7b71c93fb`  
		Last Modified: Mon, 14 Dec 2026 21:47:56 GMT  
		Size: 14.6 KB (14573 bytes)  
		MIME: application/vnd.in-toto+json
