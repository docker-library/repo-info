## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:b253a10eacfb53fd9edc8a029b8dae0afa5f18d896aac1f83c30ffbe6087942c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:17cc38c793de6414f73a1098e8927b2f3e5da86acc7555ec7c0dbce73eaf6f51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1603476347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c57916cc35debcdb4a60e0dcdd3f9d3b336ccdd3d8aa02866282e2e35f04d91d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:50 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 17 Dec 2026 22:14:50 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 17 Dec 2026 22:14:50 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Thu, 17 Dec 2026 22:14:58 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Thu, 17 Dec 2026 22:14:58 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 17 Dec 2026 22:14:58 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Thu, 17 Dec 2026 22:14:58 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Thu, 17 Dec 2026 22:14:58 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Thu, 17 Dec 2026 22:14:58 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:14:58 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:15:36 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 17 Dec 2026 22:15:37 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ce1ae153c8c3323101a8ecb761b28846f1ef16a217f3dc1db4cba3aab694697`  
		Last Modified: Thu, 17 Dec 2026 22:18:27 GMT  
		Size: 333.3 MB (333301072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00d6dbb253a10808218f55f26bd869e4d0b8fba0be424108f478c426e39ae9b6`  
		Last Modified: Thu, 17 Dec 2026 22:18:22 GMT  
		Size: 33.0 MB (33040592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b4ffd00057557e1c2a3e4e9e9d074fd0ceb9d6c32bd4f1bd9ad2802fde89bd9`  
		Last Modified: Tue, 15 Dec 2026 19:14:19 GMT  
		Size: 1.2 GB (1182486325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fb507fd3ca84189d3a36dac3955cbd22899cb9cece5fe218d6fbfc83590a9c`  
		Last Modified: Thu, 17 Dec 2026 22:18:19 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:c000428b2b1fece57e2bd6bc0df586bafcd40eeade263176f34b3f2966c06984
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 MB (15212426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22fe49bb57362c15edf71df7a408951066ba9a02610fe63b7ba7ffff5689c016`

```dockerfile
```

-	Layers:
	-	`sha256:4947b7f05ba27354a2de4956cee81167fb95e536a96619ce378d61a70015016d`  
		Last Modified: Thu, 17 Dec 2026 22:18:20 GMT  
		Size: 15.2 MB (15196183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:678b8bccc5d937388a6b86d15c1f997c6e05e85012f4a060326543a9675fffb8`  
		Last Modified: Thu, 17 Dec 2026 22:18:19 GMT  
		Size: 16.2 KB (16243 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:286b0e7106fdcd301d2f1864e768a45c97e4fa98b66b5e4bffcdafb0de9686f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1585280905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:175efc48166eee48ea80b5dddd4a07f50e76b56e2b023acd074e0316bade2808`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:15:00 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Thu, 17 Dec 2026 22:15:00 GMT
LABEL description=Docker Container for the Swift programming language
# Thu, 17 Dec 2026 22:15:00 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Thu, 17 Dec 2026 22:15:11 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Thu, 17 Dec 2026 22:15:11 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Thu, 17 Dec 2026 22:15:11 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Thu, 17 Dec 2026 22:15:11 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Thu, 17 Dec 2026 22:15:11 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Thu, 17 Dec 2026 22:15:11 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:15:11 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Thu, 17 Dec 2026 22:15:50 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Thu, 17 Dec 2026 22:15:50 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8174a9650fbcdea5c487b8524d3dcc832a578c89f5e72b80b5ea753e8e5f9360`  
		Last Modified: Thu, 17 Dec 2026 22:18:23 GMT  
		Size: 323.8 MB (323756892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a1308619e9ab9344be7f88e03a66c17ee8874df658d87fa214b70f6d2dbf165`  
		Last Modified: Thu, 17 Dec 2026 22:18:18 GMT  
		Size: 32.7 MB (32671577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0afd29112cc04785b145abb7ec7eda344773dde29d170d22d99f40a5b240048`  
		Last Modified: Tue, 15 Dec 2026 19:13:58 GMT  
		Size: 1.2 GB (1175341088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca9c4e14339d313eb7c51c1e4b8abf7fc98ea13ffd3bf1f83791c5157d7f363c`  
		Last Modified: Thu, 17 Dec 2026 22:18:17 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:70950a711d4660c6dbd1f0ceaa70a2f6305481a4a219d1865a6f928359fdd2e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15081726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8288fd266413a9e96cfe54f4664f96efa5977fb1f4116c66a51e291012407f58`

```dockerfile
```

-	Layers:
	-	`sha256:a0bac46d03a0a95a9872bb4facf223168b148fd68f384581296587ec995ed5aa`  
		Last Modified: Thu, 17 Dec 2026 22:18:17 GMT  
		Size: 15.1 MB (15065346 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca7170e75628f0ad4739b717d63ab8a505cfedf137c2b05e6cb2f1cba79d2e58`  
		Last Modified: Thu, 17 Dec 2026 22:18:17 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
