## `swift:amazonlinux2023`

```console
$ docker pull swift@sha256:112582a28d15e94500add3be2d1c233ccee43eaf05bf3d6a87dda8c231f84956
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023` - linux; amd64

```console
$ docker pull swift@sha256:788ae85604402452499a254a1aec765e3c5da9359aa7949c9f0f702e283b661c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1605000454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d98e6d398265ead45c0d74867ecb4ab212fb9f3969b34e63f4349a5bbe34cd58`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:25:21 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 26 Dec 2026 23:25:21 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 26 Dec 2026 23:25:21 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Sat, 26 Dec 2026 23:25:31 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 26 Dec 2026 23:25:31 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 26 Dec 2026 23:25:31 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 26 Dec 2026 23:25:31 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 26 Dec 2026 23:25:31 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 26 Dec 2026 23:25:31 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:25:31 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:26:10 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Sat, 26 Dec 2026 23:26:10 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:593f48fec664a1584a9071eecd91a0b96269ed16bfbcdc0efdd4a8ba6abae8da`  
		Last Modified: Sat, 26 Dec 2026 23:29:03 GMT  
		Size: 334.8 MB (334822416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dcd97519f0c8e99069e4bd5c826b760eb8f64ff0fbf66f24f371a92b96e37cb`  
		Last Modified: Sat, 26 Dec 2026 23:28:58 GMT  
		Size: 33.0 MB (33043386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b4ffd00057557e1c2a3e4e9e9d074fd0ceb9d6c32bd4f1bd9ad2802fde89bd9`  
		Last Modified: Tue, 15 Dec 2026 19:14:19 GMT  
		Size: 1.2 GB (1182486325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c372ab42776a84aa33c579d8708138759a0906b03a8c8c5d238fc91c2c66c368`  
		Last Modified: Sat, 26 Dec 2026 23:28:56 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:d6e79552b357a0ff88581212a1bc8a88a5b545a0632b66c6345727ec9cf29bf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.2 MB (15212425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:869f845eeba352434c0a82f2a6f3944306a446b870693380bbedb956e3b32617`

```dockerfile
```

-	Layers:
	-	`sha256:df81ac62aad89e5dc62b596a2d68f7eff00ba6ded4dedc15630cfd492d8e6892`  
		Last Modified: Sat, 26 Dec 2026 23:28:57 GMT  
		Size: 15.2 MB (15196183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b434df8f1e364db1a914ed02c9411fd8dae61bbf52ce8289aa78d5ae7420817d`  
		Last Modified: Sat, 26 Dec 2026 23:28:56 GMT  
		Size: 16.2 KB (16242 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:bc68969ea15b0efaf8c4a3ca180a236e820d228d9794ffd3b7eb96c4aadfcb68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.6 GB (1586825324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:787bc87649cdeee37139729f934acfde379122d53d76e08cf9f7e48b71e86839`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:32:05 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Sat, 26 Dec 2026 23:32:05 GMT
LABEL description=Docker Container for the Swift programming language
# Sat, 26 Dec 2026 23:32:05 GMT
RUN dnf -y install   binutils   gcc   git   unzip   glibc-static   gzip   libbsd   libcurl-devel   libedit   libicu   libstdc++-static   libuuid   libxml2-devel   openssl-devel   tar   tzdata # buildkit
# Sat, 26 Dec 2026 23:32:17 GMT
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Sat, 26 Dec 2026 23:32:17 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Sat, 26 Dec 2026 23:32:17 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Sat, 26 Dec 2026 23:32:17 GMT
ARG SWIFT_BRANCH=swift-6.4.4-release
# Sat, 26 Dec 2026 23:32:17 GMT
ARG SWIFT_VERSION=swift-6.4.4-RELEASE
# Sat, 26 Dec 2026 23:32:17 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:32:17 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Sat, 26 Dec 2026 23:32:56 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && echo $SWIFT_BIN_URL     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && tar -xzf swift.tar.gz --directory / --strip-components=1     && chmod -R o+r /usr/lib/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
# Sat, 26 Dec 2026 23:32:56 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.4-release SWIFT_VERSION=swift-6.4.4-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN swift --version # buildkit
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3182d77a746aee9ec4ddd95de1466d5b50507e7b50e3769af5dd9a49d13c075`  
		Last Modified: Sat, 26 Dec 2026 23:35:30 GMT  
		Size: 325.3 MB (325295853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:689de06d641c43f972f472c7fa31a96cf2a4139195be767788f6901fed75d14d`  
		Last Modified: Sat, 26 Dec 2026 23:35:25 GMT  
		Size: 32.7 MB (32676583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0afd29112cc04785b145abb7ec7eda344773dde29d170d22d99f40a5b240048`  
		Last Modified: Tue, 15 Dec 2026 19:13:58 GMT  
		Size: 1.2 GB (1175341088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1db14dae7c8c958bfa6915d9966ef88a104c0fbf3755b3c11c312219d29bb1de`  
		Last Modified: Sat, 26 Dec 2026 23:35:24 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023` - unknown; unknown

```console
$ docker pull swift@sha256:9c936bc7da40a28cb11201be195a41f25c8198dde917ba7dbb272f69ceed60a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.1 MB (15081726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6246006d1cb17fe2b3a2b1b656ae16a72f241854c9264c9610bb946be68001d`

```dockerfile
```

-	Layers:
	-	`sha256:05e3f944a474d64819f2f9fe5ddb08a1c8170aaa6573f27ce6295035783c989b`  
		Last Modified: Sat, 26 Dec 2026 23:35:24 GMT  
		Size: 15.1 MB (15065346 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6dceeaf787c18adc1435d12f858267327e020240d6376781073e26afd2f0f63`  
		Last Modified: Sat, 26 Dec 2026 23:35:24 GMT  
		Size: 16.4 KB (16380 bytes)  
		MIME: application/vnd.in-toto+json
