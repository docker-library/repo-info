## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:33d422bf863ffb5ba43fa53819a0c7444749942f0ae84b9fa99823dcc733608f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:ea858140468d7653dea1668c8b446bc9afe7bc99b98cd99db93d468fefaae7ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374453796 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d2d32fc84889727a500d0b08997e827b4aea449036f88710bf820d15e7de894`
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
# Tue, 15 Dec 2026 19:10:26 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:26 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:26 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:26 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:11:11 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:11:11 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:4216add5f37178b5ca101ca894fcf790d342764c2bb6aa4a963525d7968783fd`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 81.3 MB (81300380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:384095243262dbf34dbd7c95d5630c7b35fa9cf19bdcc2133ab9b210939f102c`  
		Last Modified: Tue, 15 Dec 2026 19:13:32 GMT  
		Size: 147.5 MB (147470712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b3ff13bb71b5461f5d9ef86c5b154b52427fc40028cd3a252faa63300846d36`  
		Last Modified: Tue, 15 Dec 2026 19:13:52 GMT  
		Size: 1.1 GB (1145682533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14bd382e0f84c1e0c1f3e4d93c63aeb47aa1c1e945abfd696959bd5ac9558873`  
		Last Modified: Tue, 15 Dec 2026 19:13:27 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:f0eb4d00703aa2eba6ceb3f3a3a3f984a837b2058eea50d1d6bdcaf7c196d3ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7063c116d0139c4a738f881df1b2373e3d1a4f56555c170dd2cd2cf7e6e46d9c`

```dockerfile
```

-	Layers:
	-	`sha256:d8d941a4a3add24cd2fe6a3d13e14c717ebd0ebfbbf554b24047e278a6be2e33`  
		Last Modified: Tue, 15 Dec 2026 19:13:28 GMT  
		Size: 14.1 MB (14139028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a997e28fc4e633bbda4330582e89e73778d0f5193d96da7809bc1c005148e81c`  
		Last Modified: Tue, 15 Dec 2026 19:13:27 GMT  
		Size: 14.5 KB (14540 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:8c5f935c11c0269e16d7b2253d559ef5b6d45eca34c8ec281a4fe0015c3931f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352779655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e565f2f1f8ac4a9bbc9bf27bf4ac614aec120af331c41cb3272b8b9afa96ac3c`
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
# Tue, 15 Dec 2026 19:10:26 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:26 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:26 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_PLATFORM=ubi10
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:26 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:26 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:11:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:11:08 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:2274c1caab291585545c2c071f5afeacb89198d0d670764b0b6b392d7e254df1`  
		Last Modified: Mon, 14 Dec 2026 14:57:26 GMT  
		Size: 78.8 MB (78793884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8756079fdf30d4cf47d9048f41e57f471b7f985026a524407fc1839cc1b91d17`  
		Last Modified: Tue, 15 Dec 2026 19:13:34 GMT  
		Size: 138.8 MB (138830902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61d41d8816ad12db0984b8183cc6e779a0b7e0a5a28899998b2be0734362f867`  
		Last Modified: Tue, 15 Dec 2026 19:13:50 GMT  
		Size: 1.1 GB (1135154700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:047f9100387640db784297dc479fecd6bcef3ab2db6494145bda22d1bf7501c3`  
		Last Modified: Tue, 15 Dec 2026 19:13:29 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:ce72a27c2bbb0ba319d6ee69bfc266323be5ba527e5e52a96bfa6f9ea0b7d1cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f491ce777dd114bca97e3c87944f92f241e2ebd93f48d57ccff5399d616ae52d`

```dockerfile
```

-	Layers:
	-	`sha256:cfd4e99e9f02d2681d8fd126ac601c041961146418ced71554b35b1ff3e97b39`  
		Last Modified: Tue, 15 Dec 2026 19:13:30 GMT  
		Size: 14.0 MB (14007594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d5f17b4fbafa3bb7cc504671278d0b86f581b5730d1fb14c69a8821a360125b`  
		Last Modified: Tue, 15 Dec 2026 19:13:29 GMT  
		Size: 14.7 KB (14656 bytes)  
		MIME: application/vnd.in-toto+json
