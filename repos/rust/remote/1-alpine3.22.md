## `rust:1-alpine3.22`

```console
$ docker pull rust@sha256:fd2b4219bbb098120c1d8f20d68be7c36f4b46838076c85fe2ff769675338b1e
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
$ docker pull rust@sha256:38b3d9db8a7e7cf36df99b88f485da4e4198e2195842d626673c2f2d768eb90f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.1 MB (344057483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f73288c753442a594cd25cb3d857c28e3a209b3d84d5ff2a049605c6f1a0179`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 20:18:07 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 20:18:07 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 20:18:07 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 20:18:24 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33dfbe7c0b056ed181a3c71689f5806e929ec0740d8d058b9d661c5efa15c72c`  
		Last Modified: Mon, 30 Nov 2026 20:19:01 GMT  
		Size: 65.0 MB (65007465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79842fc5d5d7194c9998000d8401730f429320ecba58736a16f0fde0ab177737`  
		Last Modified: Mon, 30 Nov 2026 20:19:04 GMT  
		Size: 275.3 MB (275255643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:bd9a77d256ee1a507ab0cae6fd9bcecafaa534af9bce145d760f0898be892ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **955.6 KB (955575 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cb7e3b1a3a46e708c9238a30585a5039e5ed1a7e4dd48863aae9d9deb9d70a0`

```dockerfile
```

-	Layers:
	-	`sha256:d21798163a674592e9bd11093127ce0af0368d0918453cf65309c1de2011aa8b`  
		Last Modified: Mon, 30 Nov 2026 20:18:58 GMT  
		Size: 942.8 KB (942792 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca3ce73c9da3ad1ed06908aa80416dc481785f9f6f1e977e902e338841bdf61e`  
		Last Modified: Mon, 30 Nov 2026 20:18:58 GMT  
		Size: 12.8 KB (12783 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:5336a4dfb4f31d5e1c882ec494bff2949e7fa9938e7cf87c1d528132e18721ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **347.9 MB (347938834 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d978e8c1d85211d48fdc12b6aed9d25cef758710bdaec25b9f683294e918406`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:08:27 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:08:27 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:08:27 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:08:41 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39eb6cc18d08c342e21a300f59f4694f231c8e0cc7b1addcd39f7b8b17584487`  
		Last Modified: Mon, 30 Nov 2026 21:09:19 GMT  
		Size: 61.7 MB (61682361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5c55b5e0dda88ea679db0323ea9634910011d498588a491eec5dbc9d6c885b2`  
		Last Modified: Mon, 30 Nov 2026 21:09:22 GMT  
		Size: 282.1 MB (282129088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:12db8ef495587d5a5d73ea2fb09e88ec2e842d36a658fda44099aaabb5204bda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1035018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:891456e61017edfc2c184370613c5ca324f2dfe8a2f6ddcaeb4b82153cda9f65`

```dockerfile
```

-	Layers:
	-	`sha256:68ecc031e2242b85b6b10ec62f60300601fec90dc745e098e2545544439f2da0`  
		Last Modified: Mon, 30 Nov 2026 21:09:15 GMT  
		Size: 1.0 MB (1022116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0933fa7d2656b8013b7a7843a83480fd89b3fa152a9b29749f3c301e717873ca`  
		Last Modified: Mon, 30 Nov 2026 21:09:15 GMT  
		Size: 12.9 KB (12902 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; ppc64le

```console
$ docker pull rust@sha256:1ed59d58be9a0167580a9b6e687d07659d2faea919b5a6bd230b84a018435f79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.4 MB (364431693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd1816890135ebfaeab5d6898c96a75381c5a3f3b8ee2bff4a5501492b329e4c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:11 GMT
ADD alpine-minirootfs-3.22.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:11 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:36:43 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:36:43 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:36:43 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:37:04 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4be1a473c77a45524d8389eeb78602a090c801a1ec4c4187ac5060cd906c4712`  
		Last Modified: Thu, 05 Nov 2026 20:44:20 GMT  
		Size: 3.7 MB (3725514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c5bf316b7495d4dd5d54ed18eb040d1bf646fe308268a954c80bfd1c2f00fa`  
		Last Modified: Mon, 30 Nov 2026 21:38:25 GMT  
		Size: 61.5 MB (61486950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51ae7c3d083b47bb1597b7880c25f8fe77a2ea8bf0b07eaa933cce7d1aea87cf`  
		Last Modified: Mon, 30 Nov 2026 21:38:29 GMT  
		Size: 299.2 MB (299219229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:b794f58fbf54ae968585f445e1db55dfca4fc512823a5b541428983efe42fcc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **969.5 KB (969470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:666cf9bb86ef15c7069bab81656805f3904c228a53cc055e9c7bf11e96313f94`

```dockerfile
```

-	Layers:
	-	`sha256:2c93fe181b84ecb1be352241130a85f568511ebd306898fe11b20bd333b11ce2`  
		Last Modified: Mon, 30 Nov 2026 21:38:22 GMT  
		Size: 956.6 KB (956641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5527f6a0c962a7060cf6d3e6a95046fbd6d65634da0ed4d10f1e8e7502e08236`  
		Last Modified: Mon, 30 Nov 2026 21:38:22 GMT  
		Size: 12.8 KB (12829 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; riscv64

```console
$ docker pull rust@sha256:f22f0b0aec7395069cc586caaf850cb917469a328aca38e1a03d7869feb1e9db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.9 MB (352867378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08460635b4ae45237ef2d35974c9b21e90f34212b0f4619e55b71c1b43ec5535`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Tue, 17 Nov 2026 19:46:06 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Tue, 17 Nov 2026 19:46:06 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Tue, 17 Nov 2026 19:46:06 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.0
# Tue, 17 Nov 2026 19:47:10 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f009c4b80944a08a988b1b76228a55c9ebf9f2e6067f8af1f424b0ac8ccfca0`  
		Last Modified: Tue, 17 Nov 2026 19:55:22 GMT  
		Size: 74.4 MB (74418139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8d7a2a7513ddb93794502793ee0414956e0bd05d367b395c9b9e2dea5f3efc`  
		Last Modified: Tue, 17 Nov 2026 19:55:52 GMT  
		Size: 274.9 MB (274936313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:795ae66c47996681333ebd56ecc3d852388d3d7c6399f1e20f9f1dc1feaec5c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1022499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51fcf0bb44f4c2cd280b3367cf335515b762d41369c3ededadc62a264cc08faa`

```dockerfile
```

-	Layers:
	-	`sha256:11c738593aefe2708e797dcbb6d60244550d3640aacbdc68df94cacd500ac747`  
		Last Modified: Tue, 17 Nov 2026 19:54:59 GMT  
		Size: 1.0 MB (1009670 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0110a9ea823517ae34e9094f7e1f2f3a0f1bc5e1e557834465cd64b331e889b`  
		Last Modified: Tue, 17 Nov 2026 19:54:59 GMT  
		Size: 12.8 KB (12829 bytes)  
		MIME: application/vnd.in-toto+json
