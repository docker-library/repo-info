## `swift:amazonlinux2023-slim`

```console
$ docker pull swift@sha256:8322eb04aab706c6e6b49dafa9297921c18f71c9ee533165e720ad636d8a208c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `swift:amazonlinux2023-slim` - linux; amd64

```console
$ docker pull swift@sha256:fcd703c3bf0512533a1574a962fb9b7a531eb0ff1ee00814f8dbbee57645c375
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **316.9 MB (316941207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e55bafed1ba5fde8b438cc352a4afcdf94126ac4f31bf849333f4b535021adf0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:54 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 04 Dec 2026 03:09:54 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 04 Dec 2026 03:09:54 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 04 Dec 2026 03:09:54 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Fri, 04 Dec 2026 03:09:54 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 04 Dec 2026 03:09:54 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 04 Dec 2026 03:09:54 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:09:54 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:09:54 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Fri, 04 Dec 2026 03:10:32 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f715918230cd85a8b39559f06e92f89dc8e3e5a687415102f17fc5f6efb94f42`  
		Last Modified: Fri, 04 Dec 2026 03:10:58 GMT  
		Size: 205.9 MB (205880201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd2c1232422f0cc180bf68170d22fecc70160b4eff18368ee933b77c3e20a67c`  
		Last Modified: Fri, 04 Dec 2026 03:10:55 GMT  
		Size: 56.5 MB (56495172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:837584f1f9f2b6ff9f6f99e89461282d2187d1a19266bc4a730db53db61e8132
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7744262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35359667220309fac67de6a02fe1121a2096e1550d875575b134148397880d8c`

```dockerfile
```

-	Layers:
	-	`sha256:b746c435705bae1b1a3e0c13ba2f46185a7f957fca9a8f2b75a4893133bf8198`  
		Last Modified: Fri, 04 Dec 2026 03:10:53 GMT  
		Size: 7.7 MB (7731116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79e33b36f50017a3e2f9b4800f0c51ed04596dace3c7058b921001bb708ea8d2`  
		Last Modified: Fri, 04 Dec 2026 03:10:53 GMT  
		Size: 13.1 KB (13146 bytes)  
		MIME: application/vnd.in-toto+json

### `swift:amazonlinux2023-slim` - linux; arm64 variant v8

```console
$ docker pull swift@sha256:6f41cfd532f235bde1912fa9429eadb0981131fe23bb4e7843c34efefbb830f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **313.2 MB (313184450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50631000ad778d15ffd4093de42b166f791aec25a9a9d1d10f7ae2f5cbaa79d5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:39 GMT
LABEL maintainer=Swift Infrastructure <swift-infrastructure@forums.swift.org>
# Fri, 04 Dec 2026 03:12:39 GMT
LABEL description=Docker Container for the Swift programming language
# Fri, 04 Dec 2026 03:12:39 GMT
ARG SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F
# Fri, 04 Dec 2026 03:12:39 GMT
ARG SWIFT_PLATFORM=amazonlinux2023
# Fri, 04 Dec 2026 03:12:39 GMT
ARG SWIFT_BRANCH=swift-6.4.3-release
# Fri, 04 Dec 2026 03:12:39 GMT
ARG SWIFT_VERSION=swift-6.4.3-RELEASE
# Fri, 04 Dec 2026 03:12:39 GMT
ARG SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:12:39 GMT
ENV SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
# Fri, 04 Dec 2026 03:12:39 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN dnf -y swap gnupg2-minimal gnupg2-full # buildkit
# Fri, 04 Dec 2026 03:13:18 GMT
# ARGS: SWIFT_SIGNING_KEY=52BB7E3DE28A71BE22EC05FFEF80A866B47A981F SWIFT_PLATFORM=amazonlinux2023 SWIFT_BRANCH=swift-6.4.3-release SWIFT_VERSION=swift-6.4.3-RELEASE SWIFT_WEBROOT=https://download.swift.org
RUN set -e;     ARCH_NAME="$(rpm --eval '%{_arch}')";     url=;     case "${ARCH_NAME##*-}" in         'x86_64')             OS_ARCH_SUFFIX='';             ;;         'aarch64')             OS_ARCH_SUFFIX='-aarch64';             ;;         *) echo >&2 "error: unsupported architecture: '$ARCH_NAME'"; exit 1 ;;     esac;     SWIFT_WEBDIR="$SWIFT_WEBROOT/$SWIFT_BRANCH/$(echo $SWIFT_PLATFORM | tr -d .)$OS_ARCH_SUFFIX"     && SWIFT_BIN_URL="$SWIFT_WEBDIR/$SWIFT_VERSION/$SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX.tar.gz"     && SWIFT_SIG_URL="$SWIFT_BIN_URL.sig"     && export GNUPGHOME="$(mktemp -d)"     && curl -fsSL "$SWIFT_BIN_URL" -o swift.tar.gz "$SWIFT_SIG_URL" -o swift.tar.gz.sig     && gpg --batch --quiet --keyserver keyserver.ubuntu.com --recv-keys "$SWIFT_SIGNING_KEY"     && gpg --batch --verify swift.tar.gz.sig swift.tar.gz     && dnf -y install tar gzip     && tar -xzf swift.tar.gz --directory / --strip-components=1         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/lib/swift/linux         $SWIFT_VERSION-$SWIFT_PLATFORM$OS_ARCH_SUFFIX/usr/libexec/swift/linux     && chmod -R o+r /usr/lib/swift /usr/libexec/swift     && rm -rf "$GNUPGHOME" swift.tar.gz.sig swift.tar.gz # buildkit
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dadccc568fe5d4c5ee73ac87a3db34fdbad4ddb1f60cbf230d498f7cca9e21b`  
		Last Modified: Fri, 04 Dec 2026 03:13:44 GMT  
		Size: 203.8 MB (203847306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f312dd73c3d909f12925facc491e75bcf2863da8b8ec607cde4611d9bea2b829`  
		Last Modified: Fri, 04 Dec 2026 03:13:42 GMT  
		Size: 55.9 MB (55887775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `swift:amazonlinux2023-slim` - unknown; unknown

```console
$ docker pull swift@sha256:dd7f071b05fff9205a06559bd35a1da9065a49be9f2c19c618e834b95f527331
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.7 MB (7743876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9237d0ff6c893b06637d13edbe81453ff220d9a20cba77527e7230bd84ed6ae`

```dockerfile
```

-	Layers:
	-	`sha256:38da540ca5a5c435a58135cc00072c405e057f4d7a11a352c31319adb2365d40`  
		Last Modified: Fri, 04 Dec 2026 03:13:40 GMT  
		Size: 7.7 MB (7730623 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:246b7c8e4daad6345564b07bf056850b6e37f26aaf2736bea0e712d4d57123d3`  
		Last Modified: Fri, 04 Dec 2026 03:13:39 GMT  
		Size: 13.3 KB (13253 bytes)  
		MIME: application/vnd.in-toto+json
