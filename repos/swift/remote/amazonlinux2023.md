## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:bdd6da34cedd83d49407821ae0a42a81f4c83f1acb1389645acdeb4322d7f98d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:0ac3518db2761f61a27d08c8ceb6c47334d49162178f7e166aac7792909e1012
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1601767770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdd80100480352692605794b8be6aea84689af5028cf812ea5565526874307c7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:55:31 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 03:55:31 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 03:55:31 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Wed, 16 Dec 2026 03:55:41 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 16 Dec 2026 03:55:41 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 03:55:41 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 16 Dec 2026 03:55:41 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 03:55:41 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 03:55:41 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:55:41 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 03:56:20 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 16 Dec 2026 03:56:21 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856a0329044b29b72eb0db043d47fa5ae95eee35d0464e346cf93769ef45edf7`  
		Last Modified: Wed, 16 Dec 2026 03:59:20 GMT  
		Size: 331.6 MB (331612166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:701668289a54f3499b8be2bd8677d7d0d73bcc05c997da347a1e21c8858d216e`  
		Last Modified: Wed, 16 Dec 2026 03:59:14 GMT  
		Size: 33.0 MB (33045214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b4ffd00057557e1c2a3e4e9e9d074fd0ceb9d6c32bd4f1bd9ad2802fde89bd9`  
		Last Modified: Tue, 15 Dec 2026 19:14:19 GMT  
		Size: 1.2 GB (1182486325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c7c955154a8a98d3ccd08893e47a62860091e80e7b7189eff17e9e6e5718374`  
		Last Modified: Wed, 16 Dec 2026 03:59:12 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:f8b04dce96af45560d7af3719a631234612ba5e0806401bab183d1f91005bc8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 MB (15212424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2c9f2b59dfe78646afa9e92fb48e51e152a97d20f79a2d9b9b3814d20fdb100`

```dockerfile
```

-	Layers:
	-	`sha256:f4fe9e600bf3772774b640b5d6f2b9781e0d1b0cfee22f817a3be95115e73c49`  
		Last Modified: Wed, 16 Dec 2026 03:59:13 GMT  
		Size: 15.2 MB (15196181 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c9036da15c67d8e7b0734f9d18e2732d3895a4c0c4a3cac85aa75c50c0bee1e`  
		Last Modified: Wed, 16 Dec 2026 03:59:12 GMT  
		Size: 16.2 KB (16243 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:a103df8d1dd6a02239faa9334608c44bcca130911914fab579146cccbf65c11b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1583701057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd9963ec031553920ecf13f5d3960cfadc037f4db6483c8ad2f7b8c396ed52be`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:26:03 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Wed, 16 Dec 2026 04:26:03 GMT
LABEL description=Docker Container for the Swift programming language
# Wed, 16 Dec 2026 04:26:03 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Wed, 16 Dec 2026 04:26:15 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Wed, 16 Dec 2026 04:26:15 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Wed, 16 Dec 2026 04:26:15 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Wed, 16 Dec 2026 04:26:15 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Wed, 16 Dec 2026 04:26:15 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Wed, 16 Dec 2026 04:26:15 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 04:26:15 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Wed, 16 Dec 2026 04:26:53 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Wed, 16 Dec 2026 04:26:54 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de62b79369bf013df385d9f09d5de762775a1525cc67abe647b79e50aa91f5c9`  
		Last Modified: Wed, 16 Dec 2026 04:29:33 GMT  
		Size: 322.2 MB (322198001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfc2f1d21c7fc3a4fad4c835f6a50e4201a5964cbb2a0682b51ff0e53cdd5db4`  
		Last Modified: Wed, 16 Dec 2026 04:29:28 GMT  
		Size: 32.7 MB (32674000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0afd29112cc04785b145abb7ec7eda344773dde29d170d22d99f40a5b240048`  
		Last Modified: Tue, 15 Dec 2026 19:13:58 GMT  
		Size: 1.2 GB (1175341088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5dcfd6bee39d17b23439afb360ca681411a8921b974eef7b866def2a751a773`  
		Last Modified: Wed, 16 Dec 2026 04:29:27 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:ea9544c97c9116092c817baed8da652b1da80dbc0ba3d3e226c004a4d10c365d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15081724 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64a5e128de85b13ac3b887b18b26317b02b1da8b228dd5c0d03ead7bbe126945`

```dockerfile
```

-	Layers:
	-	`sha256:404d7c181eadcfe7c62a67078430ec36860683013b74d3fbd092a394079a2775`  
		Last Modified: Wed, 16 Dec 2026 04:29:28 GMT  
		Size: 15.1 MB (15065344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:757bd95e79c1d02d4321258309397e5361d61811ff4cfa7e8495d3a63074039b`  
		Last Modified: Wed, 16 Dec 2026 04:29:27 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
