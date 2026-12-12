## `rust:1-alpine`

```console
$ docker pull rust@sha256:32a83df904469aab3f407865ed2339ca88d1b86933d5f467c53c0624d9a965d8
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
$ docker pull rust@sha256:f591aca0861d3f65e216266d3fbc12a79985c6dce9f07c36ce18fe6f32eb8bfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354169468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62f044c0d15b330bb408e85dab9238a50a58425b2887fe5fe69e5b442015dbdf`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 00:11:21 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 12 Dec 2026 00:11:21 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sat, 12 Dec 2026 00:11:21 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 12 Dec 2026 00:11:39 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16785adfabb12f4102666645dce15576ac27efd886442e15b87725b98ef0a43b`  
		Last Modified: Sat, 12 Dec 2026 00:12:18 GMT  
		Size: 75.0 MB (75043696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71c863d9990e854e02448629d00b72a8a45c59ff8d91517e1d59534faf0eebd8`  
		Last Modified: Sat, 12 Dec 2026 00:12:22 GMT  
		Size: 275.3 MB (275255688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:572f6685135db1e8e3226ce78592650b0bc8e67372fe7cd6a67bcb8430c59042
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1002723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14e30192d6e394cb8a94ed7f14a21bc43d24ba2859a5431605cbeb2816ff5373`

```dockerfile
```

-	Layers:
	-	`sha256:a5c8a0ed11b96b9e1bc67115ea18742eb8a53fb26a7ae39cef096d71d98dcebc`  
		Last Modified: Sat, 12 Dec 2026 00:12:14 GMT  
		Size: 988.7 KB (988730 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a59c367b280957585ca3cda0290f7fa148997d61c0d85a9e48e949f689ef1d98`  
		Last Modified: Sat, 12 Dec 2026 00:12:14 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:a0112df77ceac6c8b3d3d9717aa1cd7da88ff8c6ca26a2eec979fe208bf10cfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352814939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46598786b8d25cc525a1b0c5cd1152d6fbbabf5290046277025ffcfcb621bd98`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 00:12:21 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 12 Dec 2026 00:12:21 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sat, 12 Dec 2026 00:12:21 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 12 Dec 2026 00:12:36 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:725e87947148182989cd66326602b16bdd91de014d1df9911e7ba9061a34b015`  
		Last Modified: Sat, 12 Dec 2026 00:13:12 GMT  
		Size: 66.5 MB (66480497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18dbc5159add0d43532e9ddc1392a3b27743aa121eb4a288eb5e2fc9d8aa5aa8`  
		Last Modified: Sat, 12 Dec 2026 00:13:18 GMT  
		Size: 282.1 MB (282129122 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:de751750a4ed09596f7faf9f558555b33df74a8f3a40782ce2e5ff09dcb7605e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1061841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf50a5c2cb1e92ad82bdaceaa96b8bfcd81054a92161987e2e7e38deeaddfdd4`

```dockerfile
```

-	Layers:
	-	`sha256:301f1e310d9932a52f1480ecd5df93ceca41b01947248f41cd7a980ff523583b`  
		Last Modified: Sat, 12 Dec 2026 00:13:09 GMT  
		Size: 1.0 MB (1047681 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8720c536ea4716e8950691edb424879ce3eae98db6f4d658bd159eaa0a26f861`  
		Last Modified: Sat, 12 Dec 2026 00:13:09 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; ppc64le

```console
$ docker pull rust@sha256:6b9bec901cc6e97ed2c0814b18090e8a495357f5e150288f7b6245a167692a71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.4 MB (369406655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ae1f37042998ffb76e343fc588a762d639de6451a54d381f9e4e5c2f564f856`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:38:47 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:38:47 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:38:47 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:39:08 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d041a5db55ecdad7d05bb1e148ce290abf220583a96d9918b90db76cd23687a`  
		Last Modified: Mon, 30 Nov 2026 21:40:25 GMT  
		Size: 66.4 MB (66365524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b7e0036dbbdfd8f1af20339562cddff4300eef83ab6d6876f2215b842bbb15`  
		Last Modified: Mon, 30 Nov 2026 21:40:29 GMT  
		Size: 299.2 MB (299219211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:e40d5b8ffff313c4f2844386663d40dcfb0aa27becccbf1a74117881361fc060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **996.2 KB (996166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa0a5ab1da7f2b0f64b1bad1ba4af48b349facbb6b454300d8aa8d58c1d6d2c8`

```dockerfile
```

-	Layers:
	-	`sha256:0ec1c5d048e0be69595d35c91767fcebbe0971b735e37c0dd289fd01c40d4b5a`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 982.1 KB (982105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caeceb7edb7fd0db0ce6fc534e3eca969e955e9d03c81505efd3029ac5ce4918`  
		Last Modified: Mon, 30 Nov 2026 21:40:21 GMT  
		Size: 14.1 KB (14061 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; riscv64

```console
$ docker pull rust@sha256:eb4f97c453ce5efa5221a40316374284e43eb80cab122e59dd69ca880276450b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.1 MB (361124910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14c55df734fca0a7fa96e4d0073115a3fdacaed74e5b0ce59880423bec0b6035`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 01:31:57 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Tue, 01 Dec 2026 01:31:57 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Tue, 01 Dec 2026 01:31:57 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Tue, 01 Dec 2026 01:33:01 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3aa0f704cca7455fbc6e162e80bdfd809a8946fe5b84b87752edc039a0bb90c0`  
		Last Modified: Tue, 01 Dec 2026 01:41:36 GMT  
		Size: 82.7 MB (82708300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e85779e1b718310aeda9f51ac02080a9c7d9568f4de6397c58fb8d779728a2b9`  
		Last Modified: Tue, 01 Dec 2026 01:42:03 GMT  
		Size: 274.8 MB (274836000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:28f0b6f228749255e1820ef4f58b59495cb650425ab55e605c6fa4eaeaa20848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1050387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fff057ada9669fdbbce3c8fc354eab87c5e9ac2159290f97f68012c3617aee45`

```dockerfile
```

-	Layers:
	-	`sha256:d8d557015557f106c1cf21939ce02b97a92faa8c24692c1471dbe58abda3222b`  
		Last Modified: Tue, 01 Dec 2026 01:41:12 GMT  
		Size: 1.0 MB (1036326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:73b3a2559dace312de497f7376572a0287abddc35004c19400047d4d3de58e21`  
		Last Modified: Tue, 01 Dec 2026 01:41:12 GMT  
		Size: 14.1 KB (14061 bytes)  
		MIME: application/vnd.in-toto+json
