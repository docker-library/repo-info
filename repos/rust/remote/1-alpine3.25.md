## `rust:1-alpine3.25`

```console
$ docker pull rust@sha256:b8769b1979dc43609b76fbdedeef1cf9eab05958d18dea18cf8a73e6f50a4ba8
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
$ docker pull rust@sha256:a18f4167afcc49bd251ac717ae8508ec52fd442a7d9947fc0a33718d4cf4ce18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354173071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:173e1a19f7383e2c112051a9be99eccbc75b284238eaf254ef41f9999b5ecf30`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:56:50 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 02:56:50 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 02:56:50 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Wed, 16 Dec 2026 02:57:07 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:045fcc0d27eee362613771c818f47de926fabc00463c08ad53ad989b2816f5ca`  
		Last Modified: Wed, 16 Dec 2026 02:58:01 GMT  
		Size: 75.0 MB (75043811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04ccaece474f3a9c6d168943440f8c3e4164d58f7960f1d1805ddd39345b3dc2`  
		Last Modified: Wed, 16 Dec 2026 02:58:04 GMT  
		Size: 275.3 MB (275255443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:4f3d8238301545fefc606c35ba48a3f5d6cb77702e443abf3dd976b51f8c25c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54473c5372fbfa9f1b3b803c57776664f50f75e4597ce616973ad35f131e398e`

```dockerfile
```

-	Layers:
	-	`sha256:14128cd5f95a8458da4b5020aae34268d39005dcd5a59e506a204fd7a5a343de`  
		Last Modified: Wed, 16 Dec 2026 02:57:58 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e65aea595141a8a0109472d92a196cd11abdba729c620b0eb8cbddd42de867f`  
		Last Modified: Wed, 16 Dec 2026 02:57:58 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:9b8a1a7ea2dc173017445856cdddd97c136eded8c85856e3940d0a94eca4fe24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352818755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1e1bf964a0f6f333e2ec16a78dae74039702bea4be0ab0b8e17302eee3a0260`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:08:31 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Wed, 16 Dec 2026 03:08:31 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Wed, 16 Dec 2026 03:08:31 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Wed, 16 Dec 2026 03:08:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce0c2b89bfd848e0435fce738a5ea99c16ee98a47ce6db24d8ce32ea4a1a3d6d`  
		Last Modified: Wed, 16 Dec 2026 03:09:45 GMT  
		Size: 66.5 MB (66480533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f72ae60b1108f602ca2f1a9388eb7cf7fb461c5509d098ece6bc2cd3967c6f20`  
		Last Modified: Wed, 16 Dec 2026 03:09:48 GMT  
		Size: 282.1 MB (282129010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:37751174619f352843ae170f22ae33e39d03f09346b665ab19cc71323ea5db09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4424f048004a4d7883256d25e05d13ab5d8ae4a60a8ad55dd0ded87f4fef590`

```dockerfile
```

-	Layers:
	-	`sha256:aa912d65f2914e1f56491866ffdac6934586a6fd869c702998a1bf2d7dae3584`  
		Last Modified: Wed, 16 Dec 2026 03:09:42 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ca4c1fef04076ab13dabe97750573904803ca99b90016849fb4b661a42610df`  
		Last Modified: Wed, 16 Dec 2026 03:09:42 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; ppc64le

```console
$ docker pull rust@sha256:55d0c1d0843447aa5f056420d79c8c50d6d40450418819356f8240bb797ced2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.4 MB (369419708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17423d69f074be12a8fc9859c5d41fbd194f162d3149ab3bc01e6c1159d2ba9c`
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
# Wed, 16 Dec 2026 06:33:43 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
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
	-	`sha256:298cf4889359c6464dd3d13e6899a8f01070ac1f31244db9170d4f020368cedb`  
		Last Modified: Wed, 16 Dec 2026 06:36:00 GMT  
		Size: 299.2 MB (299219227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:121044e604f4644f9f7eba9eb093376c7148eb2de4dbafd56fdd9dd4f2ca24b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c433771619fbe6a4571239e99ba97ce6681f3e95a3ca4fe8fefced2c36aff5d3`

```dockerfile
```

-	Layers:
	-	`sha256:88bb53b7989eb63d2b8a9cfb2733212c2e37b924e0af4c05a57f65ac5eb75349`  
		Last Modified: Wed, 16 Dec 2026 06:35:53 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f57c44d571d8df4de5677d91ea15a0929bc2bebd5fb95bf794c952a4aa45bf8`  
		Last Modified: Wed, 16 Dec 2026 06:35:53 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; riscv64

```console
$ docker pull rust@sha256:dcb80d2a06e055fb283c10ee8d38d27ece8d33c8b9d124e9c9ca893874f7adbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.1 MB (361136756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab87e41a0b6bf116e6680d4127784db6599ebb1101bcc88fe81558a4bcc8b7f7`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sun, 13 Dec 2026 11:04:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 13 Dec 2026 11:04:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 13 Dec 2026 11:04:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 13 Dec 2026 11:05:14 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:799dace31beecb65c27a2998f45b90d8e26e1292f504d37d4582e5b4280a2bd9`  
		Last Modified: Sun, 13 Dec 2026 11:13:46 GMT  
		Size: 82.7 MB (82704930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb41fefb88811c23de84ba854a7d4d42ff3d626961a272098b6a2bd7b917988d`  
		Last Modified: Sun, 13 Dec 2026 11:14:14 GMT  
		Size: 274.8 MB (274835838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:0e9a8daa519cc5985ba63341fa6f7870500fcd542a5669170db37f9c847463c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1050559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:174d7dd3d4049a4bf3fea3b6d0f7ca896ba2678e63583a155e64dc7826be673e`

```dockerfile
```

-	Layers:
	-	`sha256:1864924a4bab18589cb22fdd53428930074a806e306051e551ce42fa7de41b19`  
		Last Modified: Sun, 13 Dec 2026 11:13:22 GMT  
		Size: 1.0 MB (1036496 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f27a3374dff7adbdf5016bfce7faaf41ce1517ba0d4117181829c4408132c64`  
		Last Modified: Sun, 13 Dec 2026 11:13:22 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json
