## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:11709e70120abb62da65bffd10e5402d4c38ecfd1ce9d31af6c52be690e31e40
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:8db314d49f3ae8b52f92bcbfa0c9e4fb83ecc3b07c34a55fd9f23ae838d2daa0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144531963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ef0145555d79d11a68efcf1518817b60c73588ac32384f391b21792e63fe3aa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:38:50 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 14 Dec 2026 09:38:50 GMT
ENV container oci
# Mon, 14 Dec 2026 09:38:52 GMT
COPY dir:8c7683a24431b304ad567c3921ad0603caf65bc07f7e6b3e556c596305ce6c9a in /      
# Mon, 14 Dec 2026 09:38:52 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:38:52 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:38:52 GMT
COPY dir:19a4731f07a1c2231226367383b22999935c8775b6f08c6ae75e4083782421b0 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:38:53 GMT
COPY dir:19a4731f07a1c2231226367383b22999935c8775b6f08c6ae75e4083782421b0 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:38:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:38:16Z" "org.opencontainers.image.revision"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "build-date"="2026-12-14T09:38:16Z" "architecture"="x86_64" "vcs-ref"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "vcs-type"="git" "release"="1797240951"org.opencontainers.image.created=2026-12-14T09:38:16Z,org.opencontainers.image.revision=c0ed7128efbeae02434f8b0b216332488cfde6b6
# Tue, 15 Dec 2026 19:11:23 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:11:23 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:11:23 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:11:23 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 15 Dec 2026 19:11:23 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:11:23 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:11:23 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:11:23 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:11:23 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4216add5f37178b5ca101ca894fcf790d342764c2bb6aa4a963525d7968783fd`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 81.3 MB (81300380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1cf3b27a4f9c2dc62d8ec57871818700b09c0150e2df8736f644d9ba4ffde31`  
		Last Modified: Tue, 15 Dec 2026 19:11:39 GMT  
		Size: 63.2 MB (63231583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:dea5636c9961e521316da00ec3a1b9595588c5ab02e51991a8099250fd58c7e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6948a12cde24372eb56200ab9aacf94a009e7e09a8d33559e594495b80ffb54e`

```dockerfile
```

-	Layers:
	-	`sha256:d429e6b35b16b7b6c1e28aa01b94dace241d49076260f1f3379ae2ca6598ff6a`  
		Last Modified: Tue, 15 Dec 2026 19:11:37 GMT  
		Size: 5.9 MB (5943244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0c88afd86011d7a0b5e5f5afd173e4509a92aaa7f5f9093b0d866944b435cc1`  
		Last Modified: Tue, 15 Dec 2026 19:11:37 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:ade397b5429470896d340173e9c4e4cf83dada11d6e5da72cde57f5e0d1a8943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141070164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b79beb8a60945d5f392a7d87dce9542e00718882cbf3edd076c550acce57f26`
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
# Fri, 18 Dec 2026 21:31:23 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 18 Dec 2026 21:31:23 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 18 Dec 2026 21:31:23 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 18 Dec 2026 21:31:23 GMT
ARG SWIFT_PLATFORM=ubi10
# Fri, 18 Dec 2026 21:31:23 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Fri, 18 Dec 2026 21:31:23 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Fri, 18 Dec 2026 21:31:23 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:23 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 18 Dec 2026 21:31:23 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:d39c2ea452f9eb02a16e280195b8128fb45a62337e176a384a37ecd736b17ffa`  
		Last Modified: Thu, 17 Dec 2026 10:36:08 GMT  
		Size: 78.8 MB (78763344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:644b19cfb02318dd12430d42a04607192d211427e054062f5d2e389043a28642`  
		Last Modified: Fri, 18 Dec 2026 21:31:41 GMT  
		Size: 62.3 MB (62306820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:263f4674558222fefc0cac6b0a07bdaeca50fd295b48f88a932a081b2bf0f601
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6028032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48ec5299882f0e2a7c44ffec0320a903d9c06ae84aa48de5bb2a685257fbbc23`

```dockerfile
```

-	Layers:
	-	`sha256:a0c801290ba72d828a3a75e8a2efd749c69a4b0f309f83aa861e0ca327546e61`  
		Last Modified: Fri, 18 Dec 2026 21:31:39 GMT  
		Size: 6.0 MB (6016226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:209bb62aace30cde5caa7989712062a9b25407c0624413df9ab708f5f3d26966`  
		Last Modified: Fri, 18 Dec 2026 21:31:38 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
