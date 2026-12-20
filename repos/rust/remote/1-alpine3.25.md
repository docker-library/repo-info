## `rust:1-alpine3.25`

```console
$ docker pull rust@sha256:1906bb6dd3d6de828a5b0707f06fb35c1f1de4e79c3bceb0193df54e7caa6d32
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
$ docker pull rust@sha256:6e755102b9e4a18a3c93569df0ea75c38881c9d1e4d82d46521835dc09e16095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.2 MB (354186924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d6483d7ec41457c44df0d47ff4ed575601bfc60d82f29a4eb37363d39d8e18e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:38 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:36:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8ade898633330886c8baa41f56ec6f631841a0e8aac6df7e73b37bab949aec`  
		Last Modified: Thu, 17 Dec 2026 22:37:51 GMT  
		Size: 75.0 MB (75043820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:347c4c011070cd573d3e09d3925b571b9f4813f37b12087536536681e9fd0dc0`  
		Last Modified: Thu, 17 Dec 2026 22:37:55 GMT  
		Size: 275.3 MB (275269287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:28d450cc6c3332b1b801e3c08e0ab636af4f73b46fc721e3b232e675e80646c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41353c059e6182c2f6d56dd946ee08a3afccd16f5dce04bbb733151e97c50fdc`

```dockerfile
```

-	Layers:
	-	`sha256:6f4329cc7e0dd8a81c5fa56c227de66747dfbcc22939faba1d70e99904c304e1`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8cac3aece83c222db16c74b03e5a93277d38cccb303b401e33d4a6532b339e8d`  
		Last Modified: Thu, 17 Dec 2026 22:37:48 GMT  
		Size: 14.0 KB (13993 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:9e01e2262610f9bd0fb7b5c1eb7306e2312c23d80443eeee8aff10445d0159e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.8 MB (352844356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c893b5ede2148619817619bcb8ae2db833be310d2d2d8fae648d5a64484f79`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 22:36:48 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:36:48 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Thu, 17 Dec 2026 22:36:48 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:37:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fc28a1ffa44194c8869b6de2229089ca3c2db9ea9668ea9d3be46649efabd9f`  
		Last Modified: Thu, 17 Dec 2026 22:38:01 GMT  
		Size: 66.5 MB (66480477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f121c32f50bce4c1354b2a2e207f30ed825abeb8b8b83a8a936ebecb3eabb325`  
		Last Modified: Thu, 17 Dec 2026 22:38:05 GMT  
		Size: 282.2 MB (282154667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:c2ee774b6b0b2034fe02292fbf62db745bd748b916404b8626b92e010032a055
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64694232f6033725f44c89328cd17516453b7296bbf01f56d9238474f2a7d3ce`

```dockerfile
```

-	Layers:
	-	`sha256:1ac3026d16966a5fc53c7e0cb8775c2840eb3e62f1c902b05bbe6299e21613be`  
		Last Modified: Thu, 17 Dec 2026 22:37:58 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c59e8b59f7aaf3e705a47b12725ffbe756c0f02d80abffd563f3069cbdbf8ed`  
		Last Modified: Thu, 17 Dec 2026 22:37:58 GMT  
		Size: 14.2 KB (14159 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; ppc64le

```console
$ docker pull rust@sha256:72a44113cf801657fd7802f10fc776670a913200b1318d28f21f059347d4d869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.5 MB (369471325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f835a45ede82222077ccc2b60055a91c59df5dacabf89f8868417e0c325d30c0`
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
# Fri, 18 Dec 2026 00:27:46 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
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
	-	`sha256:74d4221b6a3f06bd2bf74bfcc63308be6e26641e62463c655206d6c05f1c118a`  
		Last Modified: Fri, 18 Dec 2026 00:30:23 GMT  
		Size: 299.3 MB (299270844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:360dcb9f7ed8e8709c8d579c51a4c9d00cc569dd954e5f999cd391fe09b3f685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5024f5fb1e2687f32662dd057fb3b9762d4b642b75c141b6ed03d0073395e45e`

```dockerfile
```

-	Layers:
	-	`sha256:9d0d76259442da51d8d17dc54ad2c6969ef36493d7f5609b9a85c22803372860`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62dc8e2c19db64b11cb13a110ca5c3a9628e354471f369a41b261181268e8429`  
		Last Modified: Fri, 18 Dec 2026 00:30:17 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; riscv64

```console
$ docker pull rust@sha256:6f2419b6dd851926862bdeb71cefaaaf4d36d6bafc3d07fb6c7039dcda0e8237
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361183639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9c5e2458ba3a9ea93c1d96248284685ce56263e7be5d841418f4cd1435b6457`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Sun, 20 Dec 2026 10:30:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sun, 20 Dec 2026 10:30:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sun, 20 Dec 2026 10:30:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sun, 20 Dec 2026 10:32:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95bada61f9a846919c67bd4973d6f1e999c50f39e2ab318497cb5848ab70d972`  
		Last Modified: Sun, 20 Dec 2026 10:48:14 GMT  
		Size: 82.7 MB (82704903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1b657e41ac30b0f71d5080bf5a4544d0f9d25ce3be2fb859951aa8aeba44b23`  
		Last Modified: Sun, 20 Dec 2026 10:48:42 GMT  
		Size: 274.9 MB (274879484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:e18de2110a3861c0cbba2cfb964eec3684fd9d8bb2a987895916f4966d730739
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1069352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2c0ea1a26e246774bad360ddcd532b81eff47b16692d8e46459738db034881`

```dockerfile
```

-	Layers:
	-	`sha256:b539b342afe2a1bb253ecd1b936e277144c990276fb898edb6ba6c58acf01ab8`  
		Last Modified: Sun, 20 Dec 2026 10:47:50 GMT  
		Size: 1.1 MB (1055289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c4d12037ca4b411324e37b1abbf7910720c5f6961dd29d49edfd5170aa20cac4`  
		Last Modified: Sun, 20 Dec 2026 10:47:49 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json
