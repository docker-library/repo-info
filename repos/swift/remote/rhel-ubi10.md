## `swift:rhel-ubi10`

```console
$ docker pull swift@sha256:d04c524aea8bbb82f786e5310f649f2b0a1aaa24d0b89bfef270cc4f64a79004
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:rhel-ubi10` - linux; amd64

```console
$ docker pull swift@sha256:c9c58f273c98afe05c25740276bc42ed3effde2111128e7a3b5812efaad763e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1374082509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d910658987843ed5b2898e822f7275ad32aafe931f37f970f0064d0102fcc24f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 10:06:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 10:06:06 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 09 Dec 2026 10:06:06 GMT
ENV container oci
# Wed, 09 Dec 2026 10:06:07 GMT
COPY dir:8161048e1ac7baef7b7c61a38e8929c57463cd8624f6e899ddae8d163aa72944 in /      
# Wed, 09 Dec 2026 10:06:08 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 10:06:08 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 10:06:08 GMT
COPY dir:086405e85e62dc2f7e64dc701c5e848d1ebef2c430c13b0313f89390a11c1083 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 10:06:08 GMT
COPY dir:086405e85e62dc2f7e64dc701c5e848d1ebef2c430c13b0313f89390a11c1083 in /root/buildinfo/      
# Wed, 09 Dec 2026 10:06:09 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T10:05:37Z" "org.opencontainers.image.revision"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "build-date"="2026-12-09T10:05:37Z" "architecture"="x86_64" "vcs-ref"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "vcs-type"="git" "release"="1796810321"org.opencontainers.image.created=2026-12-09T10:05:37Z,org.opencontainers.image.revision=49f9829ec5e2f65e46bffce2542c01ec02a3e864
# Thu, 10 Dec 2026 00:28:01 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:28:01 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:28:01 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Thu, 10 Dec 2026 00:28:01 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:28:01 GMT
ARG SWIFT_PLATFORM=ubi10
# Thu, 10 Dec 2026 00:28:01 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:28:01 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:28:01 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:01 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 10 Dec 2026 00:28:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:ba1143523ce7ffc2555b9bb1732aa26b76ecd869aabbd5cbb0f69c3c98db3852`  
		Last Modified: Wed, 09 Dec 2026 11:17:36 GMT  
		Size: 81.3 MB (81282890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e22eae77b42f091c134009c6168e60fd9278bdda08b48eb3fc792a5dd0ee0c7`  
		Last Modified: Thu, 10 Dec 2026 00:31:17 GMT  
		Size: 147.4 MB (147449374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31e97786c75ae6898a4f92ac63468466e2079b9337b6bc3c83fc9668d01265c`  
		Last Modified: Fri, 20 Nov 2026 20:12:28 GMT  
		Size: 1.1 GB (1145350071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abfef15c37eb5340a9ebff22e94057dd7941f663fb1bfd5dbc8bb0ff8e4c41bb`  
		Last Modified: Thu, 10 Dec 2026 00:31:13 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:83a20ec3603b8ccc0ac1bf9322e1a4f8e3a732ef1725041ab7bd7024db36928d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 MB (14153567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0287375582264159f79f438c717b607504220a78c9864eecf3fd3ec98047951`

```dockerfile
```

-	Layers:
	-	`sha256:f2586be7b17b1ce1811d213dfb6ec0b743040a82e8f9a8dec6e660eefdd8cf9e`  
		Last Modified: Thu, 10 Dec 2026 00:31:13 GMT  
		Size: 14.1 MB (14139028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8673aed98cb0c060070f856c64439e6582393111af5df8d2736b698e0973e979`  
		Last Modified: Thu, 10 Dec 2026 00:31:13 GMT  
		Size: 14.5 KB (14539 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:rhel-ubi10` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:07ff229f3dc030e4f5f53f9eeeda3b099c36b16f1c4342b0b160284b58fedbdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.4 GB (1352409644 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5663261865d4c3bf9a2deee6c41e1e82da382446dbdc4935eb8abe5632eab180`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL maintainer="Red Hat, Inc."       vendor="Red Hat, Inc."       url="https://catalog.redhat.com/en/search?searchType=containers"       com.redhat.component="ubi10-container"       name="ubi10/ubi"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       version="10.3"       distribution-scope="public"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL summary="Provides the latest release of Red Hat Universal Base Image 10."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.k8s.description="The Universal Base Image is designed and engineered to be the base layer for all of your containerized applications, middleware and utilities. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10"
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.openshift.expose-services=""
# Wed, 09 Dec 2026 10:07:41 GMT
LABEL io.openshift.tags="base rhel10"
# Wed, 09 Dec 2026 10:07:41 GMT
ENV container oci
# Wed, 09 Dec 2026 10:07:44 GMT
COPY dir:2e27dcbc670965912ffb24c251ef6846ce1982210e2a5d01513647121ce5d34f in /      
# Wed, 09 Dec 2026 10:07:45 GMT
COPY file:7434e7ac38eae122961f7433f94f69681ae6b7673c89bc0a33c8831ed9c5dbfc in /etc/yum.repos.d/.      
# Wed, 09 Dec 2026 10:07:45 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 10:07:45 GMT
COPY dir:d47ef71ed7dd65d4561fabd8fbfa35ee619272e271771cc481318105f811d441 in /usr/share/buildinfo/      
# Wed, 09 Dec 2026 10:07:46 GMT
COPY dir:d47ef71ed7dd65d4561fabd8fbfa35ee619272e271771cc481318105f811d441 in /root/buildinfo/      
# Wed, 09 Dec 2026 10:07:46 GMT
LABEL "org.opencontainers.image.created"="2026-12-09T10:07:04Z" "org.opencontainers.image.revision"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "build-date"="2026-12-09T10:07:04Z" "architecture"="aarch64" "vcs-ref"="49f9829ec5e2f65e46bffce2542c01ec02a3e864" "vcs-type"="git" "release"="1796810321"org.opencontainers.image.created=2026-12-09T10:07:04Z,org.opencontainers.image.revision=49f9829ec5e2f65e46bffce2542c01ec02a3e864
# Thu, 10 Dec 2026 00:27:26 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 10 Dec 2026 00:27:26 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 10 Dec 2026 00:27:26 GMT
RUN yum -y install   git                 gnupg2              gcc-c++             libcurl-devel       libedit-devel       libuuid-devel       libxml2-devel       ncurses-devel       python3-devel       rsync               sqlite-devel        unzip               zip # buildkit
# Thu, 10 Dec 2026 00:27:26 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 10 Dec 2026 00:27:26 GMT
ARG SWIFT_PLATFORM=ubi10
# Thu, 10 Dec 2026 00:27:26 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Thu, 10 Dec 2026 00:27:26 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Thu, 10 Dec 2026 00:27:26 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:27:26 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 10 Dec 2026 00:28:03 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 10 Dec 2026 00:28:03 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=ubi10 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:125b27694bc9f6e46e0f63fbc6d548561d9ed89f8ebb78b55f681e13cb40c993`  
		Last Modified: Wed, 09 Dec 2026 11:17:35 GMT  
		Size: 78.8 MB (78769373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd3a9e345c9832d42331f61611206ffecb62aa406c74fa22e03c6f74cf32016f`  
		Last Modified: Thu, 10 Dec 2026 00:30:26 GMT  
		Size: 138.8 MB (138809676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6c8f90b959994ab07b81af6aa218203202bd05e4425cbc8b27000804946e73`  
		Last Modified: Fri, 20 Nov 2026 20:08:46 GMT  
		Size: 1.1 GB (1134830421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86e52e3222b4e75915d471a5e68aebf4e82402095e8dda67ea6b54b02867ef23`  
		Last Modified: Thu, 10 Dec 2026 00:30:22 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:rhel-ubi10` - unknown; unknown

```console
$ docker pull swift@sha256:75ac92cb970dab0bca3efd75713c537b4ac11c0e1079c50b0addf6cc9af42baf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 MB (14022249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e567d0cdd345429d2d711b8778903abe0582a83baa45fc3c20d4fe8922ed17e6`

```dockerfile
```

-	Layers:
	-	`sha256:943b1ed4491ba80e790b671e7739ed7c03fc4238ae323cacf41c822c09c9c94a`  
		Last Modified: Thu, 10 Dec 2026 00:30:23 GMT  
		Size: 14.0 MB (14007594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a617631a42fed01e2c69bd2af7458d08d04a461732e45a59e4b239c9ab769f08`  
		Last Modified: Thu, 10 Dec 2026 00:30:22 GMT  
		Size: 14.7 KB (14655 bytes)  
		MIME: application/vnd.in-toto+json
