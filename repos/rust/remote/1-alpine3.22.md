## `rust:1-alpine3.22`

```console
$ docker pull rust@sha256:4074df0a8c7346e3efd35c42988f66b27d059558ec86158f9a6d523aa3fd3ce5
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
$ docker pull rust@sha256:f8b591bd88f944dbb205c79c5444a3a0fc53e48c188373323fe5d6d38051f9b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **343.7 MB (343737009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d108e04084284c6e1eae1218b0bd2e6ad784bd5c8dc364617f066c14850dea5a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:07:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:07:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:07:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:07:55 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfd6b25a42f875801669fe09a2a04a77ebc5eed0d522addb9be840b98b549922`  
		Last Modified: Mon, 28 Dec 2026 22:08:54 GMT  
		Size: 65.0 MB (65007518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29f8c566925897505c5d2260a1a0e0a7bfa6d4932b585b2e0aef064570c7e71c`  
		Last Modified: Mon, 28 Dec 2026 22:08:58 GMT  
		Size: 274.9 MB (274935116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:d51f9fc969d100e40b2632c498764e9b2b45160b35fca11f50101f8e2a402c10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **972.7 KB (972701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:074125a3b0d86ccf6cfbd97721e05fd8bff7ff4bce310a942202768c4e470e87`

```dockerfile
```

-	Layers:
	-	`sha256:054031687a5eb5efedb671974c80ca97f75c453e83fff34e934b79f3af469322`  
		Last Modified: Mon, 28 Dec 2026 22:08:52 GMT  
		Size: 959.9 KB (959916 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:143ab5b5b44c489314b08465b3045bb83857dbffbc9f7096f00b6594979c8ff4`  
		Last Modified: Mon, 28 Dec 2026 22:08:52 GMT  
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
$ docker pull rust@sha256:636b23501ba3bf8ba7059777d234ed1521be47d856a0429e0de0c50bec285ce6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.3 MB (364256385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e8eca38083020af7882526325a9e6f23788655d5e39bc37b82535ecb3aff35c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:11 GMT
ADD alpine-minirootfs-3.22.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:11 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:34:28 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:34:28 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:34:28 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:34:50 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4be1a473c77a45524d8389eeb78602a090c801a1ec4c4187ac5060cd906c4712`  
		Last Modified: Thu, 05 Nov 2026 20:44:20 GMT  
		Size: 3.7 MB (3725514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa0eb1aa8ab6a8f4d42f319978296f9e4feda1b16ef30d2298c3b28fa9aabba3`  
		Last Modified: Mon, 28 Dec 2026 22:37:23 GMT  
		Size: 61.5 MB (61486922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f2f3858ae2ee9f86d35d75efe8ecb99903c54aa342edabfd0fafbad175cca9`  
		Last Modified: Mon, 28 Dec 2026 22:37:28 GMT  
		Size: 299.0 MB (299043949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:36cf20775b87d8586743a9d247cd70fa36b01a231edf21ddcb75c7483c5e0425
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **986.6 KB (986637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea5987c2883ad70328614d1520c2d65bf5f4702a45179418bb06042f6ea80534`

```dockerfile
```

-	Layers:
	-	`sha256:54f5676cd013a0d88660575eb166d5e3632bddf5ce37e79ec3a8374c150f632d`  
		Last Modified: Mon, 28 Dec 2026 22:37:20 GMT  
		Size: 973.8 KB (973806 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40b2fd964bc05588e421b4c993d4b23c0ef1bf97e319425301c677322ea814b7`  
		Last Modified: Mon, 28 Dec 2026 22:37:20 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.22` - linux; riscv64

```console
$ docker pull rust@sha256:3ec19db8240a28f1e5a635e0593c15470e07dd53a76875d6e04d670c2e594c63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.7 MB (352658779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21dd0bdc69bd34a1871a3b82ad716e558a5bfaec06b5d015feb51a1b9eedc6a0`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Tue, 29 Dec 2026 05:33:36 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Tue, 29 Dec 2026 05:33:36 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Tue, 29 Dec 2026 05:33:36 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Tue, 29 Dec 2026 05:34:38 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddbd04bb6ce0b1e9f9420579b902c20bf1e3670a9c1b2617472332c7c9782643`  
		Last Modified: Tue, 29 Dec 2026 05:51:51 GMT  
		Size: 74.4 MB (74384334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37995029178b5d20f9dc862bb9167a0768b1458ac566cf6971d2d4184b96b011`  
		Last Modified: Tue, 29 Dec 2026 05:52:19 GMT  
		Size: 274.8 MB (274761519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:0f87e3404d8c4e822f869ab428017f90ea4b4bdc735fa37ebd96cddef0cd19bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1040090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4930a6ce00fd4b68ea812d3e2f587b5c99c1a3a25125cba1a97f6e53ebbbcaba`

```dockerfile
```

-	Layers:
	-	`sha256:4040555fe7c5c825b36130326d6347450b4b8bed5291197d652273b2412de3ed`  
		Last Modified: Tue, 29 Dec 2026 05:51:29 GMT  
		Size: 1.0 MB (1027259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d35616c34c07d5a9c2e3e0a88a9c48e2d24200da8fc65ba44064ebe3d57a6070`  
		Last Modified: Tue, 29 Dec 2026 05:51:29 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json
