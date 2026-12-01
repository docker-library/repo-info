## `rust:1-alpine3.21`

```console
$ docker pull rust@sha256:ee8a7478373f5dd94e46fdea48778a0f01714a98c87103fe3906613aa39eca35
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

### `rust:1-alpine3.21` - linux; amd64

```console
$ docker pull rust@sha256:c1a84b76970e5ac2bf12e66ae18c4af7ec6ae0e5f4788cbc68a97f222d41807d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **343.8 MB (343840118 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:139d0d9df2e304846844207a14e2d9f7d3277a8c0b8c7dabe766adc3a4c20e7c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:43 GMT
ADD alpine-minirootfs-3.21.10-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:43 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 20:18:04 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 20:18:04 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 20:18:04 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 20:18:21 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:871d48e9bf6b789a439a4a19c1e152009924d818e60f7c51e498573223cd7cda`  
		Last Modified: Thu, 05 Nov 2026 18:00:48 GMT  
		Size: 3.6 MB (3625402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89349554cd533182bc8a3a8aed139d4f75d07f3291dc7e9b73b10e32590e0195`  
		Last Modified: Mon, 30 Nov 2026 20:18:59 GMT  
		Size: 65.0 MB (64959161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cbe69abd7b88c53fe10007e43c413c33e9e5549a3388d6877c8f7abd46b7dfd`  
		Last Modified: Mon, 30 Nov 2026 20:19:02 GMT  
		Size: 275.3 MB (275255555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.21` - unknown; unknown

```console
$ docker pull rust@sha256:24d3e5757e17b4ff2e2b338aeafd252beed53e061f27e8a39bd8f4820f9dc09e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **954.8 KB (954801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19bcdd0a2d559c1ce88763d6b6564a3d8a1e56d79fa92a2f416a48f8ad92b0fd`

```dockerfile
```

-	Layers:
	-	`sha256:ce693ffad2459c12fd34b803e3186c97c4a072285ecfe5aa55b6d3b7e7d39e08`  
		Last Modified: Mon, 30 Nov 2026 20:18:56 GMT  
		Size: 942.0 KB (942018 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c195b9d80621ab970bf309f9b1ff8ccf43eced6a61e2f5ac30474b6f83200707`  
		Last Modified: Mon, 30 Nov 2026 20:18:55 GMT  
		Size: 12.8 KB (12783 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.21` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:f8e2477fbcbc066f1ff55504d3848d6ca9a42fd8f70ef62c4dc68e55cd1e8bbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **347.7 MB (347745232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:418e89fc293df24f44ab6399bf87c306f637381f8c1c5e13c2ec3cbc78ab22e7`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.21.10-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:08:23 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:08:23 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:08:23 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:08:38 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:26089ff12bb135aa8812e1bf486b799444fdf6cac9f60bf694ac523fbb8ad19a`  
		Last Modified: Thu, 05 Nov 2026 18:00:54 GMT  
		Size: 4.0 MB (3974423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6e5f6b03dc4adcfd70edc6c990c7819762718f4e2b90a27854a651a51aa451a`  
		Last Modified: Mon, 30 Nov 2026 21:09:14 GMT  
		Size: 61.6 MB (61641720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9b7db2a8fb773ba1858fba5ec910be90bb1e4cb9876398c37e8a0f5145f0ac9`  
		Last Modified: Mon, 30 Nov 2026 21:09:18 GMT  
		Size: 282.1 MB (282129089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.21` - unknown; unknown

```console
$ docker pull rust@sha256:0cb99a1292a22a822e9856931d68702b5eb6b6e848be35d5dff6265a3c67ed8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1034244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7f41479d99b4b992bf2cb292ed4798808111150ba262be792835295cb5ea636`

```dockerfile
```

-	Layers:
	-	`sha256:c287cc1a06597bfdf814caf77516699181f607589b1bdfb9d0bf9e489d7cf01f`  
		Last Modified: Mon, 30 Nov 2026 21:09:12 GMT  
		Size: 1.0 MB (1021342 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7864927d364165aeef04d32f0dd97cbb0ec6c9ba801aa134fb72b8047747ba27`  
		Last Modified: Mon, 30 Nov 2026 21:09:12 GMT  
		Size: 12.9 KB (12902 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.21` - linux; ppc64le

```console
$ docker pull rust@sha256:ada6fe04f3911b83a28714f2178027a64054c13ed71244dba072f0fe4d51a79d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.2 MB (364223349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a302391f6a00f6ec0bb33365a2406047c3768f3b2a30d2d8d7c8c486d15dbe`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:14 GMT
ADD alpine-minirootfs-3.21.10-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:14 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 21:35:49 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 30 Nov 2026 21:35:49 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 30 Nov 2026 21:35:49 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Mon, 30 Nov 2026 21:36:10 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e31aa04035baf79a581d007cc1c93d4abe6462df974b67e564cc540df6845323`  
		Last Modified: Thu, 05 Nov 2026 20:44:22 GMT  
		Size: 3.6 MB (3558023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ccb2929d0674efbd0ee96a8273538d03e249c13d41f572cf4c39b6c5e00bd0d`  
		Last Modified: Mon, 30 Nov 2026 21:37:30 GMT  
		Size: 61.4 MB (61446105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec84f8ceda7053c01cdeb17e719295b973ddd11404b92f5bd38e90c49c1fcf96`  
		Last Modified: Mon, 30 Nov 2026 21:37:34 GMT  
		Size: 299.2 MB (299219221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.21` - unknown; unknown

```console
$ docker pull rust@sha256:bdf8b2b33793887ec4d943ce3b8e64d8d20b60fbaf17326fa1a7ef6fda344e5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **968.7 KB (968696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4828d6c247bd1f32daedd1c31b8521f05cf4a699d28999efe9694b53810a1b61`

```dockerfile
```

-	Layers:
	-	`sha256:6c2dbe16b96096c96b5f8756823849c6d516d1e7ccbc1e504645113086152951`  
		Last Modified: Mon, 30 Nov 2026 21:37:27 GMT  
		Size: 955.9 KB (955867 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:765a7cbd6d6f83d04e0239f4b5d02de9524c6774a7736626a80f3c5d9a585be2`  
		Last Modified: Mon, 30 Nov 2026 21:37:26 GMT  
		Size: 12.8 KB (12829 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.21` - linux; riscv64

```console
$ docker pull rust@sha256:000c96ca9962a1f264a68513f22eaff88cc902117f784cbd8dc3e2e8c5a34948
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.5 MB (352510413 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:326655d5300254e4d0a70b229723e9bc3127ecdbd44f4bb571cd37850679d85b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:40:44 GMT
ADD alpine-minirootfs-3.21.10-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:40:44 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 00:55:13 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Tue, 01 Dec 2026 00:55:13 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Tue, 01 Dec 2026 00:55:13 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Tue, 01 Dec 2026 00:56:17 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:6f3a244f7a9dcbe83c38bceba6fb3396d7726ebfec430cc637d3c33faae90fdc`  
		Last Modified: Sun, 08 Nov 2026 12:41:18 GMT  
		Size: 3.3 MB (3337544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dab36a866945269d77ce3f96e7585b3d1ccb42db335bd433a4473f2e4fad9e`  
		Last Modified: Tue, 01 Dec 2026 01:04:52 GMT  
		Size: 74.3 MB (74336954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4189d7e7d97cfcf54528424b0fd5e335460bcc014dc52783ce7cf863ebe2d93`  
		Last Modified: Tue, 01 Dec 2026 01:05:21 GMT  
		Size: 274.8 MB (274835915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.21` - unknown; unknown

```console
$ docker pull rust@sha256:1d7d8f0b4c9c4ff0f0e76d2acf6f140f30812c91dabac61b8a3c51006680a5ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1021725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:295cec9ec1645a8b0cdbbf12f6dcd4746c1cce7a45987e887b3d773afe94a400`

```dockerfile
```

-	Layers:
	-	`sha256:ff7a2136e4de20864c869e2df83efde2c6a19b26065cff8cd91a64e3a4526c7b`  
		Last Modified: Tue, 01 Dec 2026 01:04:30 GMT  
		Size: 1.0 MB (1008896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:461ba932ea35115cdf85ed0a67043362975f7349d8e17d7d5e325092acaa1031`  
		Last Modified: Tue, 01 Dec 2026 01:04:30 GMT  
		Size: 12.8 KB (12829 bytes)  
		MIME: application/vnd.in-toto+json
