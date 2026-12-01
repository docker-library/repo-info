## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:f4c7da3d9221f1ad55ac96e9d7c234101eff8f14a38ed508ee15ab7dd6e9eae2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:6bd06272e34c0dfb84b6a715813ce0c5aeb637f02d30cd0e55418a548c26de5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144455715 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05087af0a8099671ca6668f5c55898938bda43e1a406c0d6e16052bac18f617d`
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
# Tue, 01 Dec 2026 18:44:53 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:53 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:53 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:53 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 01 Dec 2026 18:44:53 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:53 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:53 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:53 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4f1d1a90a17911994e440503b25ecb208a58550fa2e3c02d218b753bbb2010f9`  
		Last Modified: Tue, 01 Dec 2026 07:49:26 GMT  
		Size: 81.3 MB (81260729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a31b683ed1e1915619fd3113fdb5cbdebbbf2348dcd295b9b715dfe1b9b13f51`  
		Last Modified: Tue, 01 Dec 2026 18:45:10 GMT  
		Size: 63.2 MB (63194986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:b07a9fab5c56be5a6f5d275e64ef3b8288702186a2c5de623259bab9a7b25119
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b8e83c800f72c702759599fa7c28e76fd33824ff2df3a33220e5b596f8ce70a`

```dockerfile
```

-	Layers:
	-	`sha256:b32f012ad80c5a7974d105120d9fdf3deaa1d15a82612636e955837881fab5d0`  
		Last Modified: Tue, 01 Dec 2026 18:45:08 GMT  
		Size: 5.9 MB (5943214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66b1f07832c0c33b3aac322d22f6175187a80a01c1985608f5756ce8970bebce`  
		Last Modified: Tue, 01 Dec 2026 18:45:07 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:82df70ea866af079ead91632bc236850c2dbeae22bff811163fd7a0a4e69fc77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.0 MB (141014149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:816593f4236e8e3e7ef8e69e516257cdaf526bd2087a17f260c511a267556aca`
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
# Tue, 01 Dec 2026 18:44:43 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 01 Dec 2026 18:44:43 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 01 Dec 2026 18:44:43 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 01 Dec 2026 18:44:43 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 01 Dec 2026 18:44:43 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Tue, 01 Dec 2026 18:44:43 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Tue, 01 Dec 2026 18:44:43 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:43 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 01 Dec 2026 18:44:43 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:30f4461e5b915cdd6355cc2116b87868e0786bcc96ba2574c004a30de53abfcf`  
		Last Modified: Tue, 01 Dec 2026 10:02:07 GMT  
		Size: 78.7 MB (78748366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c3796074e8a33e2690f9ffcd9697e729bc83fcea3ea5933c03eae3d21b1cc9d`  
		Last Modified: Tue, 01 Dec 2026 18:45:01 GMT  
		Size: 62.3 MB (62265783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:60ea4b1044a4f8f83e12a6445c796ccd9409dd6475286a1a77262c118df552bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13e9277dbc17f99a2a06d116ad0acef8f1451af5f7ef614300c04bfd8c7d5e30`

```dockerfile
```

-	Layers:
	-	`sha256:634a218d4d910c78173961f759475d69eebc2fddd9af348659a200632b0dbf06`  
		Last Modified: Tue, 01 Dec 2026 18:44:59 GMT  
		Size: 5.9 MB (5939616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b6892cfef444293bb6a6e4e99d8652b35045ba54e94a12d52528e036d08bb3`  
		Last Modified: Tue, 01 Dec 2026 18:44:59 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
