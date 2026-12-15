## `swift:rhel-ubi9-slim`

```console
$ docker pull swift@sha256:8b04e1855e6754d7dd45c20e04b36fec8730c001fad897f11c20f194337ea180
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi9-slim` - linux; amd64

```console
$ docker pull swift@sha256:7938859dac7b21bd2cecb57cfd895faff90cce9ffe212c1b6cb5f77d2da6384b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.7 MB (140707692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3faa63022265197808c2a6f05dff798924f496dc7895d7e56504292db681008`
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
# Mon, 14 Dec 2026 21:45:52 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:52 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:52 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:52 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 14 Dec 2026 21:45:52 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:52 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:52 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:52 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:ceeb9592324c6ecbc2f33fa70ea8c88d6e542bdb2011820509756864b55d1149`  
		Last Modified: Mon, 14 Dec 2026 09:57:39 GMT  
		Size: 80.5 MB (80451828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0658b06ca8be0aa22416bfe82cbaee10b9ca4e47fe9e7b79cc0fb9985cf505a5`  
		Last Modified: Mon, 14 Dec 2026 21:46:09 GMT  
		Size: 60.3 MB (60255864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:9e81dc9eed572516f0aa09fd08b93e1e1016a6506f74c2e6d4ab925fa62a7723
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6403659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61acc75c5e03f9c503ea115324cd914b2fb1ad6286af5415dd14fcde7eb7054c`

```dockerfile
```

-	Layers:
	-	`sha256:d986c798023587dd4be93058a93152e90ecdd730caa81082e1431753845b923f`  
		Last Modified: Mon, 14 Dec 2026 21:46:07 GMT  
		Size: 6.4 MB (6392175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1548acb6f5d25b2b688c7d1e128996afbf33a5eac8076e8cb4347a3493c1f34`  
		Last Modified: Mon, 14 Dec 2026 21:46:07 GMT  
		Size: 11.5 KB (11484 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi9-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:69cb48b259dc8387b8f6d14c7cb90ab0615c5e0fa991243dc80cfe6b6cbf3d39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.6 MB (136628861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36f240e59f6e9d89239a511d55eedc02cf31b6d01aeea9eb7204c2653ac37793`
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
# Mon, 14 Dec 2026 21:45:22 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:22 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:22 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:22 GMT
ARG SWIFT_PLATFORM=ubi9
# Mon, 14 Dec 2026 21:45:22 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:22 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:22 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:22 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:22 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi9 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:5ca4fbf44a1b09ca35e86039ec5cd5de43c3858d328aaa54ecc81142666b2b5d`  
		Last Modified: Mon, 14 Dec 2026 10:11:36 GMT  
		Size: 78.2 MB (78176486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:460dab462994e689fc9a09fc3aa18940a6ed5ffa62af1aca3fb2ee28a11f9d20`  
		Last Modified: Mon, 14 Dec 2026 21:45:38 GMT  
		Size: 58.5 MB (58452375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi9-slim` - unknown; unknown

```console
$ docker pull swift@sha256:5940cdba02dcfff20bd0ac0ccc87eacd694d7ba0ade6b3caa8a71f546e929a2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6399544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d474cb6bd8fb5f501c6f2bec79309cc4e650d62bfcadf15c803a80dffe7980a5`

```dockerfile
```

-	Layers:
	-	`sha256:160a10be5017316a43990bc645cac3504ea63f35f45e4dd078a3d57f3fd5fb05`  
		Last Modified: Mon, 14 Dec 2026 21:45:36 GMT  
		Size: 6.4 MB (6387974 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abdb0b766fea0d185057723be862822cc8b9ed122316794798015d5eaac9b011`  
		Last Modified: Mon, 14 Dec 2026 21:45:36 GMT  
		Size: 11.6 KB (11570 bytes)  
		MIME: application/vnd.in-toto+json
