## `rust:1-alpine3.22`

```console
$ docker pull rust@sha256:f7a4adc938a20534620b9dc4f109444e28f0f2e23e2ceb913411eeeb94f3e732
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
$ docker pull rust@sha256:1815514d30e58b77305b6c92c00129cecd1f1d29711297ca3340224692fbd501
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.0 MB (347964574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6db073cb3602e7c14bbc25ce5147b75558b0458fd1f64bddc309c1186e50e3cb`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:35:47 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:35:47 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:35:47 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:01 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31e60ff6cc4b3dca76683b6def7d290624ce89fd70f7808cf53648f355c6ee1c`  
		Last Modified: Thu, 17 Dec 2026 22:36:59 GMT  
		Size: 61.7 MB (61682424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30ea94a7a4aaeef53ff6063aa558edd5e22e882956d00d7f7ba5539695cd5596`  
		Last Modified: Thu, 17 Dec 2026 22:37:03 GMT  
		Size: 282.2 MB (282154765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.22` - unknown; unknown

```console
$ docker pull rust@sha256:a6d5a1947b5de74f13132b6dd606d784cac0c4c67c23c1498934767202c1038e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1052397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ac56e776fb06d2ff7fa85f35119d12bb354e6c3b584b7fc0bc1fc2222b39a28`

```dockerfile
```

-	Layers:
	-	`sha256:a53509fdad86a7be8453cd06609b83bc33fc053ca072df300691540728e42280`  
		Last Modified: Thu, 17 Dec 2026 22:36:56 GMT  
		Size: 1.0 MB (1039493 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e17173a98240814aa3ce817fd049a53ec8da59050cb3bcfbaab31214e4cb5af8`  
		Last Modified: Thu, 17 Dec 2026 22:36:56 GMT  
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
