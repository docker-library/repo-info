## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:a10607bac0e6d0a0d74d0526edbc67913dc34e3283910bf6f0663b728709e36d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:4c2a138e8d3abd2e1c519bb8ed286598a7b2cec2de579c9cc7bef08aef3431e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374978461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf5d8d0b1b14dc46707690621d55ba55ed209b16ac23a7951d232dada5395a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 06:11:49 GMT
LABEL io.openshift.tags="base rhel10"
# Tue, 01 Dec 2026 06:11:49 GMT
ENV container oci
# Tue, 01 Dec 2026 06:11:51 GMT
COPY dir:54c7f9d280e8f1db16450b2ce01ab4ae50c561da315f766e71e9331ff5c352dd in /      
# Tue, 01 Dec 2026 06:11:51 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 06:11:52 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 06:11:52 GMT
COPY dir:0ddf9b83c9f17298197ef352cd8110b3b5e6c3322a5f2f52a17c753bc4682f78 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 06:11:52 GMT
COPY dir:0ddf9b83c9f17298197ef352cd8110b3b5e6c3322a5f2f52a17c753bc4682f78 in /root/buildinfo/      
# Tue, 01 Dec 2026 06:11:53 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T06:11:15Z" "org.opencontainers.image.revision"="3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c" "build-date"="2026-12-01T06:11:15Z" "architecture"="x86_64" "vcs-ref"="3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c" "vcs-type"="git" "release"="1796105302"org.opencontainers.image.created=2026-12-01T06:11:15Z,org.opencontainers.image.revision=3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c
# Tue, 01 Dec 2026 18:44:38 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:38 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:38 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 01 Dec 2026 18:44:38 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:38 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 01 Dec 2026 18:44:38 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:38 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:38 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:38 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:45:15 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 01 Dec 2026 18:45:15 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4f1d1a90a17911994e440503b25ecb208a58550fa2e3c02d218b753bbb2010f9`  
		Last Modified: Tue, 01 Dec 2026 07:49:26 GMT  
		Size: 81.3 MB (81260729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c91dba64ef0e5c048d2c9690efe0c157ef1914a57c151ec7160dd813ada4387f`  
		Last Modified: Tue, 01 Dec 2026 18:47:37 GMT  
		Size: 148.4 MB (148367487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:331eb24d01a9cf2b8b3d0b9c7f4d2b4fbabf4b45bd6335bea45008831fa3158f`  
		Last Modified: Tue, 01 Dec 2026 18:47:33 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:2087e5f43d51c7d503aa3894d6f9f43a007a922360a5b5a0ebf68b0e8a3da0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14151929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98ce50cc4cebff19a641d61363d7f21c54ac133bb54a6581a78985c1c2a36784`

```dockerfile
```

-	Layers:
	-	`sha256:251f7fadaf4898604fd5e4859a73dc205c938e6a0e242ab6c3bdad42d28825ef`  
		Last Modified: Tue, 01 Dec 2026 18:47:34 GMT  
		Size: 14.1 MB (14137389 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:944efb2b6a77890ba6d8131629b58d019557ed07118763218717201001d343e0`  
		Last Modified: Tue, 01 Dec 2026 18:47:33 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:b9aead438910fbcbbd433184eac8dce811947b9f63aed0767fc49602aa748d62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352351193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d01a178352b6b8f92159824179a478fcdc6eff84d3c05abc080eb00ea4e6f344`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 06:15:11 GMT
LABEL io.openshift.tags="base rhel10"
# Tue, 01 Dec 2026 06:15:11 GMT
ENV container oci
# Tue, 01 Dec 2026 06:15:14 GMT
COPY dir:f518cf36052a5667cf07536fb9597e9e7c703820dd73c00ecdbd70a77063aedb in /      
# Tue, 01 Dec 2026 06:15:14 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 06:15:15 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 06:15:15 GMT
COPY dir:a3c87194f956ec2f09d7e4f44eb0ba1d244779412fe653f6300e920570de8b79 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 06:15:15 GMT
COPY dir:a3c87194f956ec2f09d7e4f44eb0ba1d244779412fe653f6300e920570de8b79 in /root/buildinfo/      
# Tue, 01 Dec 2026 06:15:16 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T06:14:39Z" "org.opencontainers.image.revision"="3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c" "build-date"="2026-12-01T06:14:39Z" "architecture"="aarch64" "vcs-ref"="3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c" "vcs-type"="git" "release"="1796105302"org.opencontainers.image.created=2026-12-01T06:14:39Z,org.opencontainers.image.revision=3d1f2c3a3be55a212ebbd2f38c3ed407eb010a8c
# Tue, 01 Dec 2026 18:44:22 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:22 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:22 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 01 Dec 2026 18:44:22 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:22 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 01 Dec 2026 18:44:22 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:22 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:22 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:22 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:59 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 01 Dec 2026 18:44:59 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:30f4461e5b915cdd6355cc2116b87868e0786bcc96ba2574c004a30de53abfcf`  
		Last Modified: Tue, 01 Dec 2026 10:02:07 GMT  
		Size: 78.7 MB (78748366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d50cfb259035bb2bba167c3615898c34493f14c4a6fb6987ad66abc65b34ebfe`  
		Last Modified: Tue, 01 Dec 2026 18:47:23 GMT  
		Size: 138.8 MB (138772232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f2ab6353abdafc25d623b7b91d5df81861c7c594233208d4ac7974d9cc5c468`  
		Last Modified: Tue, 01 Dec 2026 18:47:19 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:71883e94b24e5e48c616a7674d1939d0c36e0dab165fe6efe0d21e1570c80251
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14019821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43d0a32884fb88bd9649b821a78e002adbdcdcae75e9d9e9226e3ff7719dfcee`

```dockerfile
```

-	Layers:
	-	`sha256:1a192fb990e58e8c985cb5f561aea870a322d92b7dd2438cc8aa0507022be3cb`  
		Last Modified: Tue, 01 Dec 2026 18:47:19 GMT  
		Size: 14.0 MB (14005166 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed08533b845fd6e18add4036e872703041065e7d00b433edc8a1f20ccc83a90c`  
		Last Modified: Tue, 01 Dec 2026 18:47:19 GMT  
		Size: 14.7 KB (14655 bytes)  
		MIME: application/vnd.in-toto+json
