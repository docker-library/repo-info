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
