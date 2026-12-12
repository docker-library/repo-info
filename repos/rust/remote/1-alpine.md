## `rust:1-alpine`

```console
$ docker pull rust@sha256:5c7584b1eeb97b488e5124358520a0d1b00925a0a54c53b00d1175b1947430ef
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

### `rust:1-alpine` - linux; amd64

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

### `rust:1-alpine` - unknown; unknown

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

### `rust:1-alpine` - linux; arm64 variant v8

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

### `rust:1-alpine` - unknown; unknown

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

### `rust:1-alpine` - linux; ppc64le

```console
$ docker pull rust@sha256:2c7261a8262476394ff7f7b60e57816b318d6e58942db95f12f4a377809f181c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.4 MB (369418349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a44b8cc7619eecf2f5055beea99447c8a3656db3ca140df3a08c0f0796190af`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 01:32:30 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 12 Dec 2026 01:32:30 GMT
RUN apk add --no-cache         ca-certificates         musl-dev         gcc # buildkit
# Sat, 12 Dec 2026 01:32:30 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 12 Dec 2026 01:32:51 GMT
RUN set -eux;         arch="$(apk --print-arch)";     case "$arch" in         'x86_64')             rustArch='x86_64-unknown-linux-musl';             rustupSha256='1552169aba2836777136ccff7a381e95c17233b5d8250cd5e10ae3cb971bfcfc';             ;;         'aarch64')             rustArch='aarch64-unknown-linux-musl';             rustupSha256='956deacdc27ab82ae7ac821d5d3e9e95e4795d476d17efe99743bb8531ca1031';             ;;         'ppc64le')             rustArch='powerpc64le-unknown-linux-musl';             rustupSha256='334e1e79626a20a31f5cbc4d16e0386b280cc77e46da90bf5db68045b2012a74';             ;;         'riscv64')             rustArch='riscv64gc-unknown-linux-musl';             rustupSha256='3d87288288b166938b770e86a96f412b21413465b093ebee1efa71c6b9efd294';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.3/${rustArch}/rustup-init";     wget "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77c3e5dfc003b483b4f106e7792728280acab5b83c1c990ee1f55ee0012c634b`  
		Last Modified: Sat, 12 Dec 2026 01:34:04 GMT  
		Size: 66.4 MB (66361923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4886f6668606a9073216146b0f81f50c927e5c3335028913cb87f34bd87ae9d`  
		Last Modified: Sat, 12 Dec 2026 01:34:08 GMT  
		Size: 299.2 MB (299219209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-alpine` - unknown; unknown

```console
$ docker pull rust@sha256:ce994e24e3e030968e3db424512d14f17cec11dd200c4cb7473cf37ca490e032
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **996.3 KB (996338 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ee97f34e3c00c73d4caeda87f253dd9d090a88239721b4cc9c5e73668758bd4`

```dockerfile
```

-	Layers:
	-	`sha256:257c9155a67c7f8faae052ff16cb330ed4ce97fd42cc827c0a89ac6e7a87a097`  
		Last Modified: Sat, 12 Dec 2026 01:34:01 GMT  
		Size: 982.3 KB (982275 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33a4edbefe061f91622d4afd066a4736e18b171e12ef9515a6d1aa853db5612b`  
		Last Modified: Sat, 12 Dec 2026 01:34:01 GMT  
		Size: 14.1 KB (14063 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-alpine` - linux; riscv64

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

### `rust:1-alpine` - unknown; unknown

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
