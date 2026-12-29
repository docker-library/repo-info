## `rust:1-alpine3.25`

```console
$ docker pull rust@sha256:b5a0944c89aab9e67dfe03ffeb9accbd9fc4841c15e4c852ba85862add6bcff6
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
$ docker pull rust@sha256:70509d3a25850783bcb068ad253beecda2c08c9f9cedfcb7a7afa584d70d96e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.9 MB (353852645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fedc2b9e8402deac78fae62f59632dc221b8d38f16e5874fff913a4842ff6676`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:07:49 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:07:49 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:07:49 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:08:08 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c59cea1694f3a2b871f0792ad1df69e66123676913f4c5240fb3e4222c609077`  
		Last Modified: Mon, 28 Dec 2026 22:09:14 GMT  
		Size: 75.0 MB (75043802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e09d62d6c6ce7c35a110b727c3b8ecc4caaf029a84f14866e41cf15be7b21c1`  
		Last Modified: Mon, 28 Dec 2026 22:09:18 GMT  
		Size: 274.9 MB (274935026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:e9842d4165bea75ff66b7e3ebe8f3a14a3500998bffab4c4afd4aedd1bbe548b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1020941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2ceec411be81c96b79e37426c3562458b4cdc960c92807cfbcadd0df527c58c`

```dockerfile
```

-	Layers:
	-	`sha256:460aa6de573d3ff6afdacf7fb47a911be4a06e83ce0e7dc2e8af21570ddaa9df`  
		Last Modified: Mon, 28 Dec 2026 22:09:11 GMT  
		Size: 1.0 MB (1006950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cdc2d31db888b00049439c5a3e89884d39137bd197f0185838ec2a5b551f013`  
		Last Modified: Mon, 28 Dec 2026 22:09:11 GMT  
		Size: 14.0 KB (13991 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:e65fcdb83de760cfe701408c6f2d31e05dca6f089b9f84110e558baff0ee89c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.2 MB (353155968 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:353ad9acefe02d185ffc6eb0eb8f71753a314a1fd7da71de6d0e382185672c77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:15 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:15 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:15 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:29 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e69017ed876fddcc110f972a171e18457aabf2194055b6311354178c8e095d93`  
		Last Modified: Mon, 28 Dec 2026 22:03:30 GMT  
		Size: 66.5 MB (66480577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2720159a701e40a93ccd7733cd0c29301e2c8fc884c5adb1224e7442c9c09666`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 282.5 MB (282466179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:7c0f060a13addd09c36402694e349290d630988564fcb51bbc01d6f3f72736f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1080422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b2461ae581f546655df71309ebe48e38e36af552efe50eb46c746406b48571`

```dockerfile
```

-	Layers:
	-	`sha256:54e8e78c9debf113432db9b0914e6ea2551af5abe3d89b51b6b635e0269bd220`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 1.1 MB (1066262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78c37dd94f470cf6c09ac875b03163d64866d2c9ca1ff792b813f873e4070fd3`  
		Last Modified: Mon, 28 Dec 2026 22:03:28 GMT  
		Size: 14.2 KB (14160 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.25` - linux; ppc64le

```console
$ docker pull rust@sha256:e7291206eb47e53dfa64c96572b937b001b5948a5387607f222d6bff5740d747
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.2 MB (369244541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf51bf8e9b5849f09e02387a625d9c5f3852ffca9d95a49e8e19a4c2157a6a7a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:38:01 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:38:01 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:38:01 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:38:22 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a5976690448721cef675f3967ca8fb04325eb91c938a774d99cce39d4f515be`  
		Last Modified: Mon, 28 Dec 2026 22:41:00 GMT  
		Size: 66.4 MB (66361980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f4ec65f56d7bfe8a2ca3780845ed89e67ea3e668f739f5bda095a734bc73c6`  
		Last Modified: Mon, 28 Dec 2026 22:41:04 GMT  
		Size: 299.0 MB (299043980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.25` - unknown; unknown

```console
$ docker pull rust@sha256:2d12defbdcbd99abcfc5034913bb5a16de162862d14801c4129aa26622afd5a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1014707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa50548e41f29ddd6e89b470c771d300a3cfbe3b96a264975a4d6a1427f3d7bb`

```dockerfile
```

-	Layers:
	-	`sha256:ed20ad18d6315bf3cfc7c38cc8e8dce592301c136ec1a9d96c8121a974ce0a9f`  
		Last Modified: Mon, 28 Dec 2026 22:40:57 GMT  
		Size: 1000.6 KB (1000644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:818c2991af5e9cfef3963432a66e2352e580f5aa3ffc7840d9363b5e5c1bceb4`  
		Last Modified: Mon, 28 Dec 2026 22:40:57 GMT  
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
