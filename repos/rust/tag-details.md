<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `rust`

-	[`rust:1`](#rust1)
-	[`rust:1-alpine`](#rust1-alpine)
-	[`rust:1-alpine3.22`](#rust1-alpine322)
-	[`rust:1-alpine3.23`](#rust1-alpine323)
-	[`rust:1-alpine3.24`](#rust1-alpine324)
-	[`rust:1-alpine3.25`](#rust1-alpine325)
-	[`rust:1-bookworm`](#rust1-bookworm)
-	[`rust:1-slim`](#rust1-slim)
-	[`rust:1-slim-bookworm`](#rust1-slim-bookworm)
-	[`rust:1-slim-trixie`](#rust1-slim-trixie)
-	[`rust:1-trixie`](#rust1-trixie)
-	[`rust:1.101`](#rust1101)
-	[`rust:1.101-alpine`](#rust1101-alpine)
-	[`rust:1.101-alpine3.22`](#rust1101-alpine322)
-	[`rust:1.101-alpine3.23`](#rust1101-alpine323)
-	[`rust:1.101-alpine3.24`](#rust1101-alpine324)
-	[`rust:1.101-alpine3.25`](#rust1101-alpine325)
-	[`rust:1.101-bookworm`](#rust1101-bookworm)
-	[`rust:1.101-slim`](#rust1101-slim)
-	[`rust:1.101-slim-bookworm`](#rust1101-slim-bookworm)
-	[`rust:1.101-slim-trixie`](#rust1101-slim-trixie)
-	[`rust:1.101-trixie`](#rust1101-trixie)
-	[`rust:1.101.0`](#rust11010)
-	[`rust:1.101.0-alpine`](#rust11010-alpine)
-	[`rust:1.101.0-alpine3.22`](#rust11010-alpine322)
-	[`rust:1.101.0-alpine3.23`](#rust11010-alpine323)
-	[`rust:1.101.0-alpine3.24`](#rust11010-alpine324)
-	[`rust:1.101.0-alpine3.25`](#rust11010-alpine325)
-	[`rust:1.101.0-bookworm`](#rust11010-bookworm)
-	[`rust:1.101.0-slim`](#rust11010-slim)
-	[`rust:1.101.0-slim-bookworm`](#rust11010-slim-bookworm)
-	[`rust:1.101.0-slim-trixie`](#rust11010-slim-trixie)
-	[`rust:1.101.0-trixie`](#rust11010-trixie)
-	[`rust:alpine`](#rustalpine)
-	[`rust:alpine3.22`](#rustalpine322)
-	[`rust:alpine3.23`](#rustalpine323)
-	[`rust:alpine3.24`](#rustalpine324)
-	[`rust:alpine3.25`](#rustalpine325)
-	[`rust:bookworm`](#rustbookworm)
-	[`rust:latest`](#rustlatest)
-	[`rust:slim`](#rustslim)
-	[`rust:slim-bookworm`](#rustslim-bookworm)
-	[`rust:slim-trixie`](#rustslim-trixie)
-	[`rust:trixie`](#rusttrixie)

## `rust:1`

```console
$ docker pull rust@sha256:6590ddf2e9f6a8a3a6e7d5af0f51f8c2634760e14a744ecbde8ab8023ad5fc0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:1` - linux; amd64

```console
$ docker pull rust@sha256:8bece81029a52ffc1e021b36a8488a00df85aed23332054ac1040d83d6f23e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.8 MB (604772618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11971d4a005f8d9b9a2a8fe3174dad7bdba942967f39c201e58f41ee5a7d7f8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:38:10 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:10 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:10 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd3394925678353fec`  
		Last Modified: Sat, 19 Dec 2026 04:16:26 GMT  
		Size: 237.5 MB (237546633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8b1c41ce07223f045d36adddce68aa36efb7077dd8f7592c79a5771c1bba08`  
		Last Modified: Sat, 19 Dec 2026 05:39:10 GMT  
		Size: 224.1 MB (224089805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:c432c2322eb43a9ee69b04af3a3d8b4d1189d7a3064c25e1daae236ed16fcafa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17518635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec1c9d3e754bad69e47b445f94e2ea67d37f4d8626116239f2e8df69cd6ca80b`

```dockerfile
```

-	Layers:
	-	`sha256:2ece956b33792a64b19638dcb96218bd85d603490262929ec6720d0856e8163b`  
		Last Modified: Sat, 19 Dec 2026 05:39:06 GMT  
		Size: 17.5 MB (17503220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8135681c042150a0f6a8b1ab240b2b1125b180cb7723bee035ca089e8247c4d6`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; ppc64le

```console
$ docker pull rust@sha256:3433f5340e3e6d3a33094af95a28e415056d3ac6f5dcfd17dd3676d6cec485c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.3 MB (686292775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f9146e9a570c8749dc57589922f9828531499875c68300dcb5fdcdbda31db28`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568dde57ac282a29f8a8331a8f0c81bf2188a41589529d946eced1c86ec1b925`  
		Last Modified: Sat, 19 Dec 2026 14:54:15 GMT  
		Size: 232.6 MB (232629364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21fe3885706df54180fb5ea6566b972ad2d99f66c832ef7a5f9d114ee923c5d`  
		Last Modified: Sat, 19 Dec 2026 20:53:32 GMT  
		Size: 300.0 MB (300045759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:f7f0681f215bc68a5bb74d6598862347210d0c1352a6b058992db1545d181486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17501068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a69c61205c12a40b328a1b340c762c3764f1ce306832b2a781fd8b75c467b2d1`

```dockerfile
```

-	Layers:
	-	`sha256:b27b115b60ed65ce2874746bb84149cd58cd64f38b736212b5a4dadb50146259`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 17.5 MB (17485585 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41aff8455e05e0f2fd825bd21fc23e4a0e8edf6998dc08aa93a3a6d3c4d37a69`  
		Last Modified: Sat, 19 Dec 2026 20:53:25 GMT  
		Size: 15.5 KB (15483 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; riscv64

```console
$ docker pull rust@sha256:755188d06ccc67d863795bbd7bedac1fcacda15faca19e6c04673f7b104dc573
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **744.0 MB (744019798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980a753bc66316decec788c9dc99efdd00657506839f499384b5af18460cdf9a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:50:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 07 Dec 2026 01:46:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 07 Dec 2026 01:46:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 07 Dec 2026 01:46:05 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='b1c8cb14e30889e7e2999e6b69e62d9e9b9ffc0f4df8180564d306d9680e6c55';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='3d5771c716551ee55368be40e02859705f06d725b31df07c15e3593be2d2a5de';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='9f608c142e0e38a78957d0661ba1dfaf0b6fb37184cfaa4b9a0aa57af6184282';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='ef58377096e940ed8ba0d7f8841e6d125922d9d218e04897a05b7f667cf6f5c5';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='d5b321db031525fbee38b736846f07a16df22b354a1964bbb79ff83495dbc0c9';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='df1762614062280a326ac988019ed1f8ceebeafa5fac95164a7201ff10e31d4b';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='e4a960952692ac3dfb5fa4f74e593517241b83e43a93fbdcf2213c811748f1ae';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a06765c47d4d26fd16ceaf411616502f5d47dc796b2c1b42f6cf0bdc0d9c49d`  
		Last Modified: Sat, 05 Dec 2026 13:07:28 GMT  
		Size: 329.5 MB (329524077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315cbb0db705f0f56f341dd61638ebacf7722ab7067df46131b117b5cd80d819`  
		Last Modified: Mon, 07 Dec 2026 02:01:09 GMT  
		Size: 274.9 MB (274907910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:32e926c4a870b114b350bb5231e679e290396eb5fb91e46884dadba94ae770e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17278145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fb3a9d0e1c13968ac43e09951b25defc1bbfa65947d610063d59e841f9bf382`

```dockerfile
```

-	Layers:
	-	`sha256:2e344ecc02dbaa39bddcde7ef2508ddadc3f08c16a14b2c617582d9230cd8ef6`  
		Last Modified: Mon, 07 Dec 2026 02:00:30 GMT  
		Size: 17.3 MB (17262668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b867e6d3a3421d7d180ee4c86586734e19eb2dfd16ea105c3f71706548f8de`  
		Last Modified: Mon, 07 Dec 2026 02:00:26 GMT  
		Size: 15.5 KB (15477 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1` - linux; s390x

```console
$ docker pull rust@sha256:55e0d26a76e25797151304014e6cd174f4be569bb1b77032ecbddcb0af7c56b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.5 MB (654477324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64731ea8101de7f0de1a5b0e2d94ffed8675c93fc709f32a10212834bdfc9df7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:50:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 06:50:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 06:50:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec48c6f751f7c563e2004e6ff4b3b8fcf79fe43cb3bc7b2bc8c3dfdccea4f5a9`  
		Last Modified: Sat, 19 Dec 2026 05:12:32 GMT  
		Size: 207.9 MB (207948056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57cb56826a4e87db48ab806f2c0871d33449791fc51787b7ab3d5c0f4f541bfc`  
		Last Modified: Sat, 19 Dec 2026 06:52:00 GMT  
		Size: 301.3 MB (301303863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1` - unknown; unknown

```console
$ docker pull rust@sha256:6ac5e1526aa949e3cd10f8760577d2f342acb4f5e3c6ef20f4ea97b691fea484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17286445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a03cb35d4f11417bf44e1a5ce66765a3e8291915be911f9c6b9d9f1b8b882b`

```dockerfile
```

-	Layers:
	-	`sha256:7a17a122a3e41b5536c92541002f9ded29ca777502a52d0fbcf0e81bd1d86bec`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 17.3 MB (17271030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af02d5795e989c56562ef5020a03df616f832108a4d620fa2a98d3e0a684e5e5`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-alpine`

```console
$ docker pull rust@sha256:5ae9033c41e3c7a416c4f3bb2599be3c4362c479c87001242cb51f0a7146837d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:1-alpine` - linux; amd64

```console
$ docker pull rust@sha256:6e755102b9e4a18a3c93569df0ea75c38881c9d1e4d82d46521835dc09e16095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354186924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6483d7ec41457c44df0d47ff4ed575601bfc60d82f29a4eb37363d39d8e18e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8ade898633330886c8baa41f56ec6f631841a0e8aac6df7e73b37bab949aec`  
		Last Modified: Thu, 17 Dec 2026 22:37:51 GMT  
		Size: 75.0 MB (75043820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347c4c011070cd573d3e09d3925b571b9f4813f37b12087536536681e9fd0dc0`  
		Last Modified: Thu, 17 Dec 2026 22:37:55 GMT  
		Size: 275.3 MB (275269287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:28d450cc6c3332b1b801e3c08e0ab636af4f73b46fc721e3b232e675e80646c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41353c059e6182c2f6d56dd946ee08a3afccd16f5dce04bbb733151e97c50fdc`

```dockerfile
```

-	Layers:
	-	`sha256:6f4329cc7e0dd8a81c5fa56c227de66747dfbcc22939faba1d70e99904c304e1`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cac3aece83c222db16c74b03e5a93277d38cccb303b401e33d4a6532b339e8d`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; ppc64le

```console
$ docker pull rust@sha256:72a44113cf801657fd7802f10fc776670a913200b1318d28f21f059347d4d869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369471325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f835a45ede82222077ccc2b60055a91c59df5dacabf89f8868417e0c325d30c0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 06:33:25 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 06:33:25 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 06:33:25 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:27:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66935c83cf251616862b6739eb8c057d1308d616e36a4d3f3ffec722288bce57`  
		Last Modified: Wed, 16 Dec 2026 06:35:56 GMT  
		Size: 66.4 MB (66361900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74d4221b6a3f06bd2bf74bfcc63308be6e26641e62463c655206d6c05f1c118a`  
		Last Modified: Fri, 18 Dec 2026 00:30:23 GMT  
		Size: 299.3 MB (299270844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:360dcb9f7ed8e8709c8d579c51a4c9d00cc569dd954e5f999cd391fe09b3f685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5024f5fb1e2687f32662dd057fb3b9762d4b642b75c141b6ed03d0073395e45e`

```dockerfile
```

-	Layers:
	-	`sha256:9d0d76259442da51d8d17dc54ad2c6969ef36493d7f5609b9a85c22803372860`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62dc8e2c19db64b11cb13a110ca5c3a9628e354471f369a41b261181268e8429`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; riscv64

```console
$ docker pull rust@sha256:6f2419b6dd851926862bdeb71cefaaaf4d36d6bafc3d07fb6c7039dcda0e8237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361183639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c5e2458ba3a9ea93c1d96248284685ce56263e7be5d841418f4cd1435b6457`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:30:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:30:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:30:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:32:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95bada61f9a846919c67bd4973d6f1e999c50f39e2ab318497cb5848ab70d972`  
		Last Modified: Sun, 20 Dec 2026 10:48:14 GMT  
		Size: 82.7 MB (82704903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1b657e41ac30b0f71d5080bf5a4544d0f9d25ce3be2fb859951aa8aeba44b23`  
		Last Modified: Sun, 20 Dec 2026 10:48:42 GMT  
		Size: 274.9 MB (274879484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:e18de2110a3861c0cbba2cfb964eec3684fd9d8bb2a987895916f4966d730739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1069352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2c0ea1a26e246774bad360ddcd532b81eff47b16692d8e46459738db034881`

```dockerfile
```

-	Layers:
	-	`sha256:b539b342afe2a1bb253ecd1b936e277144c990276fb898edb6ba6c58acf01ab8`  
		Last Modified: Sun, 20 Dec 2026 10:47:50 GMT  
		Size: 1.1 MB (1055289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4d12037ca4b411324e37b1abbf7910720c5f6961dd29d49edfd5170aa20cac4`  
		Last Modified: Sun, 20 Dec 2026 10:47:49 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-alpine3.22`

```console
$ docker pull rust@sha256:25daa0d985cc9dee163b55a4135276024ea4f3c3cdcdb92f32e435750afced16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:1-alpine3.22` - linux; amd64

```console
$ docker pull rust@sha256:3c6e6ef6ed7f769c3570469f7b7059318730df01099819c1168c161905b2d566
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344071237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:209111ffdd255ee38308be4adfe409a1fc1b2645c1c3b834ac0ef86eb46adb3b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:35:39 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:35:39 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:35:39 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:35:57 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc1cde3be999268eda851c6f5a022dacb0c7b4deea58c124a43d50a79f335138`  
		Last Modified: Thu, 17 Dec 2026 22:36:56 GMT  
		Size: 65.0 MB (65007550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4444de2691fb70304f50ec9177ecd3a3e11b193b2be9fed7407ed398d0d7e288`  
		Last Modified: Thu, 17 Dec 2026 22:37:01 GMT  
		Size: 275.3 MB (275269312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:6a90e55218d8f17bf20f13b54e3242b441a7aac9af8f8497b154771085562147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **972.7 KB (972701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:349fcb4a4e1152734dfd26b30f00287e58e649b6ca0efc3ce9f2a78699b39823`

```dockerfile
```

-	Layers:
	-	`sha256:c60d22b808c89524cca296f431c6870fec7a917bfada144c056eb980c42d0012`  
		Last Modified: Thu, 17 Dec 2026 22:36:53 GMT  
		Size: 959.9 KB (959916 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42168bd15346544bba8ef11fcd79f72fd1ebede99256b816cd1c8fde9bfdfdb3`  
		Last Modified: Thu, 17 Dec 2026 22:36:53 GMT  
		Size: 12.8 KB (12785 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:544a49b5f3da997fe4df5ac3b1f57a48b8dfbbd13b0887b7e40195eb87c03558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.3 MB (348276067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2ad345f592e80762122a7b186eb84381f1e1a914d6d22144449392bcdace602`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:00 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:00 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:00 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:14 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df35d0f04106950dd1a44e276a69810ae7dfffbf6633f58ef967d53f26d5a603`  
		Last Modified: Mon, 28 Dec 2026 22:03:15 GMT  
		Size: 61.7 MB (61682400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d84bc5c31da78319dbbae295dee7d251f9253279f4c8dd18b7159702f37c428`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 282.5 MB (282466282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:80d2bb5e145efdf712eb6f0948299d77c3627c7b5587ea2f7073bf2f32fe5ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1052397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054ff2750327be44bfb90a198e35324eb8d57ff0c994e723fa37eae9b0aedd93`

```dockerfile
```

-	Layers:
	-	`sha256:d7ef485cecb4907b9b193d603bbccb3d9b4b8fca0a4158a8141f67e8bf0f216e`  
		Last Modified: Mon, 28 Dec 2026 22:03:12 GMT  
		Size: 1.0 MB (1039493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70a7ff5e0d19d6ceb4340062841b7fff4bf351bf741a716814a1176a081f3f5d`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; ppc64le

```console
$ docker pull rust@sha256:73de31dd1f8b05ea62749b15ddf04432cf33fa2d4e6cbb9f5768b63e415e476e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.5 MB (364483253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971894b4483782df6d6054a1ac00e2afefb60e53c67a95c02d1a42aecb56ef5c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:11 GMT
ADD alpine-minirootfs-3.22.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:11 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:22:47 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:22:47 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:22:47 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:23:12 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4be1a473c77a45524d8389eeb78602a090c801a1ec4c4187ac5060cd906c4712`  
		Last Modified: Thu, 05 Nov 2026 20:44:20 GMT  
		Size: 3.7 MB (3725514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33d271ef93ea3b293c969e2eeab608e80fe8ac62dac9706396fbb12b47bd0d7c`  
		Last Modified: Fri, 18 Dec 2026 00:25:43 GMT  
		Size: 61.5 MB (61486909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0d51d8afdcbc2da1df9a19b3a46e8331c73bfadbf62068f9c0d20d06b309dcc`  
		Last Modified: Fri, 18 Dec 2026 00:25:49 GMT  
		Size: 299.3 MB (299270830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:862532e64c3dfb160d19518a65c9855c4f5bda1c78c0df09db5ae5340abfeeff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **986.6 KB (986637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db000526c05ac453bead24a6b0d8ad4fe7055c47b3debc76b2cd0da65041740f`

```dockerfile
```

-	Layers:
	-	`sha256:6c0c2417807dddb50fc86320c5f36049d65efabf93d13fd2ef84d2db7316e850`  
		Last Modified: Fri, 18 Dec 2026 00:25:40 GMT  
		Size: 973.8 KB (973806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48b58d8daadea247182e1a2a675c73dbc81039a86ed06a6540acf9df77cc52ab`  
		Last Modified: Fri, 18 Dec 2026 00:25:40 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; riscv64

```console
$ docker pull rust@sha256:4314a7f07ac949e4a93ac0460de5a7697d67a155886c0ba6ad9c12429de05c33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352776584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5552853a4775b261a450358a80ca056a0f5bbdc193fec82feabc0518cd67d831`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 09:35:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 09:35:24 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 09:35:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 09:36:27 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a47007a19bcfa689531ad32e31367b7796f3ed3e8c4d66f5e6e50e9608a636f1`  
		Last Modified: Sun, 20 Dec 2026 09:52:17 GMT  
		Size: 74.4 MB (74384197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:011bf4c400a49cf8dfdb67a224dce93969c01ded00a46a1c76c61ae163bf852a`  
		Last Modified: Sun, 20 Dec 2026 09:52:46 GMT  
		Size: 274.9 MB (274879461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:a708cb82317d7543336a997275b16ef3daa8c9e9480984373380aaff691730a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1040090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3b1afa1c5d0dfdb402ba9509af05881c28972adcaa09dcc0325134fd27e144`

```dockerfile
```

-	Layers:
	-	`sha256:7c622fb913287a2c3a33530c3f7dd47b4890fe063ad2c363dfb9ab677c27acc0`  
		Last Modified: Sun, 20 Dec 2026 09:51:54 GMT  
		Size: 1.0 MB (1027259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd2f5f89b2999a66fd88aa46163cdc1a816fcea4c064c7b078b86133c4b79728`  
		Last Modified: Sun, 20 Dec 2026 09:51:54 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-alpine3.23`

```console
$ docker pull rust@sha256:30b09a839c0046f84ed67bc384f4420d7b49d188491cb21b10658fadf193df34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:1-alpine3.23` - linux; amd64

```console
$ docker pull rust@sha256:7a63043130e60588bd3cd2503ece8458ba89b9f7e7f7b1c2d39f57ce436449af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354161038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e88f2c965e01b7fc0e10667bda0d5f9a8cc3f446f2a460d84ac9431a4f7014fa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:08 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:25 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf39f3f92e05b363c5217f42aa5cdafa9e63ca840c8e8d6426b7cc9bb6b8c6b`  
		Last Modified: Thu, 17 Dec 2026 22:37:19 GMT  
		Size: 75.0 MB (75039092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1a9d0a9d0b30420eafc57a4fae7ef37940ebc206eb8f0ba4e9b26dbad2ed7d5`  
		Last Modified: Thu, 17 Dec 2026 22:37:25 GMT  
		Size: 275.3 MB (275269357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:1819337770aa4d93da796b30476db61aa677ceb8485bda998670cfdf720cbac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1016338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f5c492a9f9a60622c57daa94161961390f1f63b70a803d8879cd9c420395e2c`

```dockerfile
```

-	Layers:
	-	`sha256:6ff50a33480bed88aa0ed09f8cd8a5d49afa014348cbc8d4ec5796f85a48664b`  
		Last Modified: Thu, 17 Dec 2026 22:37:16 GMT  
		Size: 1.0 MB (1003553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f7682eb2741ab01f320a03fc4243145d338c76facded54d8946b89d72df6480`  
		Last Modified: Thu, 17 Dec 2026 22:37:16 GMT  
		Size: 12.8 KB (12785 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:dd08ab032fd68913e8f1df02e56c2e49cb7cd45abc5a332d7905de2800bbdb9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353118805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0db920122013e2f34531d0a1c44f148f93c98ef8bf8c2b3fd5863dc5a1e429`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:02 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:02 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:02 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:16 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239954ab8d3bdfd211ad18911ca8c5f377d77c0973e724b1f1d0eddf472a4e12`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 66.5 MB (66462373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12fdf6dd9acb0ce47586bb0237595c538958b0bda0e1611609e121bf4af25a`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 282.5 MB (282466211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5edc8cf49b2aa36dc2fdafd7adf51b4642e5f6349878d26788156b065b894672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1075719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3ca3d9104d72662ab38f2ba090c7188e40d1e13464a3a551e54a8c3afc0bbc`

```dockerfile
```

-	Layers:
	-	`sha256:1e559e5f596899206a30e08c732d27e11d7d07e19ad8f5a7a4a3676a3a58e7fc`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 1.1 MB (1062815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0dbe91e270db8a3d52a50a0502164777a7dc69fa8776484517627522fe2b17a8`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.23` - linux; ppc64le

```console
$ docker pull rust@sha256:7d860fa3bd1925cce9976137677e6697fa453f071e86e9c3364d06a4bc4f74dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.4 MB (369436816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d76e52dd337c4c5c914d550aff08ad2a533fa10a7bfaf38ab3068f2fc9cb3c4f`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:24:12 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:24:12 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:24:12 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:24:31 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82ff3b7c1db1986fc6bce3953260841cc895a202601b958c5e3fad8270f6e541`  
		Last Modified: Fri, 18 Dec 2026 00:27:08 GMT  
		Size: 66.3 MB (66347089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca7efb5cf0b6595397bb80be9f3e9e88340b66daa7ef1991976ac93a5d7ad8a3`  
		Last Modified: Fri, 18 Dec 2026 00:27:12 GMT  
		Size: 299.3 MB (299270721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:652d806963a33703bca6755d02d8c0469323b4ed94b7d0c31f0fac6b0d63b859
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1010052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88469494ed5b4d9672faf261d7eb96d7126b47d26f8156e62ff466b8624d1791`

```dockerfile
```

-	Layers:
	-	`sha256:da3f7a67ad440d1e717929c9dd05317c25221a4ab4b23c74f074ffb478a52120`  
		Last Modified: Fri, 18 Dec 2026 00:27:05 GMT  
		Size: 997.2 KB (997221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:341b94127d386cf2f9afb81159a7e8a7e93f1690cdf833b7605ae4fdbf0cc323`  
		Last Modified: Fri, 18 Dec 2026 00:27:05 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.23` - linux; riscv64

```console
$ docker pull rust@sha256:ba0bfb9ef71b6f4806d086b76bcc4e6434fcf1d6172ca19bda2e36cda25b0416
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.1 MB (361140819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2674a3df375f06b5713604f0e1b56ca46a01fee57e3a58d705d7d0dcf54dd9aa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 09:53:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 09:53:36 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 09:53:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 09:54:41 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81a7e957906da1968a16386053ef903619844a5a6c877f9898f922da81908c39`  
		Last Modified: Sun, 20 Dec 2026 10:10:55 GMT  
		Size: 82.7 MB (82681176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe5a180cf56a8f9050348aff39c437665fe0645bdea6a4b5e2b8886143e6113c`  
		Last Modified: Sun, 20 Dec 2026 10:11:24 GMT  
		Size: 274.9 MB (274879514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5e5afed0529938477b431e7be7b4e12a25a2446c35f91cb7dcfedc576ebbc91b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1064696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c082574c80d27ba0540ccefe1505e9ad361906340a1eebdecc191fe3c1d05de0`

```dockerfile
```

-	Layers:
	-	`sha256:397e300f6508988278da17d9965045130a707228657ceb970057a1ba94f44939`  
		Last Modified: Sun, 20 Dec 2026 10:10:29 GMT  
		Size: 1.1 MB (1051866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a32653a3b7e35ecdd004b3ed292264a7642a2fa472edac52ebb0c097a92845f`  
		Last Modified: Sun, 20 Dec 2026 10:10:28 GMT  
		Size: 12.8 KB (12830 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-alpine3.24`

```console
$ docker pull rust@sha256:b7927065249eb449d02844e37bd46d48177ed1a2b95ff6059611adc024234311
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:1-alpine3.24` - linux; amd64

```console
$ docker pull rust@sha256:e84b4ddaa9d59ea899d5db15e1d6aa2191d59d74aefebb3fba9493c32d9078c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354168343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1176650ed8198ae7221e58bc4aacec8a7330137411d4e5ab3fdd3df8a2f31daa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:12 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:12 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:12 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a3986b471e1fbd35c42bc23fe71e7a45aa1cf6da95552d58889910492f40d8`  
		Last Modified: Thu, 17 Dec 2026 22:37:23 GMT  
		Size: 75.0 MB (75045375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba6ab6d7bb0d7fe7e701c591c0f8a794e0a10c8b42692963924681ebc966994`  
		Last Modified: Thu, 17 Dec 2026 22:37:27 GMT  
		Size: 275.3 MB (275269295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:681d202087964941db2e7f3a6572212378ca171999db37121c70113b579cc84a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1018356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04cd06fdf98a6a47fb9e3491466a5629bc528b3290ca5cb6adabf22aa761fd6a`

```dockerfile
```

-	Layers:
	-	`sha256:e1bb7cee24e25a3f0ad4d5d12081c113dc97d095a1d3eab45d9f436a4bced19f`  
		Last Modified: Thu, 17 Dec 2026 22:37:20 GMT  
		Size: 1.0 MB (1005572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b58583eefa8b6735661282a7dd52d2ca35960de2f250e5adca686c638ddec29e`  
		Last Modified: Thu, 17 Dec 2026 22:37:20 GMT  
		Size: 12.8 KB (12784 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:ed554677d417ae511fdd0026f8d1785ccd4816e3d36b3ccfe658798a7083e11d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353134509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2b549af807a159ea3c3537370baf886d928d6cbefea3fc0562cb27bd108ed2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a2440a2b5663d83e681ccd1d0b7bfad8271c1ba247770dfd4d788c7217a9a2`  
		Last Modified: Mon, 28 Dec 2026 22:03:25 GMT  
		Size: 66.5 MB (66477707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdcb965c37912b9e507c666f6c6c1edf13f3b784b70c854930cf0fe0bb304de`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 282.5 MB (282466207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:b0692301349830c3cb30a28aa647c5e855d694bc992313f2108844c215726ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf0e0022f941a54667a5830e73482cabc98ae58b4a3af5460f7bb5f594f0fb`

```dockerfile
```

-	Layers:
	-	`sha256:800ad77f5f0378ff0f257056290a1a431b6f946c9a273f453ae4efafead31afe`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca604b2b4217a53f65315b42fa1d21bc04a25cb79a6379d456741b5c7898001e`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; ppc64le

```console
$ docker pull rust@sha256:d49a4f8ef2c62f1f7dc1456e223e0713f146711c3229b9c9e16776fcfa435459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369458392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b3965e394596ab8a4e7b53546e17655298f43cc4574620a2d83c73e9e02e987`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:26:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:26:05 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:26:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:26:24 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de1aa8e786a1a4a64531f4bd75e6339ae05b31c72e5875615e8398d90d5d94be`  
		Last Modified: Fri, 18 Dec 2026 00:29:02 GMT  
		Size: 66.4 MB (66365618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a020f770ade11bc19b1af4080e472ecaebe66896f0d5603575ec22481ac0fb6`  
		Last Modified: Fri, 18 Dec 2026 00:29:06 GMT  
		Size: 299.3 MB (299270854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:ce33b49aee40b73475ff9ce8768ca2764a84727b27b6b28443fa84f48f43e61c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1012073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88a7301ce6af1929750174eeb3f27603d0b12a333e4f130027eed7ab388a0151`

```dockerfile
```

-	Layers:
	-	`sha256:b02ace2a0d6967915fc662f34a040c2e9ce4aef1687f0a0af49aef3dbc221485`  
		Last Modified: Fri, 18 Dec 2026 00:28:59 GMT  
		Size: 999.2 KB (999242 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1af9ace1e43c65a7af4c8d91882c5139733a715998379a770d88e846e3627cf5`  
		Last Modified: Fri, 18 Dec 2026 00:28:59 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; riscv64

```console
$ docker pull rust@sha256:ecf2e3bdf6cfea33e790931ed36bf114f5ab425596428aba38fc559609f4c847
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361168328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ea7e9d434b6c9a11d03916f166e393e046ca39b0d608ac04234cc1361fba4df`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:12:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:12:30 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:12:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:13:32 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c51a2a86482f5856b846f0e160b7e351f04200311b43d30d3ca38d529af5f01`  
		Last Modified: Sun, 20 Dec 2026 10:29:40 GMT  
		Size: 82.7 MB (82708301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af2669e4730b2826c9826a52cf91688ba472f73bdf1f76b3140a60297557e1c9`  
		Last Modified: Sun, 20 Dec 2026 10:30:07 GMT  
		Size: 274.9 MB (274879417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:73db071a319fab52d9a0663c8e48a0ac29e0e104505b32b8d1f1d84b48adf479
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1066718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67f80bfded4810aaa844c82697d009c46e2e3fea5e907950a41bf4509a54f622`

```dockerfile
```

-	Layers:
	-	`sha256:7800124f864a7d1e4ee41d41fa9ef7f3905b2e6176bf6c93388bc98a37f5affb`  
		Last Modified: Sun, 20 Dec 2026 10:29:16 GMT  
		Size: 1.1 MB (1053887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60766b2dcb1355eaf84518f8323d90d7689ccfafbe7bbec79d95d053b53c995e`  
		Last Modified: Sun, 20 Dec 2026 10:29:15 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-alpine3.25`

```console
$ docker pull rust@sha256:5ae9033c41e3c7a416c4f3bb2599be3c4362c479c87001242cb51f0a7146837d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:1-alpine3.25` - linux; amd64

```console
$ docker pull rust@sha256:6e755102b9e4a18a3c93569df0ea75c38881c9d1e4d82d46521835dc09e16095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354186924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6483d7ec41457c44df0d47ff4ed575601bfc60d82f29a4eb37363d39d8e18e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8ade898633330886c8baa41f56ec6f631841a0e8aac6df7e73b37bab949aec`  
		Last Modified: Thu, 17 Dec 2026 22:37:51 GMT  
		Size: 75.0 MB (75043820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347c4c011070cd573d3e09d3925b571b9f4813f37b12087536536681e9fd0dc0`  
		Last Modified: Thu, 17 Dec 2026 22:37:55 GMT  
		Size: 275.3 MB (275269287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:28d450cc6c3332b1b801e3c08e0ab636af4f73b46fc721e3b232e675e80646c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41353c059e6182c2f6d56dd946ee08a3afccd16f5dce04bbb733151e97c50fdc`

```dockerfile
```

-	Layers:
	-	`sha256:6f4329cc7e0dd8a81c5fa56c227de66747dfbcc22939faba1d70e99904c304e1`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cac3aece83c222db16c74b03e5a93277d38cccb303b401e33d4a6532b339e8d`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; ppc64le

```console
$ docker pull rust@sha256:72a44113cf801657fd7802f10fc776670a913200b1318d28f21f059347d4d869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369471325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f835a45ede82222077ccc2b60055a91c59df5dacabf89f8868417e0c325d30c0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 06:33:25 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 06:33:25 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 06:33:25 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:27:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66935c83cf251616862b6739eb8c057d1308d616e36a4d3f3ffec722288bce57`  
		Last Modified: Wed, 16 Dec 2026 06:35:56 GMT  
		Size: 66.4 MB (66361900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74d4221b6a3f06bd2bf74bfcc63308be6e26641e62463c655206d6c05f1c118a`  
		Last Modified: Fri, 18 Dec 2026 00:30:23 GMT  
		Size: 299.3 MB (299270844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:360dcb9f7ed8e8709c8d579c51a4c9d00cc569dd954e5f999cd391fe09b3f685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5024f5fb1e2687f32662dd057fb3b9762d4b642b75c141b6ed03d0073395e45e`

```dockerfile
```

-	Layers:
	-	`sha256:9d0d76259442da51d8d17dc54ad2c6969ef36493d7f5609b9a85c22803372860`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62dc8e2c19db64b11cb13a110ca5c3a9628e354471f369a41b261181268e8429`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; riscv64

```console
$ docker pull rust@sha256:6f2419b6dd851926862bdeb71cefaaaf4d36d6bafc3d07fb6c7039dcda0e8237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361183639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c5e2458ba3a9ea93c1d96248284685ce56263e7be5d841418f4cd1435b6457`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:30:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:30:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:30:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:32:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95bada61f9a846919c67bd4973d6f1e999c50f39e2ab318497cb5848ab70d972`  
		Last Modified: Sun, 20 Dec 2026 10:48:14 GMT  
		Size: 82.7 MB (82704903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1b657e41ac30b0f71d5080bf5a4544d0f9d25ce3be2fb859951aa8aeba44b23`  
		Last Modified: Sun, 20 Dec 2026 10:48:42 GMT  
		Size: 274.9 MB (274879484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:e18de2110a3861c0cbba2cfb964eec3684fd9d8bb2a987895916f4966d730739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1069352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2c0ea1a26e246774bad360ddcd532b81eff47b16692d8e46459738db034881`

```dockerfile
```

-	Layers:
	-	`sha256:b539b342afe2a1bb253ecd1b936e277144c990276fb898edb6ba6c58acf01ab8`  
		Last Modified: Sun, 20 Dec 2026 10:47:50 GMT  
		Size: 1.1 MB (1055289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4d12037ca4b411324e37b1abbf7910720c5f6961dd29d49edfd5170aa20cac4`  
		Last Modified: Sun, 20 Dec 2026 10:47:49 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-bookworm`

```console
$ docker pull rust@sha256:5d5f3e6fc98238e89952fd649e83ae90ec55483c27e44a1c51a0dc41f3ab3f17
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `rust:1-bookworm` - linux; amd64

```console
$ docker pull rust@sha256:0a933300da219c824fb1c34a4ffef9a6579eaab7ddbf175c3f8db68ddab345c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **573.0 MB (572978712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df05a902a6aee721e0c995b14e2e3285519ba77a1356568fafc2a708b7688462`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:38:06 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:06 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:06 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55abb2a91a4b88cbfd3695edc4d0eb74534aa13938e03eff8cc3386bbdeac96`  
		Last Modified: Sat, 19 Dec 2026 04:15:42 GMT  
		Size: 212.0 MB (212049202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1b0dcd7bec1065c015c6b58846bb126a52bb3f413047c236b935c0b86ae23d`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 224.1 MB (224089901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:78d0607fe9bae0f27f20494f8a654bd9f2522a17215714e58469716450054eff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16102192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:132cc229feef22aeb88c9fc8ab6f2c54d5662cdeb003da8c20eb89531de6921e`

```dockerfile
```

-	Layers:
	-	`sha256:b9d9a477cc015ad754c22d4d3f30b1d49cf4d09363c771e99520f99784627747`  
		Last Modified: Sat, 19 Dec 2026 05:39:01 GMT  
		Size: 16.1 MB (16089085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1ca9b388b0e174967d188384b3e6c517ccc9f91e1fbd68ac9ff9ad511adcc89`  
		Last Modified: Sat, 19 Dec 2026 05:39:00 GMT  
		Size: 13.1 KB (13107 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:255800f2a2858b659f43775d84bd9aa9cc81648c798b68e17f9f9e2b0ea9f116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **564.9 MB (564901510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed4017ddb1ea01a8cdac8db3b8eb237e24b5da07f979ed24895553a92a367a1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:13:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:01:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:24 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:570372fe62aa55616a8167c41b3e5bf910cbe4c642273740601ced6e103714d7`  
		Last Modified: Sat, 19 Dec 2026 05:13:44 GMT  
		Size: 175.9 MB (175929737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987dbf9f615bac9c2a6a7bf756921e488bf1551dda035557a2e3ee9125086079`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 263.3 MB (263263255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:f9ff04941f9b34e47afe8471307839d69c2e53b9c589af81a88f104880fdce0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15897075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9df4da64db68944df643c5e11938cab19caf20ff7603daf79bfe4f6d8011c8d`

```dockerfile
```

-	Layers:
	-	`sha256:bbbf15a0d76f00888af8d0cb89f5e4c28b1281f1a58027efc1ac8cab29b20920`  
		Last Modified: Mon, 28 Dec 2026 22:02:33 GMT  
		Size: 15.9 MB (15883888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e6f661e48abcb091bb0fdcd471124d4281ead73ea2238e5a5f6632eedc9b260`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 13.2 KB (13187 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:6a95e4eeb07e591f7f06854107c1a03023ed8f6ee4dc1cb6135beecbe5362f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.0 MB (530044841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f81ee763abb49ed0a3f4ff2ac17c09dac0986d84d9724beda82e0e629d198391`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17bc6e8069f83af55cf2cdb1e05c5cdadaa85254f6ba8d624f5050a1ee5802b`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c0b83f00247d8fb8c28aa8072412491a56baeaaf6f19c8a071785e7b26b89927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16130822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4fab5b986956bea6ec66583111353c489ccdadca62b5f68df1f04920535a30a`

```dockerfile
```

-	Layers:
	-	`sha256:2a1b1e5387c03cd9fb0ec926b34f2f8cf64f33abf43aac756f9add18d82e6b67`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 16.1 MB (16117612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e07f284ced108751549363b5d28a45f2c3668c500484788c2d364bd9ab4888b0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 13.2 KB (13210 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-bookworm` - linux; 386

```console
$ docker pull rust@sha256:4e35bba04bccd56c416c7a633f2416c0e9eb89fefcf9f40527d1c9ca3c4f4b75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **600.2 MB (600150514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79bff189329c8a786cc5444ae15b7a7f92dd8123fe6fc7920fa6bed391203853`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:31 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:31 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aceddee1582a4475a608bee2bda101e8a8b807c47a99cacb4e4d8f76ed85c4`  
		Last Modified: Mon, 28 Dec 2026 22:00:47 GMT  
		Size: 248.7 MB (248697817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c1a5fc2ded0c14cad3601574f9557c02c9517f4d867f10431084e7b0a06a2570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16076789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae6a8051c04d009766bc0743c3d8bf00ee5c0d65d3160cbf8aacdef43d4f26d5`

```dockerfile
```

-	Layers:
	-	`sha256:f4143e488fd0fb7e0caea1b76dac45ef8714dc9c797f8af757da5615d40cd1ec`  
		Last Modified: Mon, 28 Dec 2026 22:00:42 GMT  
		Size: 16.1 MB (16063714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a45bdf9c333845427894defa512f1f3fd7f16af231ab4f189c9f2a28e8b3ce5d`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 13.1 KB (13075 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-bookworm` - linux; ppc64le

```console
$ docker pull rust@sha256:b13a5812539508499806ca0b5043868eb8a52bfb78e86f7b80bbbcbb0a823f5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **663.1 MB (663122342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d2cbb4474904d1ea35bc3aa5a072e9e06d8ea3c0195cd60afd70d096f8c74c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:48:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 14:49:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d6e59720e7322a93fdc426ed7c88aeb531c55caa57fbd5b42cc982872246`  
		Last Modified: Sat, 19 Dec 2026 04:47:17 GMT  
		Size: 25.5 MB (25515085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be248a8c16616a725bd3acf7c722e13f9a426c08d6de018ff91820b5ee2bbde9`  
		Last Modified: Sat, 19 Dec 2026 11:48:58 GMT  
		Size: 69.9 MB (69899420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b1c20a3cec17f3b884038892c48fa6cf37dc63f5ba792749a1524c65522fe`  
		Last Modified: Sat, 19 Dec 2026 14:50:27 GMT  
		Size: 215.3 MB (215295248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e88061514af98d4a9a9d2b511b1c8818b7fe02d5056e46e2d9fa806a001eaf9c`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 300.0 MB (300045793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:6a3cc55eaf6363b4ffc963a86481a1f179aac11e228e61c53ea73c46891978bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16078060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71a5114fba1380418c003713dd9e11a93f3e8b0c726f563368e25c8b99672099`

```dockerfile
```

-	Layers:
	-	`sha256:45951014d2d92d0e4a1a2ef88fc1b6847b571abb2bcc065d8e2edcc3187cf095`  
		Last Modified: Sat, 19 Dec 2026 20:53:21 GMT  
		Size: 16.1 MB (16064909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6bf90defa646d3b406d3832d1e606c2134ba2339c30cafa68f5ace005545c81f`  
		Last Modified: Sat, 19 Dec 2026 20:53:20 GMT  
		Size: 13.2 KB (13151 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-slim`

```console
$ docker pull rust@sha256:5eca70fb3abeb9e4bc348cdb1200c533f55f7ce3c70958b09a6b4295c8430025
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:1-slim` - linux; amd64

```console
$ docker pull rust@sha256:997d77b94b731f0a9fb2ece9f9f7619dd524f7239b141e6d5d6b39ef1b218a1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.4 MB (329424994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7903ec3881ab71dc435dd2d7aaf107767dae67984f8b79af6aaf8df66efb9a4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:07:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:07:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:07:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a3b9cbe892482f4dcfbfe89dce15f9003757971e990ee71486b36463e85520`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 299.5 MB (299495179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:8970ff0a9b39c3087ad78d3f15d2a43a048e04ade1478875f261ccefce064ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4232149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8627ec1840aa48974604c7ba7900d6caa64857bc12ce6b0382696bb11bdcb525`

```dockerfile
```

-	Layers:
	-	`sha256:f16ebfcfaf7988dc44d1d7a96944aeebb17de5bba5c321a87c40dbd38b673b5d`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 4.2 MB (4216498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc312faa0ab63270f7473f49320271a95ea97882f65dd69bfca94ae72a3f9e39`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 15.7 KB (15651 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; ppc64le

```console
$ docker pull rust@sha256:1545db7b98f5b9ac781d20a293c74f27b550aaa0c2d32607b65775c838f440e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.6 MB (400646397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940d22cdf3ad8469a01cb2e7961d51826b300db13a9b8f214b36953d55a7791f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:46:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:36 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84cd08c623d352b7d2e3ae35c0e13d22a24030c31b71e1f8319e91445f5a300`  
		Last Modified: Sat, 19 Dec 2026 09:49:18 GMT  
		Size: 366.9 MB (366908058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:13e6103160c6073c525689ecad880ea3bca52a936723c8db00bb66a6d12d2a10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4225651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f2c1d5ac8ba65b8521ea7ad87937a0f1ec98724f309801aef43bf3ace7e8422`

```dockerfile
```

-	Layers:
	-	`sha256:593b5d1e03a987a70631ca88ec1677be3ed5e7234dafaedae0e29af627986144`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 4.2 MB (4209931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb2e8784b6ca7216b59db616e0e6336c1037ba00fe8c9bb2422f33b99ae7c716`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; riscv64

```console
$ docker pull rust@sha256:adda523c99f0634335cd0c1346096084ae3048db640da3c9a7f297456c23a81d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.2 MB (397235193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71829cae1c541497b51145e414b0bc10b4c0e27ecef613a8793883b86c49d8c4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 02:09:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 24 Dec 2026 02:09:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 24 Dec 2026 02:09:30 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b36044b54ba8c4e46395e07c6345478d20f24b99bcfb7738c92c9201b22821fc`  
		Last Modified: Thu, 24 Dec 2026 02:28:13 GMT  
		Size: 368.8 MB (368814105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:9ddfe3cd5b5f6ff3f2ee989e0391272168cf7379776d18fe18b7dc650d01ce74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4304050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a4394877dd70261f20a328bf03946c2901f8c78819d81ab6e14b23aba1b4ee6`

```dockerfile
```

-	Layers:
	-	`sha256:68b95a087cbd40c8ac91210bf71e09375a7c8deb0ca75fb8c9a46742f69e88a7`  
		Last Modified: Thu, 24 Dec 2026 02:27:19 GMT  
		Size: 4.3 MB (4288330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:664a8fe6743fce7ca0d29353618f1f067a68549f1127c044c6cafe8cbf028508`  
		Last Modified: Thu, 24 Dec 2026 02:27:18 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim` - linux; s390x

```console
$ docker pull rust@sha256:9fe45bfe4e6d4ede963ca5d523c9ec4e0750f06f06dd0a38315be4e505a6764b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.7 MB (383669696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ce839c5ebb169373aad31e6c5b5f5e8790576e9dbc95e3fd0ce98871e95b7f9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:11:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 04:11:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 04:11:08 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7040750eca780a53af7d4178566690f737b6ac6932c35c9170f42d4b281b053c`  
		Last Modified: Sat, 19 Dec 2026 04:12:55 GMT  
		Size: 353.7 MB (353675461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim` - unknown; unknown

```console
$ docker pull rust@sha256:f0058ec7280937eb4729169a5652f368b7b7259ff504922b453361950f77674a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4041875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255a2d7164450cea5d2657cc7d8fcfd597c2f448f8bc38bb3d1f4a61c09a003e`

```dockerfile
```

-	Layers:
	-	`sha256:752e5c0ec3c20f6f9801a85f2aeed3506acb55b404249481deab87b563f8e66c`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 4.0 MB (4026223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bfedbe1ae71cc8433956a30e503d7dfc807ae15d582075f512bf4e74c208b74`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 15.7 KB (15652 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-slim-bookworm`

```console
$ docker pull rust@sha256:44ea468e7683beb9fa9f0f02813fc256b289d7e23a359a1a71ac0233534ea8b2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `rust:1-slim-bookworm` - linux; amd64

```console
$ docker pull rust@sha256:58a798b00ab7ecb28e321b8ecab332730417120762c88fcaf145b7fe9ccf9abc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322931911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4840a8abd40ffda7e51ff463d171ebca27f52147ffc8b5ccb1a27e235891c1f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:06:55 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:06:55 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:06:55 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1075a60bcbcd2817ba4804e63fc2a67784a3b8ed8024fe97e7e3b182574ae952`  
		Last Modified: Sat, 19 Dec 2026 03:07:55 GMT  
		Size: 294.7 MB (294678128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:3a99f9ebedfddb28755f93d71d19908c48d56515b865f060ce79b1fe972d25aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4153276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a613d2c00ebd4a1590af2ff515fe48315c1bde941c0c8208359d292479a07f1`

```dockerfile
```

-	Layers:
	-	`sha256:7854aa0fc8f8d2bff2399299607e80300f29db6435a648a770162353c47910db`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 4.1 MB (4139958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaca5176e0afe9c621c91368b59f9fd9831c7aaa64b819ff2b0abfc61b776456`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 13.3 KB (13318 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:afa6c7ef27c19baa07aa584cacade250b24d9ec40119f6f2b9ecfc13a1e63202
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.9 MB (334887716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643e90cc054a8d75f07b3084c3f6610e3e2af1d0f4a31b0f86ea714e3725c322`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:01:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ac112951823c08cdb4bf7023614e635245a2d4ad5143ff9739c42189dd01a`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 310.9 MB (310922368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:97e3213a9386a86c2b42a2222822f2af0b310ced7f4de3cdbff7146ffcb524c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3959872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd61a8bf1c4576b7833f262911e85835cefb4d9a2403fbc2bc856b6d7fdc285`

```dockerfile
```

-	Layers:
	-	`sha256:d9f7352d84b9f834e54b47e71a07ea2bdca6859a23dcc32daa09682da980a631`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 3.9 MB (3946474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ed5f479c61f681368fba84ca438c063deeb367a47b03d8faa2835d75a15df52`  
		Last Modified: Mon, 28 Dec 2026 22:02:31 GMT  
		Size: 13.4 KB (13398 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e981e99874d4345ab25ac68270bf797aaebbda01364c720afe1923532f2eda2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.9 MB (283919998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e884ca2e9ce1159142420bc3ee02ba569f084ff83398c22ddbc477cb4f4d2747`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b62fe54a8ddff1cea73d9c0b7af74dcde3ee82344dedab67443c2619cc0247a`  
		Last Modified: Mon, 28 Dec 2026 22:03:04 GMT  
		Size: 255.8 MB (255765883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:bf7c612f601ee5ee53eea7de80f1f92207833ad6087b30e2411f9f00d2928884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4175675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddd1fbcc1f04ebceb3092bb84a92128e120c4b9fd96cc1173d5ba050cfa14eec`

```dockerfile
```

-	Layers:
	-	`sha256:a9dbbf490866939d66d88325304bc3c07c6aa18da6f9d5b4ef3286e8e82aebd4`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 4.2 MB (4162253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97d23909d557b94c2167df5f799c66b00a672bf1892e090e5cdbc61dc5d72c4d`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 13.4 KB (13422 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; 386

```console
$ docker pull rust@sha256:cc6561c9373b52a6802f7a4f1c1b9a824d092036294b062dd48a2acf5107927e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.4 MB (345356141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a42d7ba47cba2d4600339fca0ddeea9a8ff5b861fd9768a49de5bb9794de6ba7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 21:59:35 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:35 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:35 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42939a9ea4ee71a075acdd956339a8e9d3da3fa394f19225a0b95e844ed9acf6`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 316.1 MB (316113624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:1277e0fa56cebe9655e1f56ed1c6b536de6dbe62b181364f4c6a6779a4e2df62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4130626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1e39ae50ab195d347f069369675d20873ac0f5ba9623a002c6c6900e9bd3926`

```dockerfile
```

-	Layers:
	-	`sha256:812f2452e2670f0d7d1e8cc63a7a7fce3d41bcf221b8caaa6c1500fe1c2c931c`  
		Last Modified: Mon, 28 Dec 2026 22:00:35 GMT  
		Size: 4.1 MB (4117340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24cc81d8311432a393e767183ea8796a23521b9d27914551c0c55902cb71d778`  
		Last Modified: Mon, 28 Dec 2026 22:00:34 GMT  
		Size: 13.3 KB (13286 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; ppc64le

```console
$ docker pull rust@sha256:cabcfea25b6992c37ecad3e4941897ffe1d04aeb997e8176558f349906882575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.7 MB (400729150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec8cdd8d5453a9037cc1c385a133d62cbc4b2673e1d2434c2dd4e0305ae3cf69`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:46:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f03e348923663f49157046e31648f03b68a1f7359ae2ea3d87bff69274b56740`  
		Last Modified: Sat, 19 Dec 2026 09:49:16 GMT  
		Size: 368.6 MB (368641764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:d27e83b2c64ad4a61c598add12a122778c183dd1ab8e4d1950fe8c71958b8ebb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b7cbe7a6f05c120a3a71e697dff8a813148a43f67d9552b37de0e9c1f375ec7`

```dockerfile
```

-	Layers:
	-	`sha256:c63bce571cd60c65b2ca2ade7fda3cd856650ddb93cf5fd3c21fcb549873ae51`  
		Last Modified: Sat, 19 Dec 2026 09:49:08 GMT  
		Size: 4.1 MB (4112289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e9d9b4854f87f29d796bc29d7cb6090d9453f1fd5b6d7fa211b5d7dc15d3f88`  
		Last Modified: Sat, 19 Dec 2026 09:49:08 GMT  
		Size: 13.4 KB (13362 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-slim-trixie`

```console
$ docker pull rust@sha256:5eca70fb3abeb9e4bc348cdb1200c533f55f7ce3c70958b09a6b4295c8430025
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:1-slim-trixie` - linux; amd64

```console
$ docker pull rust@sha256:997d77b94b731f0a9fb2ece9f9f7619dd524f7239b141e6d5d6b39ef1b218a1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.4 MB (329424994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7903ec3881ab71dc435dd2d7aaf107767dae67984f8b79af6aaf8df66efb9a4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:07:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:07:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:07:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a3b9cbe892482f4dcfbfe89dce15f9003757971e990ee71486b36463e85520`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 299.5 MB (299495179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:8970ff0a9b39c3087ad78d3f15d2a43a048e04ade1478875f261ccefce064ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4232149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8627ec1840aa48974604c7ba7900d6caa64857bc12ce6b0382696bb11bdcb525`

```dockerfile
```

-	Layers:
	-	`sha256:f16ebfcfaf7988dc44d1d7a96944aeebb17de5bba5c321a87c40dbd38b673b5d`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 4.2 MB (4216498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc312faa0ab63270f7473f49320271a95ea97882f65dd69bfca94ae72a3f9e39`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 15.7 KB (15651 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; ppc64le

```console
$ docker pull rust@sha256:1545db7b98f5b9ac781d20a293c74f27b550aaa0c2d32607b65775c838f440e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.6 MB (400646397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940d22cdf3ad8469a01cb2e7961d51826b300db13a9b8f214b36953d55a7791f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:46:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:36 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84cd08c623d352b7d2e3ae35c0e13d22a24030c31b71e1f8319e91445f5a300`  
		Last Modified: Sat, 19 Dec 2026 09:49:18 GMT  
		Size: 366.9 MB (366908058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:13e6103160c6073c525689ecad880ea3bca52a936723c8db00bb66a6d12d2a10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4225651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f2c1d5ac8ba65b8521ea7ad87937a0f1ec98724f309801aef43bf3ace7e8422`

```dockerfile
```

-	Layers:
	-	`sha256:593b5d1e03a987a70631ca88ec1677be3ed5e7234dafaedae0e29af627986144`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 4.2 MB (4209931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb2e8784b6ca7216b59db616e0e6336c1037ba00fe8c9bb2422f33b99ae7c716`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; riscv64

```console
$ docker pull rust@sha256:adda523c99f0634335cd0c1346096084ae3048db640da3c9a7f297456c23a81d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.2 MB (397235193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71829cae1c541497b51145e414b0bc10b4c0e27ecef613a8793883b86c49d8c4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 02:09:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 24 Dec 2026 02:09:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 24 Dec 2026 02:09:30 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b36044b54ba8c4e46395e07c6345478d20f24b99bcfb7738c92c9201b22821fc`  
		Last Modified: Thu, 24 Dec 2026 02:28:13 GMT  
		Size: 368.8 MB (368814105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:9ddfe3cd5b5f6ff3f2ee989e0391272168cf7379776d18fe18b7dc650d01ce74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4304050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a4394877dd70261f20a328bf03946c2901f8c78819d81ab6e14b23aba1b4ee6`

```dockerfile
```

-	Layers:
	-	`sha256:68b95a087cbd40c8ac91210bf71e09375a7c8deb0ca75fb8c9a46742f69e88a7`  
		Last Modified: Thu, 24 Dec 2026 02:27:19 GMT  
		Size: 4.3 MB (4288330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:664a8fe6743fce7ca0d29353618f1f067a68549f1127c044c6cafe8cbf028508`  
		Last Modified: Thu, 24 Dec 2026 02:27:18 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-trixie` - linux; s390x

```console
$ docker pull rust@sha256:9fe45bfe4e6d4ede963ca5d523c9ec4e0750f06f06dd0a38315be4e505a6764b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.7 MB (383669696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ce839c5ebb169373aad31e6c5b5f5e8790576e9dbc95e3fd0ce98871e95b7f9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:11:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 04:11:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 04:11:08 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7040750eca780a53af7d4178566690f737b6ac6932c35c9170f42d4b281b053c`  
		Last Modified: Sat, 19 Dec 2026 04:12:55 GMT  
		Size: 353.7 MB (353675461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:f0058ec7280937eb4729169a5652f368b7b7259ff504922b453361950f77674a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4041875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255a2d7164450cea5d2657cc7d8fcfd597c2f448f8bc38bb3d1f4a61c09a003e`

```dockerfile
```

-	Layers:
	-	`sha256:752e5c0ec3c20f6f9801a85f2aeed3506acb55b404249481deab87b563f8e66c`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 4.0 MB (4026223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bfedbe1ae71cc8433956a30e503d7dfc807ae15d582075f512bf4e74c208b74`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 15.7 KB (15652 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1-trixie`

```console
$ docker pull rust@sha256:6590ddf2e9f6a8a3a6e7d5af0f51f8c2634760e14a744ecbde8ab8023ad5fc0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:1-trixie` - linux; amd64

```console
$ docker pull rust@sha256:8bece81029a52ffc1e021b36a8488a00df85aed23332054ac1040d83d6f23e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.8 MB (604772618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11971d4a005f8d9b9a2a8fe3174dad7bdba942967f39c201e58f41ee5a7d7f8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:38:10 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:10 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:10 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd3394925678353fec`  
		Last Modified: Sat, 19 Dec 2026 04:16:26 GMT  
		Size: 237.5 MB (237546633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8b1c41ce07223f045d36adddce68aa36efb7077dd8f7592c79a5771c1bba08`  
		Last Modified: Sat, 19 Dec 2026 05:39:10 GMT  
		Size: 224.1 MB (224089805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:c432c2322eb43a9ee69b04af3a3d8b4d1189d7a3064c25e1daae236ed16fcafa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17518635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec1c9d3e754bad69e47b445f94e2ea67d37f4d8626116239f2e8df69cd6ca80b`

```dockerfile
```

-	Layers:
	-	`sha256:2ece956b33792a64b19638dcb96218bd85d603490262929ec6720d0856e8163b`  
		Last Modified: Sat, 19 Dec 2026 05:39:06 GMT  
		Size: 17.5 MB (17503220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8135681c042150a0f6a8b1ab240b2b1125b180cb7723bee035ca089e8247c4d6`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; ppc64le

```console
$ docker pull rust@sha256:3433f5340e3e6d3a33094af95a28e415056d3ac6f5dcfd17dd3676d6cec485c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.3 MB (686292775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f9146e9a570c8749dc57589922f9828531499875c68300dcb5fdcdbda31db28`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568dde57ac282a29f8a8331a8f0c81bf2188a41589529d946eced1c86ec1b925`  
		Last Modified: Sat, 19 Dec 2026 14:54:15 GMT  
		Size: 232.6 MB (232629364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21fe3885706df54180fb5ea6566b972ad2d99f66c832ef7a5f9d114ee923c5d`  
		Last Modified: Sat, 19 Dec 2026 20:53:32 GMT  
		Size: 300.0 MB (300045759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:f7f0681f215bc68a5bb74d6598862347210d0c1352a6b058992db1545d181486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17501068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a69c61205c12a40b328a1b340c762c3764f1ce306832b2a781fd8b75c467b2d1`

```dockerfile
```

-	Layers:
	-	`sha256:b27b115b60ed65ce2874746bb84149cd58cd64f38b736212b5a4dadb50146259`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 17.5 MB (17485585 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41aff8455e05e0f2fd825bd21fc23e4a0e8edf6998dc08aa93a3a6d3c4d37a69`  
		Last Modified: Sat, 19 Dec 2026 20:53:25 GMT  
		Size: 15.5 KB (15483 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; riscv64

```console
$ docker pull rust@sha256:755188d06ccc67d863795bbd7bedac1fcacda15faca19e6c04673f7b104dc573
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **744.0 MB (744019798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980a753bc66316decec788c9dc99efdd00657506839f499384b5af18460cdf9a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:50:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 07 Dec 2026 01:46:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 07 Dec 2026 01:46:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 07 Dec 2026 01:46:05 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='b1c8cb14e30889e7e2999e6b69e62d9e9b9ffc0f4df8180564d306d9680e6c55';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='3d5771c716551ee55368be40e02859705f06d725b31df07c15e3593be2d2a5de';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='9f608c142e0e38a78957d0661ba1dfaf0b6fb37184cfaa4b9a0aa57af6184282';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='ef58377096e940ed8ba0d7f8841e6d125922d9d218e04897a05b7f667cf6f5c5';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='d5b321db031525fbee38b736846f07a16df22b354a1964bbb79ff83495dbc0c9';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='df1762614062280a326ac988019ed1f8ceebeafa5fac95164a7201ff10e31d4b';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='e4a960952692ac3dfb5fa4f74e593517241b83e43a93fbdcf2213c811748f1ae';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a06765c47d4d26fd16ceaf411616502f5d47dc796b2c1b42f6cf0bdc0d9c49d`  
		Last Modified: Sat, 05 Dec 2026 13:07:28 GMT  
		Size: 329.5 MB (329524077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315cbb0db705f0f56f341dd61638ebacf7722ab7067df46131b117b5cd80d819`  
		Last Modified: Mon, 07 Dec 2026 02:01:09 GMT  
		Size: 274.9 MB (274907910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:32e926c4a870b114b350bb5231e679e290396eb5fb91e46884dadba94ae770e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17278145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fb3a9d0e1c13968ac43e09951b25defc1bbfa65947d610063d59e841f9bf382`

```dockerfile
```

-	Layers:
	-	`sha256:2e344ecc02dbaa39bddcde7ef2508ddadc3f08c16a14b2c617582d9230cd8ef6`  
		Last Modified: Mon, 07 Dec 2026 02:00:30 GMT  
		Size: 17.3 MB (17262668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b867e6d3a3421d7d180ee4c86586734e19eb2dfd16ea105c3f71706548f8de`  
		Last Modified: Mon, 07 Dec 2026 02:00:26 GMT  
		Size: 15.5 KB (15477 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-trixie` - linux; s390x

```console
$ docker pull rust@sha256:55e0d26a76e25797151304014e6cd174f4be569bb1b77032ecbddcb0af7c56b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.5 MB (654477324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64731ea8101de7f0de1a5b0e2d94ffed8675c93fc709f32a10212834bdfc9df7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:50:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 06:50:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 06:50:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec48c6f751f7c563e2004e6ff4b3b8fcf79fe43cb3bc7b2bc8c3dfdccea4f5a9`  
		Last Modified: Sat, 19 Dec 2026 05:12:32 GMT  
		Size: 207.9 MB (207948056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57cb56826a4e87db48ab806f2c0871d33449791fc51787b7ab3d5c0f4f541bfc`  
		Last Modified: Sat, 19 Dec 2026 06:52:00 GMT  
		Size: 301.3 MB (301303863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:6ac5e1526aa949e3cd10f8760577d2f342acb4f5e3c6ef20f4ea97b691fea484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17286445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a03cb35d4f11417bf44e1a5ce66765a3e8291915be911f9c6b9d9f1b8b882b`

```dockerfile
```

-	Layers:
	-	`sha256:7a17a122a3e41b5536c92541002f9ded29ca777502a52d0fbcf0e81bd1d86bec`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 17.3 MB (17271030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af02d5795e989c56562ef5020a03df616f832108a4d620fa2a98d3e0a684e5e5`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101`

```console
$ docker pull rust@sha256:a5d76ab59567419a8985e44499adc7609f2d6229a004d02b300d9d9947d76fc2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-alpine`

```console
$ docker pull rust@sha256:736c504e062cbb28d27e39f72944a4e7ed31b524444cd3a908cb3f06250f3247
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101-alpine` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-alpine3.22`

```console
$ docker pull rust@sha256:b16751f287ccf49a73799790b60980b750b8e073f582a6ed0726150517d313d0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:544a49b5f3da997fe4df5ac3b1f57a48b8dfbbd13b0887b7e40195eb87c03558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.3 MB (348276067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2ad345f592e80762122a7b186eb84381f1e1a914d6d22144449392bcdace602`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:00 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:00 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:00 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:14 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df35d0f04106950dd1a44e276a69810ae7dfffbf6633f58ef967d53f26d5a603`  
		Last Modified: Mon, 28 Dec 2026 22:03:15 GMT  
		Size: 61.7 MB (61682400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d84bc5c31da78319dbbae295dee7d251f9253279f4c8dd18b7159702f37c428`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 282.5 MB (282466282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:80d2bb5e145efdf712eb6f0948299d77c3627c7b5587ea2f7073bf2f32fe5ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1052397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054ff2750327be44bfb90a198e35324eb8d57ff0c994e723fa37eae9b0aedd93`

```dockerfile
```

-	Layers:
	-	`sha256:d7ef485cecb4907b9b193d603bbccb3d9b4b8fca0a4158a8141f67e8bf0f216e`  
		Last Modified: Mon, 28 Dec 2026 22:03:12 GMT  
		Size: 1.0 MB (1039493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70a7ff5e0d19d6ceb4340062841b7fff4bf351bf741a716814a1176a081f3f5d`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-alpine3.23`

```console
$ docker pull rust@sha256:823833a960bd62dbbfeac7670ee129a0cd4abded6782a2cea87b22d8e54b9743
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:dd08ab032fd68913e8f1df02e56c2e49cb7cd45abc5a332d7905de2800bbdb9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353118805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0db920122013e2f34531d0a1c44f148f93c98ef8bf8c2b3fd5863dc5a1e429`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:02 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:02 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:02 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:16 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239954ab8d3bdfd211ad18911ca8c5f377d77c0973e724b1f1d0eddf472a4e12`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 66.5 MB (66462373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12fdf6dd9acb0ce47586bb0237595c538958b0bda0e1611609e121bf4af25a`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 282.5 MB (282466211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5edc8cf49b2aa36dc2fdafd7adf51b4642e5f6349878d26788156b065b894672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1075719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3ca3d9104d72662ab38f2ba090c7188e40d1e13464a3a551e54a8c3afc0bbc`

```dockerfile
```

-	Layers:
	-	`sha256:1e559e5f596899206a30e08c732d27e11d7d07e19ad8f5a7a4a3676a3a58e7fc`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 1.1 MB (1062815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0dbe91e270db8a3d52a50a0502164777a7dc69fa8776484517627522fe2b17a8`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-alpine3.24`

```console
$ docker pull rust@sha256:b8bfd7871553ed67cdd0e5bf4da0aaa8d4ad5195ea9e1f267afcbf57a4878dbd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:ed554677d417ae511fdd0026f8d1785ccd4816e3d36b3ccfe658798a7083e11d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353134509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2b549af807a159ea3c3537370baf886d928d6cbefea3fc0562cb27bd108ed2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a2440a2b5663d83e681ccd1d0b7bfad8271c1ba247770dfd4d788c7217a9a2`  
		Last Modified: Mon, 28 Dec 2026 22:03:25 GMT  
		Size: 66.5 MB (66477707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdcb965c37912b9e507c666f6c6c1edf13f3b784b70c854930cf0fe0bb304de`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 282.5 MB (282466207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:b0692301349830c3cb30a28aa647c5e855d694bc992313f2108844c215726ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf0e0022f941a54667a5830e73482cabc98ae58b4a3af5460f7bb5f594f0fb`

```dockerfile
```

-	Layers:
	-	`sha256:800ad77f5f0378ff0f257056290a1a431b6f946c9a273f453ae4efafead31afe`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca604b2b4217a53f65315b42fa1d21bc04a25cb79a6379d456741b5c7898001e`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-alpine3.25`

```console
$ docker pull rust@sha256:736c504e062cbb28d27e39f72944a4e7ed31b524444cd3a908cb3f06250f3247
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-bookworm`

```console
$ docker pull rust@sha256:6fab2a61fbff416acfa31f0df299e4a6b377d48a7685932f79e1b947ad83b581
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:255800f2a2858b659f43775d84bd9aa9cc81648c798b68e17f9f9e2b0ea9f116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **564.9 MB (564901510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed4017ddb1ea01a8cdac8db3b8eb237e24b5da07f979ed24895553a92a367a1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:13:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:01:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:24 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:570372fe62aa55616a8167c41b3e5bf910cbe4c642273740601ced6e103714d7`  
		Last Modified: Sat, 19 Dec 2026 05:13:44 GMT  
		Size: 175.9 MB (175929737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987dbf9f615bac9c2a6a7bf756921e488bf1551dda035557a2e3ee9125086079`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 263.3 MB (263263255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:f9ff04941f9b34e47afe8471307839d69c2e53b9c589af81a88f104880fdce0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15897075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9df4da64db68944df643c5e11938cab19caf20ff7603daf79bfe4f6d8011c8d`

```dockerfile
```

-	Layers:
	-	`sha256:bbbf15a0d76f00888af8d0cb89f5e4c28b1281f1a58027efc1ac8cab29b20920`  
		Last Modified: Mon, 28 Dec 2026 22:02:33 GMT  
		Size: 15.9 MB (15883888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e6f661e48abcb091bb0fdcd471124d4281ead73ea2238e5a5f6632eedc9b260`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 13.2 KB (13187 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:6a95e4eeb07e591f7f06854107c1a03023ed8f6ee4dc1cb6135beecbe5362f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.0 MB (530044841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f81ee763abb49ed0a3f4ff2ac17c09dac0986d84d9724beda82e0e629d198391`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17bc6e8069f83af55cf2cdb1e05c5cdadaa85254f6ba8d624f5050a1ee5802b`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c0b83f00247d8fb8c28aa8072412491a56baeaaf6f19c8a071785e7b26b89927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16130822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4fab5b986956bea6ec66583111353c489ccdadca62b5f68df1f04920535a30a`

```dockerfile
```

-	Layers:
	-	`sha256:2a1b1e5387c03cd9fb0ec926b34f2f8cf64f33abf43aac756f9add18d82e6b67`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 16.1 MB (16117612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e07f284ced108751549363b5d28a45f2c3668c500484788c2d364bd9ab4888b0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 13.2 KB (13210 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-bookworm` - linux; 386

```console
$ docker pull rust@sha256:4e35bba04bccd56c416c7a633f2416c0e9eb89fefcf9f40527d1c9ca3c4f4b75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **600.2 MB (600150514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79bff189329c8a786cc5444ae15b7a7f92dd8123fe6fc7920fa6bed391203853`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:31 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:31 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aceddee1582a4475a608bee2bda101e8a8b807c47a99cacb4e4d8f76ed85c4`  
		Last Modified: Mon, 28 Dec 2026 22:00:47 GMT  
		Size: 248.7 MB (248697817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c1a5fc2ded0c14cad3601574f9557c02c9517f4d867f10431084e7b0a06a2570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16076789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae6a8051c04d009766bc0743c3d8bf00ee5c0d65d3160cbf8aacdef43d4f26d5`

```dockerfile
```

-	Layers:
	-	`sha256:f4143e488fd0fb7e0caea1b76dac45ef8714dc9c797f8af757da5615d40cd1ec`  
		Last Modified: Mon, 28 Dec 2026 22:00:42 GMT  
		Size: 16.1 MB (16063714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a45bdf9c333845427894defa512f1f3fd7f16af231ab4f189c9f2a28e8b3ce5d`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 13.1 KB (13075 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-slim`

```console
$ docker pull rust@sha256:a0a889b16d00a64526373e9066a2b276b9ed8d4ca2c9e0c9607dbfeaab4db411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101-slim` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-slim-bookworm`

```console
$ docker pull rust@sha256:d220c66ec652f3f71bc929fd7d95b4e51dd4413c1c5c1c49a25c5f8ed6cc54f3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101-slim-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:afa6c7ef27c19baa07aa584cacade250b24d9ec40119f6f2b9ecfc13a1e63202
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.9 MB (334887716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643e90cc054a8d75f07b3084c3f6610e3e2af1d0f4a31b0f86ea714e3725c322`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:01:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ac112951823c08cdb4bf7023614e635245a2d4ad5143ff9739c42189dd01a`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 310.9 MB (310922368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:97e3213a9386a86c2b42a2222822f2af0b310ced7f4de3cdbff7146ffcb524c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3959872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd61a8bf1c4576b7833f262911e85835cefb4d9a2403fbc2bc856b6d7fdc285`

```dockerfile
```

-	Layers:
	-	`sha256:d9f7352d84b9f834e54b47e71a07ea2bdca6859a23dcc32daa09682da980a631`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 3.9 MB (3946474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ed5f479c61f681368fba84ca438c063deeb367a47b03d8faa2835d75a15df52`  
		Last Modified: Mon, 28 Dec 2026 22:02:31 GMT  
		Size: 13.4 KB (13398 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e981e99874d4345ab25ac68270bf797aaebbda01364c720afe1923532f2eda2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.9 MB (283919998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e884ca2e9ce1159142420bc3ee02ba569f084ff83398c22ddbc477cb4f4d2747`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b62fe54a8ddff1cea73d9c0b7af74dcde3ee82344dedab67443c2619cc0247a`  
		Last Modified: Mon, 28 Dec 2026 22:03:04 GMT  
		Size: 255.8 MB (255765883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:bf7c612f601ee5ee53eea7de80f1f92207833ad6087b30e2411f9f00d2928884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4175675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddd1fbcc1f04ebceb3092bb84a92128e120c4b9fd96cc1173d5ba050cfa14eec`

```dockerfile
```

-	Layers:
	-	`sha256:a9dbbf490866939d66d88325304bc3c07c6aa18da6f9d5b4ef3286e8e82aebd4`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 4.2 MB (4162253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97d23909d557b94c2167df5f799c66b00a672bf1892e090e5cdbc61dc5d72c4d`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 13.4 KB (13422 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim-bookworm` - linux; 386

```console
$ docker pull rust@sha256:cc6561c9373b52a6802f7a4f1c1b9a824d092036294b062dd48a2acf5107927e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.4 MB (345356141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a42d7ba47cba2d4600339fca0ddeea9a8ff5b861fd9768a49de5bb9794de6ba7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 21:59:35 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:35 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:35 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42939a9ea4ee71a075acdd956339a8e9d3da3fa394f19225a0b95e844ed9acf6`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 316.1 MB (316113624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:1277e0fa56cebe9655e1f56ed1c6b536de6dbe62b181364f4c6a6779a4e2df62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4130626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1e39ae50ab195d347f069369675d20873ac0f5ba9623a002c6c6900e9bd3926`

```dockerfile
```

-	Layers:
	-	`sha256:812f2452e2670f0d7d1e8cc63a7a7fce3d41bcf221b8caaa6c1500fe1c2c931c`  
		Last Modified: Mon, 28 Dec 2026 22:00:35 GMT  
		Size: 4.1 MB (4117340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24cc81d8311432a393e767183ea8796a23521b9d27914551c0c55902cb71d778`  
		Last Modified: Mon, 28 Dec 2026 22:00:34 GMT  
		Size: 13.3 KB (13286 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-slim-trixie`

```console
$ docker pull rust@sha256:a0a889b16d00a64526373e9066a2b276b9ed8d4ca2c9e0c9607dbfeaab4db411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101-slim-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-slim-trixie` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101-trixie`

```console
$ docker pull rust@sha256:a5d76ab59567419a8985e44499adc7609f2d6229a004d02b300d9d9947d76fc2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101-trixie` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0`

```console
$ docker pull rust@sha256:a5d76ab59567419a8985e44499adc7609f2d6229a004d02b300d9d9947d76fc2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-alpine`

```console
$ docker pull rust@sha256:736c504e062cbb28d27e39f72944a4e7ed31b524444cd3a908cb3f06250f3247
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101.0-alpine` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-alpine3.22`

```console
$ docker pull rust@sha256:b16751f287ccf49a73799790b60980b750b8e073f582a6ed0726150517d313d0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101.0-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:544a49b5f3da997fe4df5ac3b1f57a48b8dfbbd13b0887b7e40195eb87c03558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.3 MB (348276067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2ad345f592e80762122a7b186eb84381f1e1a914d6d22144449392bcdace602`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:00 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:00 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:00 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:14 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df35d0f04106950dd1a44e276a69810ae7dfffbf6633f58ef967d53f26d5a603`  
		Last Modified: Mon, 28 Dec 2026 22:03:15 GMT  
		Size: 61.7 MB (61682400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d84bc5c31da78319dbbae295dee7d251f9253279f4c8dd18b7159702f37c428`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 282.5 MB (282466282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:80d2bb5e145efdf712eb6f0948299d77c3627c7b5587ea2f7073bf2f32fe5ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1052397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054ff2750327be44bfb90a198e35324eb8d57ff0c994e723fa37eae9b0aedd93`

```dockerfile
```

-	Layers:
	-	`sha256:d7ef485cecb4907b9b193d603bbccb3d9b4b8fca0a4158a8141f67e8bf0f216e`  
		Last Modified: Mon, 28 Dec 2026 22:03:12 GMT  
		Size: 1.0 MB (1039493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70a7ff5e0d19d6ceb4340062841b7fff4bf351bf741a716814a1176a081f3f5d`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-alpine3.23`

```console
$ docker pull rust@sha256:823833a960bd62dbbfeac7670ee129a0cd4abded6782a2cea87b22d8e54b9743
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101.0-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:dd08ab032fd68913e8f1df02e56c2e49cb7cd45abc5a332d7905de2800bbdb9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353118805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0db920122013e2f34531d0a1c44f148f93c98ef8bf8c2b3fd5863dc5a1e429`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:02 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:02 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:02 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:16 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239954ab8d3bdfd211ad18911ca8c5f377d77c0973e724b1f1d0eddf472a4e12`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 66.5 MB (66462373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12fdf6dd9acb0ce47586bb0237595c538958b0bda0e1611609e121bf4af25a`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 282.5 MB (282466211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5edc8cf49b2aa36dc2fdafd7adf51b4642e5f6349878d26788156b065b894672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1075719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3ca3d9104d72662ab38f2ba090c7188e40d1e13464a3a551e54a8c3afc0bbc`

```dockerfile
```

-	Layers:
	-	`sha256:1e559e5f596899206a30e08c732d27e11d7d07e19ad8f5a7a4a3676a3a58e7fc`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 1.1 MB (1062815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0dbe91e270db8a3d52a50a0502164777a7dc69fa8776484517627522fe2b17a8`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-alpine3.24`

```console
$ docker pull rust@sha256:b8bfd7871553ed67cdd0e5bf4da0aaa8d4ad5195ea9e1f267afcbf57a4878dbd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101.0-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:ed554677d417ae511fdd0026f8d1785ccd4816e3d36b3ccfe658798a7083e11d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353134509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2b549af807a159ea3c3537370baf886d928d6cbefea3fc0562cb27bd108ed2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a2440a2b5663d83e681ccd1d0b7bfad8271c1ba247770dfd4d788c7217a9a2`  
		Last Modified: Mon, 28 Dec 2026 22:03:25 GMT  
		Size: 66.5 MB (66477707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdcb965c37912b9e507c666f6c6c1edf13f3b784b70c854930cf0fe0bb304de`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 282.5 MB (282466207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:b0692301349830c3cb30a28aa647c5e855d694bc992313f2108844c215726ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf0e0022f941a54667a5830e73482cabc98ae58b4a3af5460f7bb5f594f0fb`

```dockerfile
```

-	Layers:
	-	`sha256:800ad77f5f0378ff0f257056290a1a431b6f946c9a273f453ae4efafead31afe`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca604b2b4217a53f65315b42fa1d21bc04a25cb79a6379d456741b5c7898001e`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-alpine3.25`

```console
$ docker pull rust@sha256:736c504e062cbb28d27e39f72944a4e7ed31b524444cd3a908cb3f06250f3247
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1.101.0-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-bookworm`

```console
$ docker pull rust@sha256:6fab2a61fbff416acfa31f0df299e4a6b377d48a7685932f79e1b947ad83b581
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:255800f2a2858b659f43775d84bd9aa9cc81648c798b68e17f9f9e2b0ea9f116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **564.9 MB (564901510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed4017ddb1ea01a8cdac8db3b8eb237e24b5da07f979ed24895553a92a367a1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:13:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:01:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:24 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:570372fe62aa55616a8167c41b3e5bf910cbe4c642273740601ced6e103714d7`  
		Last Modified: Sat, 19 Dec 2026 05:13:44 GMT  
		Size: 175.9 MB (175929737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987dbf9f615bac9c2a6a7bf756921e488bf1551dda035557a2e3ee9125086079`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 263.3 MB (263263255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:f9ff04941f9b34e47afe8471307839d69c2e53b9c589af81a88f104880fdce0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15897075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9df4da64db68944df643c5e11938cab19caf20ff7603daf79bfe4f6d8011c8d`

```dockerfile
```

-	Layers:
	-	`sha256:bbbf15a0d76f00888af8d0cb89f5e4c28b1281f1a58027efc1ac8cab29b20920`  
		Last Modified: Mon, 28 Dec 2026 22:02:33 GMT  
		Size: 15.9 MB (15883888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e6f661e48abcb091bb0fdcd471124d4281ead73ea2238e5a5f6632eedc9b260`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 13.2 KB (13187 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:6a95e4eeb07e591f7f06854107c1a03023ed8f6ee4dc1cb6135beecbe5362f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.0 MB (530044841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f81ee763abb49ed0a3f4ff2ac17c09dac0986d84d9724beda82e0e629d198391`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17bc6e8069f83af55cf2cdb1e05c5cdadaa85254f6ba8d624f5050a1ee5802b`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c0b83f00247d8fb8c28aa8072412491a56baeaaf6f19c8a071785e7b26b89927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16130822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4fab5b986956bea6ec66583111353c489ccdadca62b5f68df1f04920535a30a`

```dockerfile
```

-	Layers:
	-	`sha256:2a1b1e5387c03cd9fb0ec926b34f2f8cf64f33abf43aac756f9add18d82e6b67`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 16.1 MB (16117612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e07f284ced108751549363b5d28a45f2c3668c500484788c2d364bd9ab4888b0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 13.2 KB (13210 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-bookworm` - linux; 386

```console
$ docker pull rust@sha256:4e35bba04bccd56c416c7a633f2416c0e9eb89fefcf9f40527d1c9ca3c4f4b75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **600.2 MB (600150514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79bff189329c8a786cc5444ae15b7a7f92dd8123fe6fc7920fa6bed391203853`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:31 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:31 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aceddee1582a4475a608bee2bda101e8a8b807c47a99cacb4e4d8f76ed85c4`  
		Last Modified: Mon, 28 Dec 2026 22:00:47 GMT  
		Size: 248.7 MB (248697817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c1a5fc2ded0c14cad3601574f9557c02c9517f4d867f10431084e7b0a06a2570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16076789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae6a8051c04d009766bc0743c3d8bf00ee5c0d65d3160cbf8aacdef43d4f26d5`

```dockerfile
```

-	Layers:
	-	`sha256:f4143e488fd0fb7e0caea1b76dac45ef8714dc9c797f8af757da5615d40cd1ec`  
		Last Modified: Mon, 28 Dec 2026 22:00:42 GMT  
		Size: 16.1 MB (16063714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a45bdf9c333845427894defa512f1f3fd7f16af231ab4f189c9f2a28e8b3ce5d`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 13.1 KB (13075 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-slim`

```console
$ docker pull rust@sha256:a0a889b16d00a64526373e9066a2b276b9ed8d4ca2c9e0c9607dbfeaab4db411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0-slim` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-slim-bookworm`

```console
$ docker pull rust@sha256:d220c66ec652f3f71bc929fd7d95b4e51dd4413c1c5c1c49a25c5f8ed6cc54f3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0-slim-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:afa6c7ef27c19baa07aa584cacade250b24d9ec40119f6f2b9ecfc13a1e63202
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.9 MB (334887716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643e90cc054a8d75f07b3084c3f6610e3e2af1d0f4a31b0f86ea714e3725c322`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:01:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ac112951823c08cdb4bf7023614e635245a2d4ad5143ff9739c42189dd01a`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 310.9 MB (310922368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:97e3213a9386a86c2b42a2222822f2af0b310ced7f4de3cdbff7146ffcb524c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3959872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd61a8bf1c4576b7833f262911e85835cefb4d9a2403fbc2bc856b6d7fdc285`

```dockerfile
```

-	Layers:
	-	`sha256:d9f7352d84b9f834e54b47e71a07ea2bdca6859a23dcc32daa09682da980a631`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 3.9 MB (3946474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ed5f479c61f681368fba84ca438c063deeb367a47b03d8faa2835d75a15df52`  
		Last Modified: Mon, 28 Dec 2026 22:02:31 GMT  
		Size: 13.4 KB (13398 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e981e99874d4345ab25ac68270bf797aaebbda01364c720afe1923532f2eda2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.9 MB (283919998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e884ca2e9ce1159142420bc3ee02ba569f084ff83398c22ddbc477cb4f4d2747`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b62fe54a8ddff1cea73d9c0b7af74dcde3ee82344dedab67443c2619cc0247a`  
		Last Modified: Mon, 28 Dec 2026 22:03:04 GMT  
		Size: 255.8 MB (255765883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:bf7c612f601ee5ee53eea7de80f1f92207833ad6087b30e2411f9f00d2928884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4175675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddd1fbcc1f04ebceb3092bb84a92128e120c4b9fd96cc1173d5ba050cfa14eec`

```dockerfile
```

-	Layers:
	-	`sha256:a9dbbf490866939d66d88325304bc3c07c6aa18da6f9d5b4ef3286e8e82aebd4`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 4.2 MB (4162253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97d23909d557b94c2167df5f799c66b00a672bf1892e090e5cdbc61dc5d72c4d`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 13.4 KB (13422 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim-bookworm` - linux; 386

```console
$ docker pull rust@sha256:cc6561c9373b52a6802f7a4f1c1b9a824d092036294b062dd48a2acf5107927e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.4 MB (345356141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a42d7ba47cba2d4600339fca0ddeea9a8ff5b861fd9768a49de5bb9794de6ba7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 21:59:35 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:35 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:35 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42939a9ea4ee71a075acdd956339a8e9d3da3fa394f19225a0b95e844ed9acf6`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 316.1 MB (316113624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:1277e0fa56cebe9655e1f56ed1c6b536de6dbe62b181364f4c6a6779a4e2df62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4130626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1e39ae50ab195d347f069369675d20873ac0f5ba9623a002c6c6900e9bd3926`

```dockerfile
```

-	Layers:
	-	`sha256:812f2452e2670f0d7d1e8cc63a7a7fce3d41bcf221b8caaa6c1500fe1c2c931c`  
		Last Modified: Mon, 28 Dec 2026 22:00:35 GMT  
		Size: 4.1 MB (4117340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24cc81d8311432a393e767183ea8796a23521b9d27914551c0c55902cb71d778`  
		Last Modified: Mon, 28 Dec 2026 22:00:34 GMT  
		Size: 13.3 KB (13286 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-slim-trixie`

```console
$ docker pull rust@sha256:a0a889b16d00a64526373e9066a2b276b9ed8d4ca2c9e0c9607dbfeaab4db411
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0-slim-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-slim-trixie` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:1.101.0-trixie`

```console
$ docker pull rust@sha256:a5d76ab59567419a8985e44499adc7609f2d6229a004d02b300d9d9947d76fc2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `rust:1.101.0-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1.101.0-trixie` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1.101.0-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:alpine`

```console
$ docker pull rust@sha256:5ae9033c41e3c7a416c4f3bb2599be3c4362c479c87001242cb51f0a7146837d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:alpine` - linux; amd64

```console
$ docker pull rust@sha256:6e755102b9e4a18a3c93569df0ea75c38881c9d1e4d82d46521835dc09e16095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354186924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6483d7ec41457c44df0d47ff4ed575601bfc60d82f29a4eb37363d39d8e18e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8ade898633330886c8baa41f56ec6f631841a0e8aac6df7e73b37bab949aec`  
		Last Modified: Thu, 17 Dec 2026 22:37:51 GMT  
		Size: 75.0 MB (75043820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347c4c011070cd573d3e09d3925b571b9f4813f37b12087536536681e9fd0dc0`  
		Last Modified: Thu, 17 Dec 2026 22:37:55 GMT  
		Size: 275.3 MB (275269287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine` - unknown; unknown

```console
$ docker pull rust@sha256:28d450cc6c3332b1b801e3c08e0ab636af4f73b46fc721e3b232e675e80646c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41353c059e6182c2f6d56dd946ee08a3afccd16f5dce04bbb733151e97c50fdc`

```dockerfile
```

-	Layers:
	-	`sha256:6f4329cc7e0dd8a81c5fa56c227de66747dfbcc22939faba1d70e99904c304e1`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cac3aece83c222db16c74b03e5a93277d38cccb303b401e33d4a6532b339e8d`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine` - linux; ppc64le

```console
$ docker pull rust@sha256:72a44113cf801657fd7802f10fc776670a913200b1318d28f21f059347d4d869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369471325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f835a45ede82222077ccc2b60055a91c59df5dacabf89f8868417e0c325d30c0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 06:33:25 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 06:33:25 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 06:33:25 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:27:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66935c83cf251616862b6739eb8c057d1308d616e36a4d3f3ffec722288bce57`  
		Last Modified: Wed, 16 Dec 2026 06:35:56 GMT  
		Size: 66.4 MB (66361900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74d4221b6a3f06bd2bf74bfcc63308be6e26641e62463c655206d6c05f1c118a`  
		Last Modified: Fri, 18 Dec 2026 00:30:23 GMT  
		Size: 299.3 MB (299270844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine` - unknown; unknown

```console
$ docker pull rust@sha256:360dcb9f7ed8e8709c8d579c51a4c9d00cc569dd954e5f999cd391fe09b3f685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5024f5fb1e2687f32662dd057fb3b9762d4b642b75c141b6ed03d0073395e45e`

```dockerfile
```

-	Layers:
	-	`sha256:9d0d76259442da51d8d17dc54ad2c6969ef36493d7f5609b9a85c22803372860`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62dc8e2c19db64b11cb13a110ca5c3a9628e354471f369a41b261181268e8429`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine` - linux; riscv64

```console
$ docker pull rust@sha256:6f2419b6dd851926862bdeb71cefaaaf4d36d6bafc3d07fb6c7039dcda0e8237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361183639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c5e2458ba3a9ea93c1d96248284685ce56263e7be5d841418f4cd1435b6457`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:30:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:30:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:30:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:32:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95bada61f9a846919c67bd4973d6f1e999c50f39e2ab318497cb5848ab70d972`  
		Last Modified: Sun, 20 Dec 2026 10:48:14 GMT  
		Size: 82.7 MB (82704903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1b657e41ac30b0f71d5080bf5a4544d0f9d25ce3be2fb859951aa8aeba44b23`  
		Last Modified: Sun, 20 Dec 2026 10:48:42 GMT  
		Size: 274.9 MB (274879484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine` - unknown; unknown

```console
$ docker pull rust@sha256:e18de2110a3861c0cbba2cfb964eec3684fd9d8bb2a987895916f4966d730739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1069352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2c0ea1a26e246774bad360ddcd532b81eff47b16692d8e46459738db034881`

```dockerfile
```

-	Layers:
	-	`sha256:b539b342afe2a1bb253ecd1b936e277144c990276fb898edb6ba6c58acf01ab8`  
		Last Modified: Sun, 20 Dec 2026 10:47:50 GMT  
		Size: 1.1 MB (1055289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4d12037ca4b411324e37b1abbf7910720c5f6961dd29d49edfd5170aa20cac4`  
		Last Modified: Sun, 20 Dec 2026 10:47:49 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:alpine3.22`

```console
$ docker pull rust@sha256:25daa0d985cc9dee163b55a4135276024ea4f3c3cdcdb92f32e435750afced16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:alpine3.22` - linux; amd64

```console
$ docker pull rust@sha256:3c6e6ef6ed7f769c3570469f7b7059318730df01099819c1168c161905b2d566
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344071237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:209111ffdd255ee38308be4adfe409a1fc1b2645c1c3b834ac0ef86eb46adb3b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:35:39 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:35:39 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:35:39 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:35:57 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc1cde3be999268eda851c6f5a022dacb0c7b4deea58c124a43d50a79f335138`  
		Last Modified: Thu, 17 Dec 2026 22:36:56 GMT  
		Size: 65.0 MB (65007550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4444de2691fb70304f50ec9177ecd3a3e11b193b2be9fed7407ed398d0d7e288`  
		Last Modified: Thu, 17 Dec 2026 22:37:01 GMT  
		Size: 275.3 MB (275269312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:6a90e55218d8f17bf20f13b54e3242b441a7aac9af8f8497b154771085562147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **972.7 KB (972701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:349fcb4a4e1152734dfd26b30f00287e58e649b6ca0efc3ce9f2a78699b39823`

```dockerfile
```

-	Layers:
	-	`sha256:c60d22b808c89524cca296f431c6870fec7a917bfada144c056eb980c42d0012`  
		Last Modified: Thu, 17 Dec 2026 22:36:53 GMT  
		Size: 959.9 KB (959916 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42168bd15346544bba8ef11fcd79f72fd1ebede99256b816cd1c8fde9bfdfdb3`  
		Last Modified: Thu, 17 Dec 2026 22:36:53 GMT  
		Size: 12.8 KB (12785 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.22` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:544a49b5f3da997fe4df5ac3b1f57a48b8dfbbd13b0887b7e40195eb87c03558
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.3 MB (348276067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2ad345f592e80762122a7b186eb84381f1e1a914d6d22144449392bcdace602`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:00 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:00 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:00 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:14 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df35d0f04106950dd1a44e276a69810ae7dfffbf6633f58ef967d53f26d5a603`  
		Last Modified: Mon, 28 Dec 2026 22:03:15 GMT  
		Size: 61.7 MB (61682400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d84bc5c31da78319dbbae295dee7d251f9253279f4c8dd18b7159702f37c428`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 282.5 MB (282466282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:80d2bb5e145efdf712eb6f0948299d77c3627c7b5587ea2f7073bf2f32fe5ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1052397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:054ff2750327be44bfb90a198e35324eb8d57ff0c994e723fa37eae9b0aedd93`

```dockerfile
```

-	Layers:
	-	`sha256:d7ef485cecb4907b9b193d603bbccb3d9b4b8fca0a4158a8141f67e8bf0f216e`  
		Last Modified: Mon, 28 Dec 2026 22:03:12 GMT  
		Size: 1.0 MB (1039493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70a7ff5e0d19d6ceb4340062841b7fff4bf351bf741a716814a1176a081f3f5d`  
		Last Modified: Mon, 28 Dec 2026 22:03:13 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.22` - linux; ppc64le

```console
$ docker pull rust@sha256:73de31dd1f8b05ea62749b15ddf04432cf33fa2d4e6cbb9f5768b63e415e476e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.5 MB (364483253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971894b4483782df6d6054a1ac00e2afefb60e53c67a95c02d1a42aecb56ef5c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:11 GMT
ADD alpine-minirootfs-3.22.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:11 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:22:47 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:22:47 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:22:47 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:23:12 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4be1a473c77a45524d8389eeb78602a090c801a1ec4c4187ac5060cd906c4712`  
		Last Modified: Thu, 05 Nov 2026 20:44:20 GMT  
		Size: 3.7 MB (3725514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33d271ef93ea3b293c969e2eeab608e80fe8ac62dac9706396fbb12b47bd0d7c`  
		Last Modified: Fri, 18 Dec 2026 00:25:43 GMT  
		Size: 61.5 MB (61486909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0d51d8afdcbc2da1df9a19b3a46e8331c73bfadbf62068f9c0d20d06b309dcc`  
		Last Modified: Fri, 18 Dec 2026 00:25:49 GMT  
		Size: 299.3 MB (299270830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:862532e64c3dfb160d19518a65c9855c4f5bda1c78c0df09db5ae5340abfeeff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **986.6 KB (986637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db000526c05ac453bead24a6b0d8ad4fe7055c47b3debc76b2cd0da65041740f`

```dockerfile
```

-	Layers:
	-	`sha256:6c0c2417807dddb50fc86320c5f36049d65efabf93d13fd2ef84d2db7316e850`  
		Last Modified: Fri, 18 Dec 2026 00:25:40 GMT  
		Size: 973.8 KB (973806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48b58d8daadea247182e1a2a675c73dbc81039a86ed06a6540acf9df77cc52ab`  
		Last Modified: Fri, 18 Dec 2026 00:25:40 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.22` - linux; riscv64

```console
$ docker pull rust@sha256:4314a7f07ac949e4a93ac0460de5a7697d67a155886c0ba6ad9c12429de05c33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352776584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5552853a4775b261a450358a80ca056a0f5bbdc193fec82feabc0518cd67d831`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 09:35:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 09:35:24 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 09:35:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 09:36:27 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a47007a19bcfa689531ad32e31367b7796f3ed3e8c4d66f5e6e50e9608a636f1`  
		Last Modified: Sun, 20 Dec 2026 09:52:17 GMT  
		Size: 74.4 MB (74384197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:011bf4c400a49cf8dfdb67a224dce93969c01ded00a46a1c76c61ae163bf852a`  
		Last Modified: Sun, 20 Dec 2026 09:52:46 GMT  
		Size: 274.9 MB (274879461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:a708cb82317d7543336a997275b16ef3daa8c9e9480984373380aaff691730a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1040090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3b1afa1c5d0dfdb402ba9509af05881c28972adcaa09dcc0325134fd27e144`

```dockerfile
```

-	Layers:
	-	`sha256:7c622fb913287a2c3a33530c3f7dd47b4890fe063ad2c363dfb9ab677c27acc0`  
		Last Modified: Sun, 20 Dec 2026 09:51:54 GMT  
		Size: 1.0 MB (1027259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd2f5f89b2999a66fd88aa46163cdc1a816fcea4c064c7b078b86133c4b79728`  
		Last Modified: Sun, 20 Dec 2026 09:51:54 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:alpine3.23`

```console
$ docker pull rust@sha256:30b09a839c0046f84ed67bc384f4420d7b49d188491cb21b10658fadf193df34
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:alpine3.23` - linux; amd64

```console
$ docker pull rust@sha256:7a63043130e60588bd3cd2503ece8458ba89b9f7e7f7b1c2d39f57ce436449af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354161038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e88f2c965e01b7fc0e10667bda0d5f9a8cc3f446f2a460d84ac9431a4f7014fa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:08 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:25 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf39f3f92e05b363c5217f42aa5cdafa9e63ca840c8e8d6426b7cc9bb6b8c6b`  
		Last Modified: Thu, 17 Dec 2026 22:37:19 GMT  
		Size: 75.0 MB (75039092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1a9d0a9d0b30420eafc57a4fae7ef37940ebc206eb8f0ba4e9b26dbad2ed7d5`  
		Last Modified: Thu, 17 Dec 2026 22:37:25 GMT  
		Size: 275.3 MB (275269357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:1819337770aa4d93da796b30476db61aa677ceb8485bda998670cfdf720cbac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1016338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f5c492a9f9a60622c57daa94161961390f1f63b70a803d8879cd9c420395e2c`

```dockerfile
```

-	Layers:
	-	`sha256:6ff50a33480bed88aa0ed09f8cd8a5d49afa014348cbc8d4ec5796f85a48664b`  
		Last Modified: Thu, 17 Dec 2026 22:37:16 GMT  
		Size: 1.0 MB (1003553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f7682eb2741ab01f320a03fc4243145d338c76facded54d8946b89d72df6480`  
		Last Modified: Thu, 17 Dec 2026 22:37:16 GMT  
		Size: 12.8 KB (12785 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.23` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:dd08ab032fd68913e8f1df02e56c2e49cb7cd45abc5a332d7905de2800bbdb9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353118805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c0db920122013e2f34531d0a1c44f148f93c98ef8bf8c2b3fd5863dc5a1e429`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:02 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:02 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:02 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:16 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:239954ab8d3bdfd211ad18911ca8c5f377d77c0973e724b1f1d0eddf472a4e12`  
		Last Modified: Mon, 28 Dec 2026 22:03:19 GMT  
		Size: 66.5 MB (66462373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12fdf6dd9acb0ce47586bb0237595c538958b0bda0e1611609e121bf4af25a`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 282.5 MB (282466211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5edc8cf49b2aa36dc2fdafd7adf51b4642e5f6349878d26788156b065b894672
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1075719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a3ca3d9104d72662ab38f2ba090c7188e40d1e13464a3a551e54a8c3afc0bbc`

```dockerfile
```

-	Layers:
	-	`sha256:1e559e5f596899206a30e08c732d27e11d7d07e19ad8f5a7a4a3676a3a58e7fc`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 1.1 MB (1062815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0dbe91e270db8a3d52a50a0502164777a7dc69fa8776484517627522fe2b17a8`  
		Last Modified: Mon, 28 Dec 2026 22:03:16 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.23` - linux; ppc64le

```console
$ docker pull rust@sha256:7d860fa3bd1925cce9976137677e6697fa453f071e86e9c3364d06a4bc4f74dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.4 MB (369436816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d76e52dd337c4c5c914d550aff08ad2a533fa10a7bfaf38ab3068f2fc9cb3c4f`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:24:12 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:24:12 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:24:12 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:24:31 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82ff3b7c1db1986fc6bce3953260841cc895a202601b958c5e3fad8270f6e541`  
		Last Modified: Fri, 18 Dec 2026 00:27:08 GMT  
		Size: 66.3 MB (66347089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca7efb5cf0b6595397bb80be9f3e9e88340b66daa7ef1991976ac93a5d7ad8a3`  
		Last Modified: Fri, 18 Dec 2026 00:27:12 GMT  
		Size: 299.3 MB (299270721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:652d806963a33703bca6755d02d8c0469323b4ed94b7d0c31f0fac6b0d63b859
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1010052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88469494ed5b4d9672faf261d7eb96d7126b47d26f8156e62ff466b8624d1791`

```dockerfile
```

-	Layers:
	-	`sha256:da3f7a67ad440d1e717929c9dd05317c25221a4ab4b23c74f074ffb478a52120`  
		Last Modified: Fri, 18 Dec 2026 00:27:05 GMT  
		Size: 997.2 KB (997221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:341b94127d386cf2f9afb81159a7e8a7e93f1690cdf833b7605ae4fdbf0cc323`  
		Last Modified: Fri, 18 Dec 2026 00:27:05 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.23` - linux; riscv64

```console
$ docker pull rust@sha256:ba0bfb9ef71b6f4806d086b76bcc4e6434fcf1d6172ca19bda2e36cda25b0416
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.1 MB (361140819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2674a3df375f06b5713604f0e1b56ca46a01fee57e3a58d705d7d0dcf54dd9aa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 09:53:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 09:53:36 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 09:53:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 09:54:41 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81a7e957906da1968a16386053ef903619844a5a6c877f9898f922da81908c39`  
		Last Modified: Sun, 20 Dec 2026 10:10:55 GMT  
		Size: 82.7 MB (82681176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe5a180cf56a8f9050348aff39c437665fe0645bdea6a4b5e2b8886143e6113c`  
		Last Modified: Sun, 20 Dec 2026 10:11:24 GMT  
		Size: 274.9 MB (274879514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.23` - unknown; unknown

```console
$ docker pull rust@sha256:5e5afed0529938477b431e7be7b4e12a25a2446c35f91cb7dcfedc576ebbc91b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1064696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c082574c80d27ba0540ccefe1505e9ad361906340a1eebdecc191fe3c1d05de0`

```dockerfile
```

-	Layers:
	-	`sha256:397e300f6508988278da17d9965045130a707228657ceb970057a1ba94f44939`  
		Last Modified: Sun, 20 Dec 2026 10:10:29 GMT  
		Size: 1.1 MB (1051866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a32653a3b7e35ecdd004b3ed292264a7642a2fa472edac52ebb0c097a92845f`  
		Last Modified: Sun, 20 Dec 2026 10:10:28 GMT  
		Size: 12.8 KB (12830 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:alpine3.24`

```console
$ docker pull rust@sha256:b7927065249eb449d02844e37bd46d48177ed1a2b95ff6059611adc024234311
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:alpine3.24` - linux; amd64

```console
$ docker pull rust@sha256:e84b4ddaa9d59ea899d5db15e1d6aa2191d59d74aefebb3fba9493c32d9078c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354168343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1176650ed8198ae7221e58bc4aacec8a7330137411d4e5ab3fdd3df8a2f31daa`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:12 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:12 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:12 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a3986b471e1fbd35c42bc23fe71e7a45aa1cf6da95552d58889910492f40d8`  
		Last Modified: Thu, 17 Dec 2026 22:37:23 GMT  
		Size: 75.0 MB (75045375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ba6ab6d7bb0d7fe7e701c591c0f8a794e0a10c8b42692963924681ebc966994`  
		Last Modified: Thu, 17 Dec 2026 22:37:27 GMT  
		Size: 275.3 MB (275269295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:681d202087964941db2e7f3a6572212378ca171999db37121c70113b579cc84a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1018356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04cd06fdf98a6a47fb9e3491466a5629bc528b3290ca5cb6adabf22aa761fd6a`

```dockerfile
```

-	Layers:
	-	`sha256:e1bb7cee24e25a3f0ad4d5d12081c113dc97d095a1d3eab45d9f436a4bced19f`  
		Last Modified: Thu, 17 Dec 2026 22:37:20 GMT  
		Size: 1.0 MB (1005572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b58583eefa8b6735661282a7dd52d2ca35960de2f250e5adca686c638ddec29e`  
		Last Modified: Thu, 17 Dec 2026 22:37:20 GMT  
		Size: 12.8 KB (12784 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:ed554677d417ae511fdd0026f8d1785ccd4816e3d36b3ccfe658798a7083e11d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353134509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2b549af807a159ea3c3537370baf886d928d6cbefea3fc0562cb27bd108ed2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a2440a2b5663d83e681ccd1d0b7bfad8271c1ba247770dfd4d788c7217a9a2`  
		Last Modified: Mon, 28 Dec 2026 22:03:25 GMT  
		Size: 66.5 MB (66477707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdcb965c37912b9e507c666f6c6c1edf13f3b784b70c854930cf0fe0bb304de`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 282.5 MB (282466207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:b0692301349830c3cb30a28aa647c5e855d694bc992313f2108844c215726ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf0e0022f941a54667a5830e73482cabc98ae58b4a3af5460f7bb5f594f0fb`

```dockerfile
```

-	Layers:
	-	`sha256:800ad77f5f0378ff0f257056290a1a431b6f946c9a273f453ae4efafead31afe`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca604b2b4217a53f65315b42fa1d21bc04a25cb79a6379d456741b5c7898001e`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.24` - linux; ppc64le

```console
$ docker pull rust@sha256:d49a4f8ef2c62f1f7dc1456e223e0713f146711c3229b9c9e16776fcfa435459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369458392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b3965e394596ab8a4e7b53546e17655298f43cc4574620a2d83c73e9e02e987`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Fri, 18 Dec 2026 00:26:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:26:05 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Fri, 18 Dec 2026 00:26:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:26:24 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de1aa8e786a1a4a64531f4bd75e6339ae05b31c72e5875615e8398d90d5d94be`  
		Last Modified: Fri, 18 Dec 2026 00:29:02 GMT  
		Size: 66.4 MB (66365618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a020f770ade11bc19b1af4080e472ecaebe66896f0d5603575ec22481ac0fb6`  
		Last Modified: Fri, 18 Dec 2026 00:29:06 GMT  
		Size: 299.3 MB (299270854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:ce33b49aee40b73475ff9ce8768ca2764a84727b27b6b28443fa84f48f43e61c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1012073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88a7301ce6af1929750174eeb3f27603d0b12a333e4f130027eed7ab388a0151`

```dockerfile
```

-	Layers:
	-	`sha256:b02ace2a0d6967915fc662f34a040c2e9ce4aef1687f0a0af49aef3dbc221485`  
		Last Modified: Fri, 18 Dec 2026 00:28:59 GMT  
		Size: 999.2 KB (999242 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1af9ace1e43c65a7af4c8d91882c5139733a715998379a770d88e846e3627cf5`  
		Last Modified: Fri, 18 Dec 2026 00:28:59 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.24` - linux; riscv64

```console
$ docker pull rust@sha256:ecf2e3bdf6cfea33e790931ed36bf114f5ab425596428aba38fc559609f4c847
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361168328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ea7e9d434b6c9a11d03916f166e393e046ca39b0d608ac04234cc1361fba4df`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:12:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:12:30 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:12:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:13:32 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c51a2a86482f5856b846f0e160b7e351f04200311b43d30d3ca38d529af5f01`  
		Last Modified: Sun, 20 Dec 2026 10:29:40 GMT  
		Size: 82.7 MB (82708301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af2669e4730b2826c9826a52cf91688ba472f73bdf1f76b3140a60297557e1c9`  
		Last Modified: Sun, 20 Dec 2026 10:30:07 GMT  
		Size: 274.9 MB (274879417 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:73db071a319fab52d9a0663c8e48a0ac29e0e104505b32b8d1f1d84b48adf479
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1066718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67f80bfded4810aaa844c82697d009c46e2e3fea5e907950a41bf4509a54f622`

```dockerfile
```

-	Layers:
	-	`sha256:7800124f864a7d1e4ee41d41fa9ef7f3905b2e6176bf6c93388bc98a37f5affb`  
		Last Modified: Sun, 20 Dec 2026 10:29:16 GMT  
		Size: 1.1 MB (1053887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60766b2dcb1355eaf84518f8323d90d7689ccfafbe7bbec79d95d053b53c995e`  
		Last Modified: Sun, 20 Dec 2026 10:29:15 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:alpine3.25`

```console
$ docker pull rust@sha256:5ae9033c41e3c7a416c4f3bb2599be3c4362c479c87001242cb51f0a7146837d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown

### `rust:alpine3.25` - linux; amd64

```console
$ docker pull rust@sha256:6e755102b9e4a18a3c93569df0ea75c38881c9d1e4d82d46521835dc09e16095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354186924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6483d7ec41457c44df0d47ff4ed575601bfc60d82f29a4eb37363d39d8e18e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8ade898633330886c8baa41f56ec6f631841a0e8aac6df7e73b37bab949aec`  
		Last Modified: Thu, 17 Dec 2026 22:37:51 GMT  
		Size: 75.0 MB (75043820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347c4c011070cd573d3e09d3925b571b9f4813f37b12087536536681e9fd0dc0`  
		Last Modified: Thu, 17 Dec 2026 22:37:55 GMT  
		Size: 275.3 MB (275269287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:28d450cc6c3332b1b801e3c08e0ab636af4f73b46fc721e3b232e675e80646c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41353c059e6182c2f6d56dd946ee08a3afccd16f5dce04bbb733151e97c50fdc`

```dockerfile
```

-	Layers:
	-	`sha256:6f4329cc7e0dd8a81c5fa56c227de66747dfbcc22939faba1d70e99904c304e1`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cac3aece83c222db16c74b03e5a93277d38cccb303b401e33d4a6532b339e8d`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.25` - linux; ppc64le

```console
$ docker pull rust@sha256:72a44113cf801657fd7802f10fc776670a913200b1318d28f21f059347d4d869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369471325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f835a45ede82222077ccc2b60055a91c59df5dacabf89f8868417e0c325d30c0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 06:33:25 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 06:33:25 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 06:33:25 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:27:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66935c83cf251616862b6739eb8c057d1308d616e36a4d3f3ffec722288bce57`  
		Last Modified: Wed, 16 Dec 2026 06:35:56 GMT  
		Size: 66.4 MB (66361900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74d4221b6a3f06bd2bf74bfcc63308be6e26641e62463c655206d6c05f1c118a`  
		Last Modified: Fri, 18 Dec 2026 00:30:23 GMT  
		Size: 299.3 MB (299270844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:360dcb9f7ed8e8709c8d579c51a4c9d00cc569dd954e5f999cd391fe09b3f685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5024f5fb1e2687f32662dd057fb3b9762d4b642b75c141b6ed03d0073395e45e`

```dockerfile
```

-	Layers:
	-	`sha256:9d0d76259442da51d8d17dc54ad2c6969ef36493d7f5609b9a85c22803372860`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62dc8e2c19db64b11cb13a110ca5c3a9628e354471f369a41b261181268e8429`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:alpine3.25` - linux; riscv64

```console
$ docker pull rust@sha256:6f2419b6dd851926862bdeb71cefaaaf4d36d6bafc3d07fb6c7039dcda0e8237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361183639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c5e2458ba3a9ea93c1d96248284685ce56263e7be5d841418f4cd1435b6457`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:30:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:30:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:30:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:32:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95bada61f9a846919c67bd4973d6f1e999c50f39e2ab318497cb5848ab70d972`  
		Last Modified: Sun, 20 Dec 2026 10:48:14 GMT  
		Size: 82.7 MB (82704903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1b657e41ac30b0f71d5080bf5a4544d0f9d25ce3be2fb859951aa8aeba44b23`  
		Last Modified: Sun, 20 Dec 2026 10:48:42 GMT  
		Size: 274.9 MB (274879484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:e18de2110a3861c0cbba2cfb964eec3684fd9d8bb2a987895916f4966d730739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1069352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2c0ea1a26e246774bad360ddcd532b81eff47b16692d8e46459738db034881`

```dockerfile
```

-	Layers:
	-	`sha256:b539b342afe2a1bb253ecd1b936e277144c990276fb898edb6ba6c58acf01ab8`  
		Last Modified: Sun, 20 Dec 2026 10:47:50 GMT  
		Size: 1.1 MB (1055289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4d12037ca4b411324e37b1abbf7910720c5f6961dd29d49edfd5170aa20cac4`  
		Last Modified: Sun, 20 Dec 2026 10:47:49 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:bookworm`

```console
$ docker pull rust@sha256:5d5f3e6fc98238e89952fd649e83ae90ec55483c27e44a1c51a0dc41f3ab3f17
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `rust:bookworm` - linux; amd64

```console
$ docker pull rust@sha256:0a933300da219c824fb1c34a4ffef9a6579eaab7ddbf175c3f8db68ddab345c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **573.0 MB (572978712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df05a902a6aee721e0c995b14e2e3285519ba77a1356568fafc2a708b7688462`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:38:06 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:06 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:06 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55abb2a91a4b88cbfd3695edc4d0eb74534aa13938e03eff8cc3386bbdeac96`  
		Last Modified: Sat, 19 Dec 2026 04:15:42 GMT  
		Size: 212.0 MB (212049202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1b0dcd7bec1065c015c6b58846bb126a52bb3f413047c236b935c0b86ae23d`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 224.1 MB (224089901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:78d0607fe9bae0f27f20494f8a654bd9f2522a17215714e58469716450054eff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16102192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:132cc229feef22aeb88c9fc8ab6f2c54d5662cdeb003da8c20eb89531de6921e`

```dockerfile
```

-	Layers:
	-	`sha256:b9d9a477cc015ad754c22d4d3f30b1d49cf4d09363c771e99520f99784627747`  
		Last Modified: Sat, 19 Dec 2026 05:39:01 GMT  
		Size: 16.1 MB (16089085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1ca9b388b0e174967d188384b3e6c517ccc9f91e1fbd68ac9ff9ad511adcc89`  
		Last Modified: Sat, 19 Dec 2026 05:39:00 GMT  
		Size: 13.1 KB (13107 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:255800f2a2858b659f43775d84bd9aa9cc81648c798b68e17f9f9e2b0ea9f116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **564.9 MB (564901510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ed4017ddb1ea01a8cdac8db3b8eb237e24b5da07f979ed24895553a92a367a1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:13:11 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:01:24 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:24 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:24 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:570372fe62aa55616a8167c41b3e5bf910cbe4c642273740601ced6e103714d7`  
		Last Modified: Sat, 19 Dec 2026 05:13:44 GMT  
		Size: 175.9 MB (175929737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987dbf9f615bac9c2a6a7bf756921e488bf1551dda035557a2e3ee9125086079`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 263.3 MB (263263255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:f9ff04941f9b34e47afe8471307839d69c2e53b9c589af81a88f104880fdce0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.9 MB (15897075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9df4da64db68944df643c5e11938cab19caf20ff7603daf79bfe4f6d8011c8d`

```dockerfile
```

-	Layers:
	-	`sha256:bbbf15a0d76f00888af8d0cb89f5e4c28b1281f1a58027efc1ac8cab29b20920`  
		Last Modified: Mon, 28 Dec 2026 22:02:33 GMT  
		Size: 15.9 MB (15883888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e6f661e48abcb091bb0fdcd471124d4281ead73ea2238e5a5f6632eedc9b260`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 13.2 KB (13187 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:6a95e4eeb07e591f7f06854107c1a03023ed8f6ee4dc1cb6135beecbe5362f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **530.0 MB (530044841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f81ee763abb49ed0a3f4ff2ac17c09dac0986d84d9724beda82e0e629d198391`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:05 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ec7a37b2aa4aabd81422a07355eba1816572bde488ac81c5af85847c411079b`  
		Last Modified: Sat, 19 Dec 2026 04:15:44 GMT  
		Size: 203.6 MB (203573221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17bc6e8069f83af55cf2cdb1e05c5cdadaa85254f6ba8d624f5050a1ee5802b`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c0b83f00247d8fb8c28aa8072412491a56baeaaf6f19c8a071785e7b26b89927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16130822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4fab5b986956bea6ec66583111353c489ccdadca62b5f68df1f04920535a30a`

```dockerfile
```

-	Layers:
	-	`sha256:2a1b1e5387c03cd9fb0ec926b34f2f8cf64f33abf43aac756f9add18d82e6b67`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 16.1 MB (16117612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e07f284ced108751549363b5d28a45f2c3668c500484788c2d364bd9ab4888b0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 13.2 KB (13210 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:bookworm` - linux; 386

```console
$ docker pull rust@sha256:4e35bba04bccd56c416c7a633f2416c0e9eb89fefcf9f40527d1c9ca3c4f4b75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **600.2 MB (600150514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79bff189329c8a786cc5444ae15b7a7f92dd8123fe6fc7920fa6bed391203853`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:06 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 21:59:31 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:31 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:31 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215922c4240d848290d78c85ed5a909f493192bf4a19a5d2b394f0f909e10f5d`  
		Last Modified: Sat, 19 Dec 2026 04:15:46 GMT  
		Size: 211.0 MB (210954165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aceddee1582a4475a608bee2bda101e8a8b807c47a99cacb4e4d8f76ed85c4`  
		Last Modified: Mon, 28 Dec 2026 22:00:47 GMT  
		Size: 248.7 MB (248697817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:c1a5fc2ded0c14cad3601574f9557c02c9517f4d867f10431084e7b0a06a2570
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16076789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae6a8051c04d009766bc0743c3d8bf00ee5c0d65d3160cbf8aacdef43d4f26d5`

```dockerfile
```

-	Layers:
	-	`sha256:f4143e488fd0fb7e0caea1b76dac45ef8714dc9c797f8af757da5615d40cd1ec`  
		Last Modified: Mon, 28 Dec 2026 22:00:42 GMT  
		Size: 16.1 MB (16063714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a45bdf9c333845427894defa512f1f3fd7f16af231ab4f189c9f2a28e8b3ce5d`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 13.1 KB (13075 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:bookworm` - linux; ppc64le

```console
$ docker pull rust@sha256:b13a5812539508499806ca0b5043868eb8a52bfb78e86f7b80bbbcbb0a823f5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **663.1 MB (663122342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06d2cbb4474904d1ea35bc3aa5a072e9e06d8ea3c0195cd60afd70d096f8c74c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:48:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 14:49:03 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d6e59720e7322a93fdc426ed7c88aeb531c55caa57fbd5b42cc982872246`  
		Last Modified: Sat, 19 Dec 2026 04:47:17 GMT  
		Size: 25.5 MB (25515085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be248a8c16616a725bd3acf7c722e13f9a426c08d6de018ff91820b5ee2bbde9`  
		Last Modified: Sat, 19 Dec 2026 11:48:58 GMT  
		Size: 69.9 MB (69899420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b1c20a3cec17f3b884038892c48fa6cf37dc63f5ba792749a1524c65522fe`  
		Last Modified: Sat, 19 Dec 2026 14:50:27 GMT  
		Size: 215.3 MB (215295248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e88061514af98d4a9a9d2b511b1c8818b7fe02d5056e46e2d9fa806a001eaf9c`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 300.0 MB (300045793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:6a3cc55eaf6363b4ffc963a86481a1f179aac11e228e61c53ea73c46891978bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16078060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71a5114fba1380418c003713dd9e11a93f3e8b0c726f563368e25c8b99672099`

```dockerfile
```

-	Layers:
	-	`sha256:45951014d2d92d0e4a1a2ef88fc1b6847b571abb2bcc065d8e2edcc3187cf095`  
		Last Modified: Sat, 19 Dec 2026 20:53:21 GMT  
		Size: 16.1 MB (16064909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6bf90defa646d3b406d3832d1e606c2134ba2339c30cafa68f5ace005545c81f`  
		Last Modified: Sat, 19 Dec 2026 20:53:20 GMT  
		Size: 13.2 KB (13151 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:latest`

```console
$ docker pull rust@sha256:6590ddf2e9f6a8a3a6e7d5af0f51f8c2634760e14a744ecbde8ab8023ad5fc0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:latest` - linux; amd64

```console
$ docker pull rust@sha256:8bece81029a52ffc1e021b36a8488a00df85aed23332054ac1040d83d6f23e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.8 MB (604772618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11971d4a005f8d9b9a2a8fe3174dad7bdba942967f39c201e58f41ee5a7d7f8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:38:10 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:10 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:10 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd3394925678353fec`  
		Last Modified: Sat, 19 Dec 2026 04:16:26 GMT  
		Size: 237.5 MB (237546633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8b1c41ce07223f045d36adddce68aa36efb7077dd8f7592c79a5771c1bba08`  
		Last Modified: Sat, 19 Dec 2026 05:39:10 GMT  
		Size: 224.1 MB (224089805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:c432c2322eb43a9ee69b04af3a3d8b4d1189d7a3064c25e1daae236ed16fcafa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17518635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec1c9d3e754bad69e47b445f94e2ea67d37f4d8626116239f2e8df69cd6ca80b`

```dockerfile
```

-	Layers:
	-	`sha256:2ece956b33792a64b19638dcb96218bd85d603490262929ec6720d0856e8163b`  
		Last Modified: Sat, 19 Dec 2026 05:39:06 GMT  
		Size: 17.5 MB (17503220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8135681c042150a0f6a8b1ab240b2b1125b180cb7723bee035ca089e8247c4d6`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; ppc64le

```console
$ docker pull rust@sha256:3433f5340e3e6d3a33094af95a28e415056d3ac6f5dcfd17dd3676d6cec485c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.3 MB (686292775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f9146e9a570c8749dc57589922f9828531499875c68300dcb5fdcdbda31db28`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568dde57ac282a29f8a8331a8f0c81bf2188a41589529d946eced1c86ec1b925`  
		Last Modified: Sat, 19 Dec 2026 14:54:15 GMT  
		Size: 232.6 MB (232629364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21fe3885706df54180fb5ea6566b972ad2d99f66c832ef7a5f9d114ee923c5d`  
		Last Modified: Sat, 19 Dec 2026 20:53:32 GMT  
		Size: 300.0 MB (300045759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:f7f0681f215bc68a5bb74d6598862347210d0c1352a6b058992db1545d181486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17501068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a69c61205c12a40b328a1b340c762c3764f1ce306832b2a781fd8b75c467b2d1`

```dockerfile
```

-	Layers:
	-	`sha256:b27b115b60ed65ce2874746bb84149cd58cd64f38b736212b5a4dadb50146259`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 17.5 MB (17485585 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41aff8455e05e0f2fd825bd21fc23e4a0e8edf6998dc08aa93a3a6d3c4d37a69`  
		Last Modified: Sat, 19 Dec 2026 20:53:25 GMT  
		Size: 15.5 KB (15483 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; riscv64

```console
$ docker pull rust@sha256:755188d06ccc67d863795bbd7bedac1fcacda15faca19e6c04673f7b104dc573
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **744.0 MB (744019798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980a753bc66316decec788c9dc99efdd00657506839f499384b5af18460cdf9a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:50:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 07 Dec 2026 01:46:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 07 Dec 2026 01:46:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 07 Dec 2026 01:46:05 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='b1c8cb14e30889e7e2999e6b69e62d9e9b9ffc0f4df8180564d306d9680e6c55';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='3d5771c716551ee55368be40e02859705f06d725b31df07c15e3593be2d2a5de';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='9f608c142e0e38a78957d0661ba1dfaf0b6fb37184cfaa4b9a0aa57af6184282';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='ef58377096e940ed8ba0d7f8841e6d125922d9d218e04897a05b7f667cf6f5c5';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='d5b321db031525fbee38b736846f07a16df22b354a1964bbb79ff83495dbc0c9';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='df1762614062280a326ac988019ed1f8ceebeafa5fac95164a7201ff10e31d4b';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='e4a960952692ac3dfb5fa4f74e593517241b83e43a93fbdcf2213c811748f1ae';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a06765c47d4d26fd16ceaf411616502f5d47dc796b2c1b42f6cf0bdc0d9c49d`  
		Last Modified: Sat, 05 Dec 2026 13:07:28 GMT  
		Size: 329.5 MB (329524077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315cbb0db705f0f56f341dd61638ebacf7722ab7067df46131b117b5cd80d819`  
		Last Modified: Mon, 07 Dec 2026 02:01:09 GMT  
		Size: 274.9 MB (274907910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:32e926c4a870b114b350bb5231e679e290396eb5fb91e46884dadba94ae770e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17278145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fb3a9d0e1c13968ac43e09951b25defc1bbfa65947d610063d59e841f9bf382`

```dockerfile
```

-	Layers:
	-	`sha256:2e344ecc02dbaa39bddcde7ef2508ddadc3f08c16a14b2c617582d9230cd8ef6`  
		Last Modified: Mon, 07 Dec 2026 02:00:30 GMT  
		Size: 17.3 MB (17262668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b867e6d3a3421d7d180ee4c86586734e19eb2dfd16ea105c3f71706548f8de`  
		Last Modified: Mon, 07 Dec 2026 02:00:26 GMT  
		Size: 15.5 KB (15477 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:latest` - linux; s390x

```console
$ docker pull rust@sha256:55e0d26a76e25797151304014e6cd174f4be569bb1b77032ecbddcb0af7c56b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.5 MB (654477324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64731ea8101de7f0de1a5b0e2d94ffed8675c93fc709f32a10212834bdfc9df7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:50:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 06:50:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 06:50:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec48c6f751f7c563e2004e6ff4b3b8fcf79fe43cb3bc7b2bc8c3dfdccea4f5a9`  
		Last Modified: Sat, 19 Dec 2026 05:12:32 GMT  
		Size: 207.9 MB (207948056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57cb56826a4e87db48ab806f2c0871d33449791fc51787b7ab3d5c0f4f541bfc`  
		Last Modified: Sat, 19 Dec 2026 06:52:00 GMT  
		Size: 301.3 MB (301303863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:latest` - unknown; unknown

```console
$ docker pull rust@sha256:6ac5e1526aa949e3cd10f8760577d2f342acb4f5e3c6ef20f4ea97b691fea484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17286445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a03cb35d4f11417bf44e1a5ce66765a3e8291915be911f9c6b9d9f1b8b882b`

```dockerfile
```

-	Layers:
	-	`sha256:7a17a122a3e41b5536c92541002f9ded29ca777502a52d0fbcf0e81bd1d86bec`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 17.3 MB (17271030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af02d5795e989c56562ef5020a03df616f832108a4d620fa2a98d3e0a684e5e5`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:slim`

```console
$ docker pull rust@sha256:5eca70fb3abeb9e4bc348cdb1200c533f55f7ce3c70958b09a6b4295c8430025
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:slim` - linux; amd64

```console
$ docker pull rust@sha256:997d77b94b731f0a9fb2ece9f9f7619dd524f7239b141e6d5d6b39ef1b218a1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.4 MB (329424994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7903ec3881ab71dc435dd2d7aaf107767dae67984f8b79af6aaf8df66efb9a4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:07:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:07:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:07:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a3b9cbe892482f4dcfbfe89dce15f9003757971e990ee71486b36463e85520`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 299.5 MB (299495179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:8970ff0a9b39c3087ad78d3f15d2a43a048e04ade1478875f261ccefce064ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4232149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8627ec1840aa48974604c7ba7900d6caa64857bc12ce6b0382696bb11bdcb525`

```dockerfile
```

-	Layers:
	-	`sha256:f16ebfcfaf7988dc44d1d7a96944aeebb17de5bba5c321a87c40dbd38b673b5d`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 4.2 MB (4216498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc312faa0ab63270f7473f49320271a95ea97882f65dd69bfca94ae72a3f9e39`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 15.7 KB (15651 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; ppc64le

```console
$ docker pull rust@sha256:1545db7b98f5b9ac781d20a293c74f27b550aaa0c2d32607b65775c838f440e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.6 MB (400646397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940d22cdf3ad8469a01cb2e7961d51826b300db13a9b8f214b36953d55a7791f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:46:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:36 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84cd08c623d352b7d2e3ae35c0e13d22a24030c31b71e1f8319e91445f5a300`  
		Last Modified: Sat, 19 Dec 2026 09:49:18 GMT  
		Size: 366.9 MB (366908058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:13e6103160c6073c525689ecad880ea3bca52a936723c8db00bb66a6d12d2a10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4225651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f2c1d5ac8ba65b8521ea7ad87937a0f1ec98724f309801aef43bf3ace7e8422`

```dockerfile
```

-	Layers:
	-	`sha256:593b5d1e03a987a70631ca88ec1677be3ed5e7234dafaedae0e29af627986144`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 4.2 MB (4209931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb2e8784b6ca7216b59db616e0e6336c1037ba00fe8c9bb2422f33b99ae7c716`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; riscv64

```console
$ docker pull rust@sha256:adda523c99f0634335cd0c1346096084ae3048db640da3c9a7f297456c23a81d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.2 MB (397235193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71829cae1c541497b51145e414b0bc10b4c0e27ecef613a8793883b86c49d8c4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 02:09:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 24 Dec 2026 02:09:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 24 Dec 2026 02:09:30 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b36044b54ba8c4e46395e07c6345478d20f24b99bcfb7738c92c9201b22821fc`  
		Last Modified: Thu, 24 Dec 2026 02:28:13 GMT  
		Size: 368.8 MB (368814105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:9ddfe3cd5b5f6ff3f2ee989e0391272168cf7379776d18fe18b7dc650d01ce74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4304050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a4394877dd70261f20a328bf03946c2901f8c78819d81ab6e14b23aba1b4ee6`

```dockerfile
```

-	Layers:
	-	`sha256:68b95a087cbd40c8ac91210bf71e09375a7c8deb0ca75fb8c9a46742f69e88a7`  
		Last Modified: Thu, 24 Dec 2026 02:27:19 GMT  
		Size: 4.3 MB (4288330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:664a8fe6743fce7ca0d29353618f1f067a68549f1127c044c6cafe8cbf028508`  
		Last Modified: Thu, 24 Dec 2026 02:27:18 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim` - linux; s390x

```console
$ docker pull rust@sha256:9fe45bfe4e6d4ede963ca5d523c9ec4e0750f06f06dd0a38315be4e505a6764b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.7 MB (383669696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ce839c5ebb169373aad31e6c5b5f5e8790576e9dbc95e3fd0ce98871e95b7f9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:11:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 04:11:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 04:11:08 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7040750eca780a53af7d4178566690f737b6ac6932c35c9170f42d4b281b053c`  
		Last Modified: Sat, 19 Dec 2026 04:12:55 GMT  
		Size: 353.7 MB (353675461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim` - unknown; unknown

```console
$ docker pull rust@sha256:f0058ec7280937eb4729169a5652f368b7b7259ff504922b453361950f77674a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4041875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255a2d7164450cea5d2657cc7d8fcfd597c2f448f8bc38bb3d1f4a61c09a003e`

```dockerfile
```

-	Layers:
	-	`sha256:752e5c0ec3c20f6f9801a85f2aeed3506acb55b404249481deab87b563f8e66c`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 4.0 MB (4026223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bfedbe1ae71cc8433956a30e503d7dfc807ae15d582075f512bf4e74c208b74`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 15.7 KB (15652 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:slim-bookworm`

```console
$ docker pull rust@sha256:44ea468e7683beb9fa9f0f02813fc256b289d7e23a359a1a71ac0233534ea8b2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `rust:slim-bookworm` - linux; amd64

```console
$ docker pull rust@sha256:58a798b00ab7ecb28e321b8ecab332730417120762c88fcaf145b7fe9ccf9abc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322931911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4840a8abd40ffda7e51ff463d171ebca27f52147ffc8b5ccb1a27e235891c1f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:06:55 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:06:55 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:06:55 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1075a60bcbcd2817ba4804e63fc2a67784a3b8ed8024fe97e7e3b182574ae952`  
		Last Modified: Sat, 19 Dec 2026 03:07:55 GMT  
		Size: 294.7 MB (294678128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:3a99f9ebedfddb28755f93d71d19908c48d56515b865f060ce79b1fe972d25aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4153276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a613d2c00ebd4a1590af2ff515fe48315c1bde941c0c8208359d292479a07f1`

```dockerfile
```

-	Layers:
	-	`sha256:7854aa0fc8f8d2bff2399299607e80300f29db6435a648a770162353c47910db`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 4.1 MB (4139958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaca5176e0afe9c621c91368b59f9fd9831c7aaa64b819ff2b0abfc61b776456`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 13.3 KB (13318 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:afa6c7ef27c19baa07aa584cacade250b24d9ec40119f6f2b9ecfc13a1e63202
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.9 MB (334887716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:643e90cc054a8d75f07b3084c3f6610e3e2af1d0f4a31b0f86ea714e3725c322`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:01:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b67ac112951823c08cdb4bf7023614e635245a2d4ad5143ff9739c42189dd01a`  
		Last Modified: Mon, 28 Dec 2026 22:02:37 GMT  
		Size: 310.9 MB (310922368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:97e3213a9386a86c2b42a2222822f2af0b310ced7f4de3cdbff7146ffcb524c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3959872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd61a8bf1c4576b7833f262911e85835cefb4d9a2403fbc2bc856b6d7fdc285`

```dockerfile
```

-	Layers:
	-	`sha256:d9f7352d84b9f834e54b47e71a07ea2bdca6859a23dcc32daa09682da980a631`  
		Last Modified: Mon, 28 Dec 2026 22:02:32 GMT  
		Size: 3.9 MB (3946474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ed5f479c61f681368fba84ca438c063deeb367a47b03d8faa2835d75a15df52`  
		Last Modified: Mon, 28 Dec 2026 22:02:31 GMT  
		Size: 13.4 KB (13398 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e981e99874d4345ab25ac68270bf797aaebbda01364c720afe1923532f2eda2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.9 MB (283919998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e884ca2e9ce1159142420bc3ee02ba569f084ff83398c22ddbc477cb4f4d2747`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b62fe54a8ddff1cea73d9c0b7af74dcde3ee82344dedab67443c2619cc0247a`  
		Last Modified: Mon, 28 Dec 2026 22:03:04 GMT  
		Size: 255.8 MB (255765883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:bf7c612f601ee5ee53eea7de80f1f92207833ad6087b30e2411f9f00d2928884
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4175675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddd1fbcc1f04ebceb3092bb84a92128e120c4b9fd96cc1173d5ba050cfa14eec`

```dockerfile
```

-	Layers:
	-	`sha256:a9dbbf490866939d66d88325304bc3c07c6aa18da6f9d5b4ef3286e8e82aebd4`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 4.2 MB (4162253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97d23909d557b94c2167df5f799c66b00a672bf1892e090e5cdbc61dc5d72c4d`  
		Last Modified: Mon, 28 Dec 2026 22:02:59 GMT  
		Size: 13.4 KB (13422 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-bookworm` - linux; 386

```console
$ docker pull rust@sha256:cc6561c9373b52a6802f7a4f1c1b9a824d092036294b062dd48a2acf5107927e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.4 MB (345356141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a42d7ba47cba2d4600339fca0ddeea9a8ff5b861fd9768a49de5bb9794de6ba7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Mon, 28 Dec 2026 21:59:35 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:35 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:35 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42939a9ea4ee71a075acdd956339a8e9d3da3fa394f19225a0b95e844ed9acf6`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 316.1 MB (316113624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:1277e0fa56cebe9655e1f56ed1c6b536de6dbe62b181364f4c6a6779a4e2df62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4130626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1e39ae50ab195d347f069369675d20873ac0f5ba9623a002c6c6900e9bd3926`

```dockerfile
```

-	Layers:
	-	`sha256:812f2452e2670f0d7d1e8cc63a7a7fce3d41bcf221b8caaa6c1500fe1c2c931c`  
		Last Modified: Mon, 28 Dec 2026 22:00:35 GMT  
		Size: 4.1 MB (4117340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24cc81d8311432a393e767183ea8796a23521b9d27914551c0c55902cb71d778`  
		Last Modified: Mon, 28 Dec 2026 22:00:34 GMT  
		Size: 13.3 KB (13286 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-bookworm` - linux; ppc64le

```console
$ docker pull rust@sha256:cabcfea25b6992c37ecad3e4941897ffe1d04aeb997e8176558f349906882575
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.7 MB (400729150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec8cdd8d5453a9037cc1c385a133d62cbc4b2673e1d2434c2dd4e0305ae3cf69`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 09:46:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f03e348923663f49157046e31648f03b68a1f7359ae2ea3d87bff69274b56740`  
		Last Modified: Sat, 19 Dec 2026 09:49:16 GMT  
		Size: 368.6 MB (368641764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:d27e83b2c64ad4a61c598add12a122778c183dd1ab8e4d1950fe8c71958b8ebb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b7cbe7a6f05c120a3a71e697dff8a813148a43f67d9552b37de0e9c1f375ec7`

```dockerfile
```

-	Layers:
	-	`sha256:c63bce571cd60c65b2ca2ade7fda3cd856650ddb93cf5fd3c21fcb549873ae51`  
		Last Modified: Sat, 19 Dec 2026 09:49:08 GMT  
		Size: 4.1 MB (4112289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e9d9b4854f87f29d796bc29d7cb6090d9453f1fd5b6d7fa211b5d7dc15d3f88`  
		Last Modified: Sat, 19 Dec 2026 09:49:08 GMT  
		Size: 13.4 KB (13362 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:slim-trixie`

```console
$ docker pull rust@sha256:5eca70fb3abeb9e4bc348cdb1200c533f55f7ce3c70958b09a6b4295c8430025
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:slim-trixie` - linux; amd64

```console
$ docker pull rust@sha256:997d77b94b731f0a9fb2ece9f9f7619dd524f7239b141e6d5d6b39ef1b218a1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.4 MB (329424994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7903ec3881ab71dc435dd2d7aaf107767dae67984f8b79af6aaf8df66efb9a4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:07:33 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:07:33 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:07:33 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a3b9cbe892482f4dcfbfe89dce15f9003757971e990ee71486b36463e85520`  
		Last Modified: Sat, 19 Dec 2026 03:08:34 GMT  
		Size: 299.5 MB (299495179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:8970ff0a9b39c3087ad78d3f15d2a43a048e04ade1478875f261ccefce064ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4232149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8627ec1840aa48974604c7ba7900d6caa64857bc12ce6b0382696bb11bdcb525`

```dockerfile
```

-	Layers:
	-	`sha256:f16ebfcfaf7988dc44d1d7a96944aeebb17de5bba5c321a87c40dbd38b673b5d`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 4.2 MB (4216498 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc312faa0ab63270f7473f49320271a95ea97882f65dd69bfca94ae72a3f9e39`  
		Last Modified: Sat, 19 Dec 2026 03:08:28 GMT  
		Size: 15.7 KB (15651 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:766de8058a69932fd787a962d8b0ad848ab32f09887b80304604840645467b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.9 MB (339877523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5444fc076e188121888018d6313269f1313d2f166b34698b365c16fc7448dc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:01:34 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:34 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:34 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcbea71d4a487e08a5c780269eeb69af2c1f37f2e422250ffbbd78411d43cba1`  
		Last Modified: Mon, 28 Dec 2026 22:02:41 GMT  
		Size: 313.5 MB (313528783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7470344b964d394ab5f0acca1dc18ccec3ae9b1e5728a3f8e27035e40b1673ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4027532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb3a3b2fa5fc25f4c66cde017e1632c19911ef45416f09b833b899a5ab8c1cfc`

```dockerfile
```

-	Layers:
	-	`sha256:47056a0f4f94f08b5cf4675327cca81dc3f0e90ad3d98c8bf594928af86172f6`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 4.0 MB (4011768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f66d67736cc9ec124bb0722565fc7db02dc67fae170339aeb3a9238d1ac301f`  
		Last Modified: Mon, 28 Dec 2026 22:02:35 GMT  
		Size: 15.8 KB (15764 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:37c50902028a22ddc28bc5ca0a69e50b32a91313525fc7f4231b5986544de4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **290.0 MB (290032792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940a0e6dc4b863f3978f84d3552ca76e2db19a1b1dc41f1237800287b264ebd8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 22:02:03 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:03 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:03 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491dd0e42a853396ddf5851ef172fa4ead53624fbe5cb7b2702a4a6d09fb4121`  
		Last Modified: Mon, 28 Dec 2026 22:03:07 GMT  
		Size: 259.7 MB (259748501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:d4ccd0ae8bc3b0af7f0f133f5d8cbf14034744114b95611bbe21c1885483c69b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4321999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31101180d3d5bfe712a7829ff648150657281e129aa4e1b3f84f99689222c08c`

```dockerfile
```

-	Layers:
	-	`sha256:c761bb1f960a0d7f967d63685dc2a66a6723c4ebf8d2a09cd4c6c2d40b198413`  
		Last Modified: Mon, 28 Dec 2026 22:03:03 GMT  
		Size: 4.3 MB (4306195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:770592a4c6b77b58dde3712c8f860398d94bd39ba1d598db4ad1fed5e213e3ec`  
		Last Modified: Mon, 28 Dec 2026 22:03:02 GMT  
		Size: 15.8 KB (15804 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; 386

```console
$ docker pull rust@sha256:e254a63dc564109d415d08cb7a4ee1988ed526255e8df3b1a4680b55d3caf68f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.6 MB (352634488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2be2bd5e19affd32462008f68866a911b7984bdda2cfdeedb5a97e18096a17d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 21:59:40 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:40 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:40 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcc61e5481c7b8b6cc0ad0158a29eab2a323c2a6f88d578a5971aefd64f3859d`  
		Last Modified: Mon, 28 Dec 2026 22:00:49 GMT  
		Size: 321.2 MB (321189423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:7626b4e1a6290b4c1a41a283939c5bb372c4bfb7ffeedcc57e06a52aa3889001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4202050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80787d0055d676a35ce0f6d74e9177a223bb3a9cece9e36c12e5f64e1180b1a1`

```dockerfile
```

-	Layers:
	-	`sha256:d94e4092ede1f964855bab64b10304363a280995c8b7be088ddbad043877cd8f`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 4.2 MB (4186451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39f4780677c5db2ee021f4935daf8a432407e24552513e9cc7bf4c417d136ab5`  
		Last Modified: Mon, 28 Dec 2026 22:00:41 GMT  
		Size: 15.6 KB (15599 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; ppc64le

```console
$ docker pull rust@sha256:1545db7b98f5b9ac781d20a293c74f27b550aaa0c2d32607b65775c838f440e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.6 MB (400646397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940d22cdf3ad8469a01cb2e7961d51826b300db13a9b8f214b36953d55a7791f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 09:46:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 09:46:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 09:46:36 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84cd08c623d352b7d2e3ae35c0e13d22a24030c31b71e1f8319e91445f5a300`  
		Last Modified: Sat, 19 Dec 2026 09:49:18 GMT  
		Size: 366.9 MB (366908058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:13e6103160c6073c525689ecad880ea3bca52a936723c8db00bb66a6d12d2a10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4225651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f2c1d5ac8ba65b8521ea7ad87937a0f1ec98724f309801aef43bf3ace7e8422`

```dockerfile
```

-	Layers:
	-	`sha256:593b5d1e03a987a70631ca88ec1677be3ed5e7234dafaedae0e29af627986144`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 4.2 MB (4209931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb2e8784b6ca7216b59db616e0e6336c1037ba00fe8c9bb2422f33b99ae7c716`  
		Last Modified: Sat, 19 Dec 2026 09:49:11 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; riscv64

```console
$ docker pull rust@sha256:adda523c99f0634335cd0c1346096084ae3048db640da3c9a7f297456c23a81d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.2 MB (397235193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71829cae1c541497b51145e414b0bc10b4c0e27ecef613a8793883b86c49d8c4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Thu, 24 Dec 2026 02:09:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 24 Dec 2026 02:09:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 24 Dec 2026 02:09:30 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b36044b54ba8c4e46395e07c6345478d20f24b99bcfb7738c92c9201b22821fc`  
		Last Modified: Thu, 24 Dec 2026 02:28:13 GMT  
		Size: 368.8 MB (368814105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:9ddfe3cd5b5f6ff3f2ee989e0391272168cf7379776d18fe18b7dc650d01ce74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4304050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a4394877dd70261f20a328bf03946c2901f8c78819d81ab6e14b23aba1b4ee6`

```dockerfile
```

-	Layers:
	-	`sha256:68b95a087cbd40c8ac91210bf71e09375a7c8deb0ca75fb8c9a46742f69e88a7`  
		Last Modified: Thu, 24 Dec 2026 02:27:19 GMT  
		Size: 4.3 MB (4288330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:664a8fe6743fce7ca0d29353618f1f067a68549f1127c044c6cafe8cbf028508`  
		Last Modified: Thu, 24 Dec 2026 02:27:18 GMT  
		Size: 15.7 KB (15720 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:slim-trixie` - linux; s390x

```console
$ docker pull rust@sha256:9fe45bfe4e6d4ede963ca5d523c9ec4e0750f06f06dd0a38315be4e505a6764b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.7 MB (383669696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ce839c5ebb169373aad31e6c5b5f5e8790576e9dbc95e3fd0ce98871e95b7f9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:11:08 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 04:11:08 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 04:11:08 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7040750eca780a53af7d4178566690f737b6ac6932c35c9170f42d4b281b053c`  
		Last Modified: Sat, 19 Dec 2026 04:12:55 GMT  
		Size: 353.7 MB (353675461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:slim-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:f0058ec7280937eb4729169a5652f368b7b7259ff504922b453361950f77674a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4041875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:255a2d7164450cea5d2657cc7d8fcfd597c2f448f8bc38bb3d1f4a61c09a003e`

```dockerfile
```

-	Layers:
	-	`sha256:752e5c0ec3c20f6f9801a85f2aeed3506acb55b404249481deab87b563f8e66c`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 4.0 MB (4026223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bfedbe1ae71cc8433956a30e503d7dfc807ae15d582075f512bf4e74c208b74`  
		Last Modified: Sat, 19 Dec 2026 04:12:49 GMT  
		Size: 15.7 KB (15652 bytes)  
		MIME: application/vnd.in-toto+json

## `rust:trixie`

```console
$ docker pull rust@sha256:6590ddf2e9f6a8a3a6e7d5af0f51f8c2634760e14a744ecbde8ab8023ad5fc0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `rust:trixie` - linux; amd64

```console
$ docker pull rust@sha256:8bece81029a52ffc1e021b36a8488a00df85aed23332054ac1040d83d6f23e16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.8 MB (604772618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11971d4a005f8d9b9a2a8fe3174dad7bdba942967f39c201e58f41ee5a7d7f8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:38:10 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 05:38:10 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 05:38:10 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1f6b78086fc3a0080de98def43aec85e44468b25730b2fd3394925678353fec`  
		Last Modified: Sat, 19 Dec 2026 04:16:26 GMT  
		Size: 237.5 MB (237546633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8b1c41ce07223f045d36adddce68aa36efb7077dd8f7592c79a5771c1bba08`  
		Last Modified: Sat, 19 Dec 2026 05:39:10 GMT  
		Size: 224.1 MB (224089805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:c432c2322eb43a9ee69b04af3a3d8b4d1189d7a3064c25e1daae236ed16fcafa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17518635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec1c9d3e754bad69e47b445f94e2ea67d37f4d8626116239f2e8df69cd6ca80b`

```dockerfile
```

-	Layers:
	-	`sha256:2ece956b33792a64b19638dcb96218bd85d603490262929ec6720d0856e8163b`  
		Last Modified: Sat, 19 Dec 2026 05:39:06 GMT  
		Size: 17.5 MB (17503220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8135681c042150a0f6a8b1ab240b2b1125b180cb7723bee035ca089e8247c4d6`  
		Last Modified: Sat, 19 Dec 2026 05:39:05 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; arm variant v7

```console
$ docker pull rust@sha256:0f9cab6ddf23b4d257e399eed86492b62b2de2ac23c4ac98844d2c50d0f9e3c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **590.4 MB (590374751 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0327a034d17a1579b5a8441d3f1d6d104e0fca1eae5d4842d4bd93793cf864`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:15 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:01:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:01:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:01:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40cb3cf28408eeb4ace9ce1a990be3dec17765298517633f683335a371550f8a`  
		Last Modified: Sat, 19 Dec 2026 05:15:52 GMT  
		Size: 194.6 MB (194605373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf70d45f0c4f7aa16c806dcaf14184cf07b7d9296f1ecd9f8af1f4c03ece34f`  
		Last Modified: Mon, 28 Dec 2026 22:02:43 GMT  
		Size: 263.3 MB (263263230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e8e0ddacd3077f8d8f2edb5b2459a57dcffe04807b76010b937db512c71812d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17275469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67830c7a5d1570a7783994fe31859a869c6b8d2139551c426deae2c7bab7bc80`

```dockerfile
```

-	Layers:
	-	`sha256:0c04169486cc3a6033a1b0b6cbee3b155def67a4b5175df4f26bb6493ad12a90`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 17.3 MB (17259942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4efdf28c4c606508addbf21d0ac4e64851ff644f19e94f7bb642e868a919112c`  
		Last Modified: Mon, 28 Dec 2026 22:02:38 GMT  
		Size: 15.5 KB (15527 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:2224790c676c9ad5e925e4c6af708255245cc7d102c00ed2d7796d94ab95dfe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **560.3 MB (560309263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d34330c818f01afe6a0158b91e1134f9fad2538078ba0a53f104249949c4235`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 22:02:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:01 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b735d3a54ecd38e52f2177bcedc52102dafa6de9d00e8a4e6cc2dabf58db5302`  
		Last Modified: Sat, 19 Dec 2026 04:18:27 GMT  
		Size: 227.5 MB (227513768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da811997c4b4fb83418fd3fede87e7cc30dbb54673136838eaa03f3981d43524`  
		Last Modified: Mon, 28 Dec 2026 22:03:09 GMT  
		Size: 190.1 MB (190071643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:e083c3deceee11844fb3ce711415d75f3ec2c4a62acc19c3c02c5dba26923fed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.6 MB (17600139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473dd3c68581b71bb61ad360e66268d2804ece7d204b01c89f426cbad34ea9e0`

```dockerfile
```

-	Layers:
	-	`sha256:bafd2f5d8bf5899ea90121ce98858cbdf36529ae05ac8b2e99bb5f8e8a0fd837`  
		Last Modified: Mon, 28 Dec 2026 22:03:06 GMT  
		Size: 17.6 MB (17584572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4c1eddd48eafb67e992fcc4b3d013593d90463aea96add463480ceed9ad27f0`  
		Last Modified: Mon, 28 Dec 2026 22:03:05 GMT  
		Size: 15.6 KB (15567 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; 386

```console
$ docker pull rust@sha256:2465d21a467823c8b8e90121dbba0c5c5aaac4ac281b13f8ef8fcf12302e9396
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.3 MB (638264252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1691b2625c8eafe9fabc8066bb703d050cfe44419398ac8c94209c58906788d1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:47 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 28 Dec 2026 21:59:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 21:59:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 21:59:36 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b49c8ccf41f8da5c1bf709aa30f7ee2d34adf3d27aa27a9612a30abf9f993b4`  
		Last Modified: Sat, 19 Dec 2026 04:16:34 GMT  
		Size: 241.7 MB (241664150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b59114a77d76db7a245d60b42312a79c37b503e77eac9d4fe0b20ccebd8ddc50`  
		Last Modified: Mon, 28 Dec 2026 22:00:50 GMT  
		Size: 248.7 MB (248697782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:53742c5d85af469fea4066d6096f7176d1d0a7a4f9eb7cd9bd90b31ca0d53cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17482959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:002521be9dc3cee8ac93d07e6a6a8a5975a4731f496771c9656b4499169c855d`

```dockerfile
```

-	Layers:
	-	`sha256:d3b7722fd5360f62e8bf267464e4c4fe342c39223654889058c6e977354aafab`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 17.5 MB (17467596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d182723b091d22c549d0b845cb5b3b56b8458b2976a40ece790bd30370e4c04a`  
		Last Modified: Mon, 28 Dec 2026 22:00:45 GMT  
		Size: 15.4 KB (15363 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; ppc64le

```console
$ docker pull rust@sha256:3433f5340e3e6d3a33094af95a28e415056d3ac6f5dcfd17dd3676d6cec485c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.3 MB (686292775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f9146e9a570c8749dc57589922f9828531499875c68300dcb5fdcdbda31db28`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:48:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 11:50:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 14:52:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 20:50:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 20:50:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 20:50:45 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b91f841e0071f4f2ef762056db3b592084cc72120e0fa489e432107ac0cf38a`  
		Last Modified: Sat, 19 Dec 2026 04:48:53 GMT  
		Size: 27.0 MB (27004931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d91be04e76ff55d2063a4e5af59fcb157a6458da30c59cb1faaca8395841c3`  
		Last Modified: Sat, 19 Dec 2026 11:50:46 GMT  
		Size: 73.3 MB (73299722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568dde57ac282a29f8a8331a8f0c81bf2188a41589529d946eced1c86ec1b925`  
		Last Modified: Sat, 19 Dec 2026 14:54:15 GMT  
		Size: 232.6 MB (232629364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21fe3885706df54180fb5ea6566b972ad2d99f66c832ef7a5f9d114ee923c5d`  
		Last Modified: Sat, 19 Dec 2026 20:53:32 GMT  
		Size: 300.0 MB (300045759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:f7f0681f215bc68a5bb74d6598862347210d0c1352a6b058992db1545d181486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17501068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a69c61205c12a40b328a1b340c762c3764f1ce306832b2a781fd8b75c467b2d1`

```dockerfile
```

-	Layers:
	-	`sha256:b27b115b60ed65ce2874746bb84149cd58cd64f38b736212b5a4dadb50146259`  
		Last Modified: Sat, 19 Dec 2026 20:53:26 GMT  
		Size: 17.5 MB (17485585 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41aff8455e05e0f2fd825bd21fc23e4a0e8edf6998dc08aa93a3a6d3c4d37a69`  
		Last Modified: Sat, 19 Dec 2026 20:53:25 GMT  
		Size: 15.5 KB (15483 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; riscv64

```console
$ docker pull rust@sha256:755188d06ccc67d863795bbd7bedac1fcacda15faca19e6c04673f7b104dc573
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **744.0 MB (744019798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:980a753bc66316decec788c9dc99efdd00657506839f499384b5af18460cdf9a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 05 Dec 2026 12:50:38 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Mon, 07 Dec 2026 01:46:05 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 07 Dec 2026 01:46:05 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 07 Dec 2026 01:46:05 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='b1c8cb14e30889e7e2999e6b69e62d9e9b9ffc0f4df8180564d306d9680e6c55';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='3d5771c716551ee55368be40e02859705f06d725b31df07c15e3593be2d2a5de';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='9f608c142e0e38a78957d0661ba1dfaf0b6fb37184cfaa4b9a0aa57af6184282';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='ef58377096e940ed8ba0d7f8841e6d125922d9d218e04897a05b7f667cf6f5c5';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='d5b321db031525fbee38b736846f07a16df22b354a1964bbb79ff83495dbc0c9';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='df1762614062280a326ac988019ed1f8ceebeafa5fac95164a7201ff10e31d4b';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='e4a960952692ac3dfb5fa4f74e593517241b83e43a93fbdcf2213c811748f1ae';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a06765c47d4d26fd16ceaf411616502f5d47dc796b2c1b42f6cf0bdc0d9c49d`  
		Last Modified: Sat, 05 Dec 2026 13:07:28 GMT  
		Size: 329.5 MB (329524077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315cbb0db705f0f56f341dd61638ebacf7722ab7067df46131b117b5cd80d819`  
		Last Modified: Mon, 07 Dec 2026 02:01:09 GMT  
		Size: 274.9 MB (274907910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:32e926c4a870b114b350bb5231e679e290396eb5fb91e46884dadba94ae770e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17278145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fb3a9d0e1c13968ac43e09951b25defc1bbfa65947d610063d59e841f9bf382`

```dockerfile
```

-	Layers:
	-	`sha256:2e344ecc02dbaa39bddcde7ef2508ddadc3f08c16a14b2c617582d9230cd8ef6`  
		Last Modified: Mon, 07 Dec 2026 02:00:30 GMT  
		Size: 17.3 MB (17262668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b867e6d3a3421d7d180ee4c86586734e19eb2dfd16ea105c3f71706548f8de`  
		Last Modified: Mon, 07 Dec 2026 02:00:26 GMT  
		Size: 15.5 KB (15477 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:trixie` - linux; s390x

```console
$ docker pull rust@sha256:55e0d26a76e25797151304014e6cd174f4be569bb1b77032ecbddcb0af7c56b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.5 MB (654477324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64731ea8101de7f0de1a5b0e2d94ffed8675c93fc709f32a10212834bdfc9df7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:24:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:11:41 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:50:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 06:50:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 06:50:28 GMT
RUN set -eux;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         's390x')             rustArch='s390x-unknown-linux-gnu';             rustupSha256='83f31340b5beb1ad56fd256b0137f5342e50ca093fb41f2eddd4c90d46b72f6e';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-gnu';             rustupSha256='a9a62c079b69cfe52bbd7cf24f0632235bdf05ea9137f4e50b475c453be85be2';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d3c226d70393b27f6645bcd4415cb8fb0112c6bf87e83f479d5366bf866df94`  
		Last Modified: Sat, 19 Dec 2026 03:22:15 GMT  
		Size: 26.8 MB (26789314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afa7adef7061ab378d244e9882b0333faebc203ef41594bf8a008770c37d7fa0`  
		Last Modified: Sat, 19 Dec 2026 04:24:38 GMT  
		Size: 68.9 MB (68864385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec48c6f751f7c563e2004e6ff4b3b8fcf79fe43cb3bc7b2bc8c3dfdccea4f5a9`  
		Last Modified: Sat, 19 Dec 2026 05:12:32 GMT  
		Size: 207.9 MB (207948056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57cb56826a4e87db48ab806f2c0871d33449791fc51787b7ab3d5c0f4f541bfc`  
		Last Modified: Sat, 19 Dec 2026 06:52:00 GMT  
		Size: 301.3 MB (301303863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:trixie` - unknown; unknown

```console
$ docker pull rust@sha256:6ac5e1526aa949e3cd10f8760577d2f342acb4f5e3c6ef20f4ea97b691fea484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17286445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a03cb35d4f11417bf44e1a5ce66765a3e8291915be911f9c6b9d9f1b8b882b`

```dockerfile
```

-	Layers:
	-	`sha256:7a17a122a3e41b5536c92541002f9ded29ca777502a52d0fbcf0e81bd1d86bec`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 17.3 MB (17271030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af02d5795e989c56562ef5020a03df616f832108a4d620fa2a98d3e0a684e5e5`  
		Last Modified: Sat, 19 Dec 2026 06:51:55 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json
