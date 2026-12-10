## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:dfeb5c174267f8b572291d87a27f9c05038d75604ef4fbdb6b9e67e87c800d22
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:baca5eabf703afb8c29483f4b71e28a546709564fbb2380e04dd697bbe2bbb3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1599762346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1c9ff5a0804188b15707c11a3bd4a1d1b21499e16d482f15944112d1f46a260`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 09 Dec 2026 22:13:05 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 09 Dec 2026 22:13:05 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Wed, 09 Dec 2026 22:13:13 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:13 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 09 Dec 2026 22:13:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb152fcec15817f121d378ba72a8dfa2a1f03f4c775dec6b41b033bc00a1c0a1`  
		Last Modified: Wed, 09 Dec 2026 22:16:22 GMT  
		Size: 329.9 MB (329946447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914b631210dad2d821118d8b88b8ea3c514966dc89d1436a280e4653fb6d7b44`  
		Last Modified: Wed, 09 Dec 2026 22:16:17 GMT  
		Size: 33.0 MB (33033878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a7adc310e8d0b05860bbfd1d7cd129f6b2f38c46ec7952ded9f920643e666ab`  
		Last Modified: Fri, 20 Nov 2026 20:12:08 GMT  
		Size: 1.2 GB (1182158303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c88e4cd48541e7f0cef25255ec8d384ef5380863d74cc279ce3a2584340c3cf`  
		Last Modified: Wed, 09 Dec 2026 22:16:15 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:00c10a0da23756d12118a661b0a773c5a18b3d1f659b5ce08f7b8a9684d5c41a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15096501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d8ba44168738a9b9968a0e01d69cd2d5a0103e0d7ae5eb68cece6bec5ce4e89`

```dockerfile
```

-	Layers:
	-	`sha256:ad4a57551e1c5c2b5b3c413d5f42f685d91a02177814540dca1c9a9f4ae121ed`  
		Last Modified: Wed, 09 Dec 2026 22:16:16 GMT  
		Size: 15.1 MB (15080259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dffd456155c8ed4c56421a61a71f05e8e1729864044715c57d70b76544b88ae5`  
		Last Modified: Wed, 09 Dec 2026 22:16:15 GMT  
		Size: 16.2 KB (16242 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:d5263094eae961998c647a8f0075a0c4ef6c06f43d9b0cc8400ab062c47ba731
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1581729595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:609f9dd6e2975244439a8c4a8c885e23198f91283ee5ea86fe8f2b0302bdeaee`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:13:02 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 09 Dec 2026 22:13:02 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 09 Dec 2026 22:13:02 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Wed, 09 Dec 2026 22:13:13 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Wed, 09 Dec 2026 22:13:13 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:13 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 09 Dec 2026 22:13:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 09 Dec 2026 22:13:52 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5eeb5731ef1655d2c534eab3918493ae1f9b7a97bfdf8b06afd5bf0a9649435`  
		Last Modified: Wed, 09 Dec 2026 22:16:28 GMT  
		Size: 320.5 MB (320504346 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:704d7ae9e9ed1f4d0510075d3c34a75a2ae830496111847d69124e097ed01bec`  
		Last Modified: Wed, 09 Dec 2026 22:16:23 GMT  
		Size: 32.7 MB (32675629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81b7135af895ac8618859395e975ea578aff808a0fdd4005126e3f42c7f964d`  
		Last Modified: Fri, 20 Nov 2026 20:07:51 GMT  
		Size: 1.2 GB (1175063159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2e5ecc35c668dd63fee1f9452d712096e3c567e2f450f68b8f05af499862f2`  
		Last Modified: Wed, 09 Dec 2026 22:16:22 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:fde587f339bd013cae377c42212c5aba014a9db7f4db750d2c6687d898fceb31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.0 MB (14966692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1eda6cb5665664a7011b3a81d840c1a858635ff6c6a18f90977b35660b907364`

```dockerfile
```

-	Layers:
	-	`sha256:8641a9e0dd11b626e2c9995b1a2ab1e2863d807dbb6afcd52d3a77cfd43af4e6`  
		Last Modified: Wed, 09 Dec 2026 22:16:23 GMT  
		Size: 15.0 MB (14950312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70f061144b40e66a644bd5968c9a9a1553cb2921c64d62a1226b5a06e60f6a37`  
		Last Modified: Wed, 09 Dec 2026 22:16:22 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
