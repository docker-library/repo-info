## `rust:1-alpine3.24`

```console
$ docker pull rust@sha256:8dff9d92dbf2ec89a5f1dca2cc9f1e8fff245268023e8697a1c219c5c175f31d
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
$ docker pull rust@sha256:4eeca164ee8e0c0b65b6c572ca014f40fae818f8669b1115770888f3e3cf916c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352823073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b712eefb91c43330bf011d8d19ace00104d96555522fb6e8e2931c886704f537`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:43 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:43 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:43 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:58 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4566bf431760406fd51e6b9b1448c14f28c3e1aea026d1cd70fc2411b49b2a03`  
		Last Modified: Thu, 17 Dec 2026 22:37:58 GMT  
		Size: 66.5 MB (66477717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65267bbc2cef17943408c8853e1d5e2c4dc5f267d4ffb4a00bbd248523cf9b7a`  
		Last Modified: Thu, 17 Dec 2026 22:38:04 GMT  
		Size: 282.2 MB (282154761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:c7eb979a65592c83887634cd613fe7b789fbb727323e4de4cc4ab1db7b6c0796
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62ac3afc88d76466e6b71edde6f64f7544966f00f1c6f6e3b4602d370e79f7d8`

```dockerfile
```

-	Layers:
	-	`sha256:b4174bfd62fa7d1450f71e549b149de31aabd07aa8d5869655a80d101506697a`  
		Last Modified: Thu, 17 Dec 2026 22:37:54 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdda6dc885825195847152e5ca5562d14934ee353a4dc9a0d1bf214d2544370e`  
		Last Modified: Thu, 17 Dec 2026 22:37:54 GMT  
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
