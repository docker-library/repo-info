## `swift:rhel-ubi10-slim`

```console
$ docker pull swift@sha256:5fb611e6117964a945a3483f4b7821993e57bc78774ae01b4ce188e8df6415d7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10-slim` - linux; amd64

```console
$ docker pull swift@sha256:85f37cec57b24ae43418ab378322e2f2ed58eb4c9c8e172fba78a00690fb27a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.5 MB (144506637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d50cc8e4ee9a417d2e5b48d3e33982fa3da8aab68a6661d85a2e691ab63313b`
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
# Mon, 14 Dec 2026 21:46:04 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:46:04 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:46:04 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:46:04 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 14 Dec 2026 21:46:04 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:46:04 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:46:04 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:46:04 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:46:04 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4216add5f37178b5ca101ca894fcf790d342764c2bb6aa4a963525d7968783fd`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 81.3 MB (81300380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853db1e3bad660a581dfe90efbad33154c2c7509a52895d9e640443d21f554d2`  
		Last Modified: Mon, 14 Dec 2026 21:46:21 GMT  
		Size: 63.2 MB (63206257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:ef8717d0f837addfc3dae438994e6a7395dfda7df86002023de6a5201008664b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5954964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4225595ad65961d9478e16de1fd8ae6f3e6be8bbe46286c2868a5a7a1518a99`

```dockerfile
```

-	Layers:
	-	`sha256:4cfbab42619c483910094975bd20fc2f1aca562e97bc0a6ae6e95687eb607736`  
		Last Modified: Mon, 14 Dec 2026 21:46:18 GMT  
		Size: 5.9 MB (5943244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e7b3216e94a2c61accf8887d069c85fb615bb89c0c7b10d4edab40f1ddb4021`  
		Last Modified: Mon, 14 Dec 2026 21:46:18 GMT  
		Size: 11.7 KB (11720 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:f994b727e3721001b04b34aa48fb85316d633f58c8c53f5bea1796db5663f8c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **141.1 MB (141074795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5078e7ae7d74eeb2ae5a9b43f4249e507828c8b5927f12f26f887c2552786e69`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 09:43:47 GMT
LABEL io.openshift.tags="base rhel10"
# Mon, 14 Dec 2026 09:43:47 GMT
ENV container oci
# Mon, 14 Dec 2026 09:43:50 GMT
COPY dir:a73b7b7865600be8e150ce6b32269d3f32234708e3ab68819f84a30141fe005a in /      
# Mon, 14 Dec 2026 09:43:51 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 09:43:51 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 09:43:51 GMT
COPY dir:dcce64d777646f9e29d82f6a35588e6b706d384fd66f2f2ea4988fda5d8f7726 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 09:43:51 GMT
COPY dir:dcce64d777646f9e29d82f6a35588e6b706d384fd66f2f2ea4988fda5d8f7726 in /root/buildinfo/      
# Mon, 14 Dec 2026 09:43:52 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T09:43:10Z" "org.opencontainers.image.revision"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "build-date"="2026-12-14T09:43:10Z" "architecture"="aarch64" "vcs-ref"="c0ed7128efbeae02434f8b0b216332488cfde6b6" "vcs-type"="git" "release"="1797240951"org.opencontainers.image.created=2026-12-14T09:43:10Z,org.opencontainers.image.revision=c0ed7128efbeae02434f8b0b216332488cfde6b6
# Mon, 14 Dec 2026 21:45:44 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Mon, 14 Dec 2026 21:45:44 GMT
LABEL description=Docker Container for the Swift programming language
# Mon, 14 Dec 2026 21:45:44 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Mon, 14 Dec 2026 21:45:44 GMT
ARG SWIFT_PLATFORM=ubi10
# Mon, 14 Dec 2026 21:45:44 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Mon, 14 Dec 2026 21:45:44 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Mon, 14 Dec 2026 21:45:44 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:44 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Mon, 14 Dec 2026 21:45:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && yum -y install gnupg2     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && yum -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:2274c1caab291585545c2c071f5afeacb89198d0d670764b0b6b392d7e254df1`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 78.8 MB (78793884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4b3349a4f7baf5a76c275ba55d188cc33522d3d9393286033f97f6005e51afb`  
		Last Modified: Mon, 14 Dec 2026 21:46:03 GMT  
		Size: 62.3 MB (62280911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10-slim` - unknown; unknown

```console
$ docker pull swift@sha256:aee3039e7f5acab4b92a978d861d589a858cee3c4469595994b2b8623b23b67b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5951452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2e9d40adda68ef118b9a85753f137eb48d41916689486c4b02b7273fca2d068`

```dockerfile
```

-	Layers:
	-	`sha256:a0dbfab7360a6961ff3196bddfe570a960a62ef595acf2fcb098f5414a796989`  
		Last Modified: Mon, 14 Dec 2026 21:46:00 GMT  
		Size: 5.9 MB (5939646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17a2084a674ff04210d3f6c9a232132c30a1bbe8927c621d56a0baf2ab0e1dfa`  
		Last Modified: Mon, 14 Dec 2026 21:46:00 GMT  
		Size: 11.8 KB (11806 bytes)  
		MIME: application/vnd.in-toto+json
