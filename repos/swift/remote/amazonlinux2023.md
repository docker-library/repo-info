## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:63ecc7d71174c100a57518cc4b28e9522cb1d7de41d164387fe23fe574e21a1b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:7042ea1964b9289962e00760c0a14c89c7caa7b53d8cf20a06151ae7ab6eba55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1601768926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6c6258bebf8372feeb6b5ab94a13b5c85fa4f04d3be2df67840d1e3a8c61fe8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 19:09:54 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:09:54 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:09:54 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Tue, 15 Dec 2026 19:10:01 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Tue, 15 Dec 2026 19:10:01 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:01 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Tue, 15 Dec 2026 19:10:01 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:01 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:01 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:01 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:44 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:10:45 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7234a165752c3d31afdacd1e0dfa46df584f4d95ca627ca46a46d750b7c3c4f2`  
		Last Modified: Tue, 15 Dec 2026 19:13:23 GMT  
		Size: 331.6 MB (331613900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a65988f14e3d339fbd55f96b716ed8e6068c5fda01feed3b2317cee06541ae7`  
		Last Modified: Tue, 15 Dec 2026 19:13:09 GMT  
		Size: 33.0 MB (33044636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b4ffd00057557e1c2a3e4e9e9d074fd0ceb9d6c32bd4f1bd9ad2802fde89bd9`  
		Last Modified: Tue, 15 Dec 2026 19:14:19 GMT  
		Size: 1.2 GB (1182486325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2be1229c03282bbdf216403e514690e8ee1da327a649d67a1eeeaead40d2b9b`  
		Last Modified: Tue, 15 Dec 2026 19:13:07 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:b2e5beb78ac4ceb0c0bc5c407af17d4a1ce7988b9b565499faeca949d5aca3e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15096502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d20291ecfa5f847ecd8568663db0883f605a4c5ddfd2d9e495e854dbe38cebf`

```dockerfile
```

-	Layers:
	-	`sha256:b7c14f58b53ac10ba19da57b201ebf28733037b35e7ccc0f259e9058dc375077`  
		Last Modified: Tue, 15 Dec 2026 19:13:08 GMT  
		Size: 15.1 MB (15080259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11928d7294aa43b56e01fa118dc3099f63ced9597ac9bf296a5db562b452d245`  
		Last Modified: Tue, 15 Dec 2026 19:13:07 GMT  
		Size: 16.2 KB (16243 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:4f3475f248ea0779589018fa011892524af5938113e6607d1957a948f67b60b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1583701518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5052fc59cdf2ee81db6919394f60e53ccce0ed3de503280e255cb67978dc9e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Tue, 15 Dec 2026 19:10:04 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Tue, 15 Dec 2026 19:10:04 GMT
LABEL description=Docker Container for the Swift programming language
# Tue, 15 Dec 2026 19:10:04 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Tue, 15 Dec 2026 19:10:15 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Tue, 15 Dec 2026 19:10:15 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Tue, 15 Dec 2026 19:10:15 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Tue, 15 Dec 2026 19:10:15 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Tue, 15 Dec 2026 19:10:15 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Tue, 15 Dec 2026 19:10:15 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:10:15 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Tue, 15 Dec 2026 19:11:01 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Tue, 15 Dec 2026 19:11:01 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3639de2c6a7e986f64e33b01342f8dfb796e01bb37f5ed5e5b625c13415616`  
		Last Modified: Tue, 15 Dec 2026 19:13:44 GMT  
		Size: 322.2 MB (322197877 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8087a59c286af4b0f6da5cf8fa6dd0f33c4b2d2c094977f91948b7c02fc5d545`  
		Last Modified: Tue, 15 Dec 2026 19:13:34 GMT  
		Size: 32.7 MB (32674590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0afd29112cc04785b145abb7ec7eda344773dde29d170d22d99f40a5b240048`  
		Last Modified: Tue, 15 Dec 2026 19:13:58 GMT  
		Size: 1.2 GB (1175341088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8497f779df7e080f8712e3723f769af24133bbe7d8696f7c219c20901dcb8a28`  
		Last Modified: Tue, 15 Dec 2026 19:13:32 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:3696f79af0714370076f3f4baad13c7c43e964f4408d6229d6e6fd288b5102ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.0 MB (14966692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:743ce7b174b064b0b177dbd4a074ba2f55b68994ede5ac60fc8e95239a325d87`

```dockerfile
```

-	Layers:
	-	`sha256:b9696a112d424a2ae508fb0ec6bd77c3e9add0708d11ce2df639cb0a79f1cad5`  
		Last Modified: Tue, 15 Dec 2026 19:13:33 GMT  
		Size: 15.0 MB (14950312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20b754dd31251c8255577eecd0aec856253aeb17d949bbe0b77fc03610b1d513`  
		Last Modified: Tue, 15 Dec 2026 19:13:32 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
