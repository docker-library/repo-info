## `rust:1-alpine3.25`

```console
$ docker pull rust@sha256:1fca2cf9cca51d584fc3721dc89fb3d197efb5a9cf1715591d1b36e04cf81b1b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `rust:1-alpine3.25` - linux; amd64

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

### `rust:1-alpine3.25` - unknown; unknown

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

### `rust:1-alpine3.25` - linux; arm64 variant v8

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

### `rust:1-alpine3.25` - unknown; unknown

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
