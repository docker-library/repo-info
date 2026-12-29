## `rust:1-alpine3.24`

```console
$ docker pull rust@sha256:35e1d77c3d3b5ba76e45a220f399bb331f6fdec5542b902bbbf76f4cd5c925ac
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
$ docker pull rust@sha256:8586e8f33c1985f3a4fe4f47f9dde545376318a8d7362524e9af7bd1dab75a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.8 MB (353833894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ff2938e38e38adb683aabc3a531a4d7fb99dafd36e27bee3e94c55eb4c51530`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:07:39 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:07:39 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:07:39 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:07:56 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bbcc5f193067c1c53c86a9c8e82654439561aabcecf0ca559145b736e1ca635`  
		Last Modified: Mon, 28 Dec 2026 22:08:55 GMT  
		Size: 75.0 MB (75045274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:017279e50f47e8d60db7e5aaefb3e377626b431ae08dc643ad00d17bb185e819`  
		Last Modified: Mon, 28 Dec 2026 22:08:58 GMT  
		Size: 274.9 MB (274934947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:94f8ae161220d712962d3974ed273c4b165a5b3c1daeb6a7210cefba4ddff6c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1018357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfccac2cc02426ecbbd8194f26caeb99b094bbdd2480b1f4ec02fe4e11c32eb1`

```dockerfile
```

-	Layers:
	-	`sha256:517254b0729b2bd0f4709a33ef57b7df8cc356047a5488cf0bd25a200f2e31ea`  
		Last Modified: Mon, 28 Dec 2026 22:08:52 GMT  
		Size: 1.0 MB (1005572 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e0738173707cfeb0a62cd13b8a61822c953a8a46d8c7a73c8e477c430c223c9d`  
		Last Modified: Mon, 28 Dec 2026 22:08:52 GMT  
		Size: 12.8 KB (12785 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:ed554677d417ae511fdd0026f8d1785ccd4816e3d36b3ccfe658798a7083e11d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **353.1 MB (353134509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f2b549af807a159ea3c3537370baf886d928d6cbefea3fc0562cb27bd108ed2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:02:09 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:02:09 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:02:09 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:02:23 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a2440a2b5663d83e681ccd1d0b7bfad8271c1ba247770dfd4d788c7217a9a2`  
		Last Modified: Mon, 28 Dec 2026 22:03:25 GMT  
		Size: 66.5 MB (66477707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cdcb965c37912b9e507c666f6c6c1edf13f3b784b70c854930cf0fe0bb304de`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 282.5 MB (282466207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:b0692301349830c3cb30a28aa647c5e855d694bc992313f2108844c215726ca5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1077740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf0e0022f941a54667a5830e73482cabc98ae58b4a3af5460f7bb5f594f0fb`

```dockerfile
```

-	Layers:
	-	`sha256:800ad77f5f0378ff0f257056290a1a431b6f946c9a273f453ae4efafead31afe`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 1.1 MB (1064836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca604b2b4217a53f65315b42fa1d21bc04a25cb79a6379d456741b5c7898001e`  
		Last Modified: Mon, 28 Dec 2026 22:03:22 GMT  
		Size: 12.9 KB (12904 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; ppc64le

```console
$ docker pull rust@sha256:5131d562cf47ac4013ee88043593655944d141f13b7ca05a2369e3222de0160b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.2 MB (369231308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9a1c53c498a6f04c10aab70b8568d70a7426bf186ccec153ccc1819be2e6eda`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 28 Dec 2026 22:37:45 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Mon, 28 Dec 2026 22:37:45 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Mon, 28 Dec 2026 22:37:45 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Mon, 28 Dec 2026 22:38:02 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1991ca8f2291cc66451e33e97ac7f956cfbd1768025b63221da0709a076c4621`  
		Last Modified: Mon, 28 Dec 2026 22:40:37 GMT  
		Size: 66.4 MB (66365403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20236a9189de1bdbd22c03330233b0cc19abb57d2dcc0e821b063c06d3c74eaa`  
		Last Modified: Mon, 28 Dec 2026 22:40:41 GMT  
		Size: 299.0 MB (299043985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:e63c8f8aa4d78340302509cb18db4a6674bdab853d805f5a15638e0956c3ff7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1012073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a3ed5da4ecbff860d35f517f250202bbe61bfe1af3622730c8e8d9776e3a2d6`

```dockerfile
```

-	Layers:
	-	`sha256:264cf01ecfc1a4574a2a1e2a034af9061f8c88404ba5e401e7aa5c2a6a3c8829`  
		Last Modified: Mon, 28 Dec 2026 22:40:34 GMT  
		Size: 999.2 KB (999242 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:051ab7cad2a6ffae0e441768c099cc2424b8800bd90c2c8064f3801bd6eb6884`  
		Last Modified: Mon, 28 Dec 2026 22:40:34 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine3.24` - linux; riscv64

```console
$ docker pull rust@sha256:aed6b406091af8549d09f9f284283deaf8e242527f39f35be049c4fdd5f665d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.1 MB (361050627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2d256a5ac8ca8362389e0a432140d3fd88ff4d46ae5e9f4381046849659c825`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Tue, 29 Dec 2026 06:12:59 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Tue, 29 Dec 2026 06:12:59 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Tue, 29 Dec 2026 06:12:59 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.101.0
# Tue, 29 Dec 2026 06:14:01 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='a397e77f0ad7c5238e11a33ac1b3dfe93afe226fe58eea5193b137046c9e1fce';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='d1a89ace81f633bc00a712e34a95fb4131609ac7f1f1719657742709b18116c7';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='311d984cabee8b21d34c16fe25ea377b7642b33b51689cca89afe1da0bf0a5cd';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='08d450900e33b79fbfbca22717f109f6b71425533868592efe953b92bd2face7';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b9d73b379717e5d462aabda2badbaaae6b92cd42b28aedc9dfae96d666ecb1b`  
		Last Modified: Tue, 29 Dec 2026 06:31:26 GMT  
		Size: 82.7 MB (82708338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88f45258b796db9d5050c751a5b2403d628b476fa425149b292d9d0c48d33d08`  
		Last Modified: Tue, 29 Dec 2026 06:31:54 GMT  
		Size: 274.8 MB (274761679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine3.24` - unknown; unknown

```console
$ docker pull rust@sha256:9bb464765b53be63b45e8ce150cea1300f4fd0f94a4cb2ba5dc5c97154fbf6b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1066718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4c6113be758a543b8a073d83b02849d060682995d1e21134297ef333c809102`

```dockerfile
```

-	Layers:
	-	`sha256:12ef52147a3c75e587892c0dc5fe4ac1c3054c7fa99310542096041999094b68`  
		Last Modified: Tue, 29 Dec 2026 06:31:02 GMT  
		Size: 1.1 MB (1053887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:949fbb96e6b4d7ecf3d35442381cbe22c62525c6507ef31c7d15eb1a6f5756b3`  
		Last Modified: Tue, 29 Dec 2026 06:31:01 GMT  
		Size: 12.8 KB (12831 bytes)  
		MIME: application/vnd.in-toto+json
