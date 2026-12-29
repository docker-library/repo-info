## `rust:1-trixie`

```console
$ docker pull rust@sha256:6b610a3d7898d4531aee71ec90b7ac072f128c323e5719af8ff8a97fd1fbe663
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
$ docker pull rust@sha256:abe11595426b8dab9c19607bab211e597f898c29148de8fd81921b05f866cc9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.9 MB (604936329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6845246fcd9e46208d410c53b33e8fcd0fe5081a6b9b978aaf953842232a957`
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
# Mon, 28 Dec 2026 22:07:52 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:07:52 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:07:52 GMT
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
	-	`sha256:b90893af45161abcedf97a1079f7dc7f40a355dd6e09b66c9017a75c440a0040`  
		Last Modified: Mon, 28 Dec 2026 22:09:03 GMT  
		Size: 224.3 MB (224253516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:9c0ce7ed13a8668b87a9be3048525582fceba9a054ab7d5bdf1423ab3add9e00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17518635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6e35d24101020f614649e4892d59ed12df0b6f519ae9b0df0a08ba891434ee6`

```dockerfile
```

-	Layers:
	-	`sha256:2651d5882a987236e3ba85466c241cd846395b831f15c8d8d4ab8e1669208b1b`  
		Last Modified: Mon, 28 Dec 2026 22:08:59 GMT  
		Size: 17.5 MB (17503220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb37a55315f52cd644d4774ae26e880288150225f557ca9fdc306488d91c5d15`  
		Last Modified: Mon, 28 Dec 2026 22:08:59 GMT  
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
$ docker pull rust@sha256:bc849ef21af89849f69d8255a41f3661b51d79b9010cc3b4771df03aa2140589
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **686.1 MB (686117320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46807ae4f0f816431fdb62d0c8fa187640ea84237147953c916b5404f3461f64`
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
# Mon, 28 Dec 2026 22:30:55 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:30:55 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:30:55 GMT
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
	-	`sha256:1a5a602d0a5647e36a1c42b4cfbb9597d222e2f35452c861b18c3b109e9cb3e2`  
		Last Modified: Mon, 28 Dec 2026 22:34:10 GMT  
		Size: 299.9 MB (299870304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:bdff2bfaae342c62c60b034c498d3b6dee2018c8a3671510e1a53dc5cd8b7430
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.5 MB (17501068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:892a05bb2d7c3d9aa7f31ec327a15b272b4216c02245a1a5b0b9978b1ba938eb`

```dockerfile
```

-	Layers:
	-	`sha256:46975c9bbafe482b966ae0246734a77a43fda757dff19d0a098a0bdb2dbe2af8`  
		Last Modified: Mon, 28 Dec 2026 22:34:04 GMT  
		Size: 17.5 MB (17485585 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e32e2c9d1af548e2fed333f35748c178bdaef9361520dc8803c939b89dd36de`  
		Last Modified: Mon, 28 Dec 2026 22:34:03 GMT  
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
$ docker pull rust@sha256:c63d520db06bf52070c8c4842c941d17afb44e83446d7446263fb9ac1ba8432b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.2 MB (654226527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11efed26b8aa46e2c485f15146d8a49fe5acccbf43e9db2a571e0d4ef50cc9bd`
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
# Mon, 28 Dec 2026 22:04:57 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:04:57 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:04:57 GMT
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
	-	`sha256:6f9badf0e2ed9bfaecfe44f2c09dd43290e708ed55f62b6634317df718a84f27`  
		Last Modified: Mon, 28 Dec 2026 22:06:33 GMT  
		Size: 301.1 MB (301053066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-trixie` - unknown; unknown

```console
$ docker pull rust@sha256:53fe071e2f414e54469b617fba5ce2e46c6e04af1e6529a5da426b35bfef8500
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17286445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb2c215d048658b087949bf21c495a09cea9b62b87587964a193eecac854962a`

```dockerfile
```

-	Layers:
	-	`sha256:7741b26af0cc298dcd5ca075957915f6bdeeecb0ac6f876a1306ff643871f624`  
		Last Modified: Mon, 28 Dec 2026 22:06:28 GMT  
		Size: 17.3 MB (17271030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b2f6b3ec38e4b424561950886f938072621a4bbd6b2f306e250d026437765cd`  
		Last Modified: Mon, 28 Dec 2026 22:06:28 GMT  
		Size: 15.4 KB (15415 bytes)  
		MIME: application/vnd.in-toto+json
