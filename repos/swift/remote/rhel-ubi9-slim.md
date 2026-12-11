## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:d3158092cf01c7ba8d192404bfa8482cc1ce2bec46b4c32a747370e074571096
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:1f209ff0fbe8c618967b7f664a249af7771120e085fb2c29988fca06c7b46d41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.7 MB (140708922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0e4067202df01acdb4fbb4367d6126881ba662bd6ab1be47254fcd5e0bd0554`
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
# Fri, 11 Dec 2026 00:33:34 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:33:34 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:33:34 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:33:34 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 11 Dec 2026 00:33:34 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:33:34 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:33:34 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:34 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:33:34 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:ec3d00d0b8888f231c18d2404e9f600c0b30eafe29aece470c429e73aef5090f`  
		Last Modified: Thu, 10 Dec 2026 06:37:53 GMT  
		Size: 80.4 MB (80435027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f0ada50d4fea00c17c5093ef79f5b14ce105e8cc0c863c3317ef9d5ccb7752a`  
		Last Modified: Fri, 11 Dec 2026 00:33:51 GMT  
		Size: 60.3 MB (60273895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:af435a3d95b7a99df87cf78ae84388d829940b2a21434261c4427c8c0dbd23f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a07d3e0a50b588e235f5235ec7bbde6cefacf44beeb233bd2284a8d089b27df`

```dockerfile
```

-	Layers:
	-	`sha256:fb434ac0720027a8c31bfffa8cb70cec49656b49a6b5627226bc3241d42a8d23`  
		Last Modified: Fri, 11 Dec 2026 00:33:49 GMT  
		Size: 6.4 MB (6392155 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a66694571b0c5e057b2ac47d8266f53820d775d1a4efca0056bf4cfa603dd5af`  
		Last Modified: Fri, 11 Dec 2026 00:33:48 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:aa5872fe0d8f04b74f2c69cb06c4993c61828296a99e3aebbd79ab4fd3f3e947
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.6 MB (136647616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d315e6934029a12114b8933ca36ae0aaeaf207432254c8089ecae3abfb7ae987`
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
# Fri, 11 Dec 2026 00:32:41 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 11 Dec 2026 00:32:41 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 11 Dec 2026 00:32:41 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 11 Dec 2026 00:32:41 GMT
ARG SWIFT_PLATFORM=ubi9
# Fri, 11 Dec 2026 00:32:41 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 11 Dec 2026 00:32:41 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 11 Dec 2026 00:32:41 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:32:41 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 11 Dec 2026 00:32:41 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:8fe0e64c3bccd3099f539a279a2102391552833c55c34d9e0f9b01224a06822a`  
		Last Modified: Thu, 10 Dec 2026 06:37:53 GMT  
		Size: 78.2 MB (78187186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0c47a6000393c6cc4791818482b7871c22e76f5601d463d68ec2b590b1c57bd`  
		Last Modified: Fri, 11 Dec 2026 00:32:59 GMT  
		Size: 58.5 MB (58460430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:f4fbd38eefc44782988ec0513215b6df073de18f50637cc34ad00cd61fb4c7b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a997b96aac15749e0cbf3338e97cb2143acb29b0aaf49a612f8d36d1e5e17e92`

```dockerfile
```

-	Layers:
	-	`sha256:14250156d7deb7f80f23f6ea44760b756434d0fe85f2bdb4adfdf439a218a195`  
		Last Modified: Fri, 11 Dec 2026 00:32:56 GMT  
		Size: 6.4 MB (6387954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eee1b2b3a23a21104676cfc5dda8768f918dbffd9d05fd91a5b2f91a181ac83a`  
		Last Modified: Fri, 11 Dec 2026 00:32:56 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
