## `rust:1-alpine3.24`

```console
$ docker pull rust@sha256:18f976945a72e7862f00f6aa3b3c96e4abb0db4316dbb098498b0eb1b936c915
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
$ docker pull rust@sha256:1516edc7c08f794dd10cb88f2d23e07d1b95867cd381c1c2178030918166d391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354154681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c59f9db148d38e1667a4ed97abd5d75b8805a80381376f2fdbdb4cc70f55313`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 20:18:42 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 20:18:42 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 20:18:42 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 20:19:00 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad7be04434a3fec2c23ce9fd2491a48ca13707c271a97bebc65a011b35e4434d`  
		Last Modified: Mon, 30 Nov 2026 20:19:37 GMT  
		Size: 75.0 MB (75045298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dac5983298bd2880edc357ae0e847f5171cb0d57c32b8bf9aa07630705a038b`  
		Last Modified: Mon, 30 Nov 2026 20:19:41 GMT  
		Size: 275.3 MB (275255710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:19f3abcc70e09bcc082ec79c2419ab8055272a1e0d316eaa52ff6e3ff1e900b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1002550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e552d239094c43cd1a826d1da3e381f0161f990b8543e31043aa8935f1cf56f`

```dockerfile
```

-	Layers:
	-	`sha256:c1c049f8aa60c3094f55eb09b1288f5600fc17e31cd79cef402eae2d2291bc29`  
		Last Modified: Mon, 30 Nov 2026 20:19:34 GMT  
		Size: 988.6 KB (988560 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb23069eac633d17a9c90657830d7dd595250b0a89c1b29d622fea958ac52f55`  
		Last Modified: Mon, 30 Nov 2026 20:19:34 GMT  
		Size: 14.0 KB (13990 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:6744499a0202f09dc9373fc2c69126aef33d6bd331988ff11acb7011d91b8198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352797434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfbee92a43538566918d5a7340a022893a52411a59a2a2e58edfba6ff6d57bcc`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:08:37 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:08:37 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:08:37 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:08:52 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d8e2fecf3ceb29f0c074161997d7886df4f7cf158db5048ab6edf8cde021134`  
		Last Modified: Mon, 30 Nov 2026 21:09:30 GMT  
		Size: 66.5 MB (66477734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b43009e968a11152e0d43707652d49dd74667a17471124a73d7d2d2d5f2a53c`  
		Last Modified: Mon, 30 Nov 2026 21:09:34 GMT  
		Size: 282.1 MB (282129105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:2ec34bf2abeb86be304a04a3b0278faae953c0b6144aab72c0540606c2d6675a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1061669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5820684270d2e241da07f4dde9447a164763f04c2fccb4386f89e9dd31d89ffb`

```dockerfile
```

-	Layers:
	-	`sha256:e2f8dc72fe46ebd16e13c88c032f6411d24d1bb30a1fc139f5baa3d78eecd784`  
		Last Modified: Mon, 30 Nov 2026 21:09:26 GMT  
		Size: 1.0 MB (1047511 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b24fbd4a63bd98b827479fbe174dd2f6ec0d1a4e311c34197dd0a1de06abb69d`  
		Last Modified: Mon, 30 Nov 2026 21:09:26 GMT  
		Size: 14.2 KB (14158 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; ppc64le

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

### `rust:1-alpine3.24` - unknown; unknown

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

### `rust:1-alpine3.24` - linux; riscv64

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

### `rust:1-alpine3.24` - unknown; unknown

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
