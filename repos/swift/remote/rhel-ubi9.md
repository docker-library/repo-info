## `swift:rhel-ubi9`

```console
$ docker pull swift@sha256:1cb7a07a7365c5d3c6f2ead4ddf897dbbe76ea53a3a4c2e0503918f44adfd3c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9` - linux; amd64

```console
$ docker pull swift@sha256:b14da09497bf912ff295b845495f8c0de5b1170fe7d1eb68212109e709f0fa32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1354255927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e979765d163f5dd2870cb13b60ec9c629d95105da7032d3a5e3daef8c1c16016`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:04:11 GMT
LABEL io.openshift.tags="base rhel9"
# Thu, 10 Dec 2026 06:04:11 GMT
ENV container oci
# Thu, 10 Dec 2026 06:04:13 GMT
COPY dir:3c1af5d401dab68e6c859423075e50897cf60fa371b4f499280f0fc8cc3e4b5d in /      
# Thu, 10 Dec 2026 06:04:13 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:04:13 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:04:13 GMT
COPY dir:7e689da0e017b3cdbb1f31d344a2585563a93b4d7a9d68d848c64faeb1f5ab8f in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:04:13 GMT
COPY dir:7e689da0e017b3cdbb1f31d344a2585563a93b4d7a9d68d848c64faeb1f5ab8f in /root/buildinfo/      
# Thu, 10 Dec 2026 06:04:14 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:03:43Z" "org.opencontainers.image.revision"="0fd533b104e454dc3584e6507d043f9de4df9b84" "build-date"="2026-12-10T06:03:43Z" "architecture"="x86_64" "vcs-ref"="0fd533b104e454dc3584e6507d043f9de4df9b84" "vcs-type"="git" "release"="1796882340"org.opencontainers.image.created=2026-12-10T06:03:43Z,org.opencontainers.image.revision=0fd533b104e454dc3584e6507d043f9de4df9b84
# Fri, 11 Dec 2026 00:33:04 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:33:04 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:33:04 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 11 Dec 2026 00:33:04 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:33:04 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 11 Dec 2026 00:33:04 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:33:04 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:33:04 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:04 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:46 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 11 Dec 2026 00:33:46 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:ec3d00d0b8888f231c18d2404e9f600c0b30eafe29aece470c429e73aef5090f`  
		Last Modified: Thu, 10 Dec 2026 06:37:53 GMT  
		Size: 80.4 MB (80435027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25c50e7a89f6fe6b6d7443e90635bcb59cd51ea6342d0fec654179b3ddb91430`  
		Last Modified: Fri, 11 Dec 2026 00:36:06 GMT  
		Size: 127.0 MB (127041715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2947632217701571724f25a025501afc295923e8e54d68574b6d6a5f001201c5`  
		Last Modified: Fri, 20 Nov 2026 20:11:40 GMT  
		Size: 1.1 GB (1146779012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13d6ce053ad3a93384836dd059010faaecf302fb9137115e88ae67a5b57c6433`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:98bd6c1b4347274f86d10e859fa5c518b04602c6d67aaccd48665a5046a03093
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13006478 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e605c90673e39e277a3e8e7678a7dbf9aad659e87d5de4bd81efe4a47a149f1e`

```dockerfile
```

-	Layers:
	-	`sha256:50de8eeaa4d9e850f79709ba192c89fdc788a6bf7ca6fdc54c068f4d4d596066`  
		Last Modified: Fri, 11 Dec 2026 00:36:04 GMT  
		Size: 13.0 MB (12992020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b42b6ec561a4047ec3a1bc4e3344225c281fa408589e74331c2eb991334c5d9a`  
		Last Modified: Fri, 11 Dec 2026 00:36:03 GMT  
		Size: 14.5 KB (14458 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:50eb087d865ce2046410472d378cb22b5e9f9c561bb5a26b511c70889c0f9e8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 GB (1341927616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88730f4dda74887f4d976f6647cf86ff493c334b8874b8b457791a01153b8bb2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 10 Dec 2026 06:05:10 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:05:10 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 06:05:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 06:05:10 GMT
LABEL com.redhat.component="ubi9-container"       name="ubi9/ubi"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 06:05:10 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9"
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:05:11 GMT
LABEL io.openshift.tags="base rhel9"
# Thu, 10 Dec 2026 06:05:11 GMT
ENV container oci
# Thu, 10 Dec 2026 06:05:14 GMT
COPY dir:8e679023dbc0b4273282a5d2248c1c1abb94d284a80a6c50801eabbb7fd272b7 in /      
# Thu, 10 Dec 2026 06:05:14 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:05:15 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:05:15 GMT
COPY dir:420eb4785dc93c301284769d08cbb276c0f3ba4403a915c3d3d53726288c5c4c in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:05:15 GMT
COPY dir:420eb4785dc93c301284769d08cbb276c0f3ba4403a915c3d3d53726288c5c4c in /root/buildinfo/      
# Thu, 10 Dec 2026 06:05:16 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:04:34Z" "org.opencontainers.image.revision"="0fd533b104e454dc3584e6507d043f9de4df9b84" "build-date"="2026-12-10T06:04:34Z" "architecture"="aarch64" "vcs-ref"="0fd533b104e454dc3584e6507d043f9de4df9b84" "vcs-type"="git" "release"="1796882340"org.opencontainers.image.created=2026-12-10T06:04:34Z,org.opencontainers.image.revision=0fd533b104e454dc3584e6507d043f9de4df9b84
# Fri, 11 Dec 2026 00:32:23 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:32:23 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:32:23 GMT
RUN yum -y install   git                 gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Fri, 11 Dec 2026 00:32:23 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:32:23 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 11 Dec 2026 00:32:23 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:32:23 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:32:23 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:32:23 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:03 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Fri, 11 Dec 2026 00:33:04 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:8fe0e64c3bccd3099f539a279a2102391552833c55c34d9e0f9b01224a06822a`  
		Last Modified: Thu, 10 Dec 2026 06:37:53 GMT  
		Size: 78.2 MB (78187186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce9679899eba8b37cb532517a33ed716054961d50dcddb02f870b491bd8e439a`  
		Last Modified: Fri, 11 Dec 2026 00:35:23 GMT  
		Size: 120.3 MB (120343467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12de8895f71c5059305d4e7fcc8b5820d730c626de2e269a419b35c439017ac0`  
		Last Modified: Fri, 20 Nov 2026 20:07:44 GMT  
		Size: 1.1 GB (1143396793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e95ea4a206933b24849c606094ad8b34f30c0490f36a35483ea137db3ab99a`  
		Last Modified: Fri, 11 Dec 2026 00:35:20 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9` - unknown; unknown

```console
$ docker pull swift@sha256:db54836d6bf1719a0b869178d781c64d1d20255007363b8bdb470f83fe23a3a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12879300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56e5720fbacdb6d1ad2c014553070bc81886bbb00fe66e3c937a099296dc5a22`

```dockerfile
```

-	Layers:
	-	`sha256:f5c60d9cf50412c0843da6cbfd315c3719cfe478173cc70ec94143b007d0404f`  
		Last Modified: Fri, 11 Dec 2026 00:35:20 GMT  
		Size: 12.9 MB (12864727 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40acb7bdb44aba9e20425c62c2e0eed695e212a73b48313eaabb042152649b40`  
		Last Modified: Fri, 11 Dec 2026 00:35:20 GMT  
		Size: 14.6 KB (14573 bytes)  
		MIME: application/vnd.in-toto+json
