## `rust:1-slim-bookworm`

```console
$ docker pull rust@sha256:647c190e8addc42cc624222b3d676c87bde33d8637c7564df50b9513593df575
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `rust:1-slim-bookworm` - linux; amd64

```console
$ docker pull rust@sha256:58a798b00ab7ecb28e321b8ecab332730417120762c88fcaf145b7fe9ccf9abc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322931911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4840a8abd40ffda7e51ff463d171ebca27f52147ffc8b5ccb1a27e235891c1f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:06:55 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:06:55 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:06:55 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1075a60bcbcd2817ba4804e63fc2a67784a3b8ed8024fe97e7e3b182574ae952`  
		Last Modified: Sat, 19 Dec 2026 03:07:55 GMT  
		Size: 294.7 MB (294678128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:3a99f9ebedfddb28755f93d71d19908c48d56515b865f060ce79b1fe972d25aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4153276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a613d2c00ebd4a1590af2ff515fe48315c1bde941c0c8208359d292479a07f1`

```dockerfile
```

-	Layers:
	-	`sha256:7854aa0fc8f8d2bff2399299607e80300f29db6435a648a770162353c47910db`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 4.1 MB (4139958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eaca5176e0afe9c621c91368b59f9fd9831c7aaa64b819ff2b0abfc61b776456`  
		Last Modified: Sat, 19 Dec 2026 03:07:50 GMT  
		Size: 13.3 KB (13318 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; arm variant v7

```console
$ docker pull rust@sha256:1a69c3fd38f6f01ade362a31bdd7db2691d38c4b503f1eff4d4ec8f7f524938d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.6 MB (339644109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b55cba3fb863d237886d36cab8772064b5b4bbcc938c7246f394b6455caa7fe`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Thu, 17 Dec 2026 22:33:38 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:33:38 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:33:38 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29cba51b145d9415f7cc042ac01380af045493ad15711ba81610a06e0068925`  
		Last Modified: Thu, 17 Dec 2026 22:34:43 GMT  
		Size: 315.7 MB (315682779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:beaedf26f5f3f3116359a6472cfa959dcd63bacdef3c9d580daac6f38b3fe576
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3959783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1dba5ef22a79ebdfc948c88a3275c8a34a202790bcacf79c2333ba45638b6766`

```dockerfile
```

-	Layers:
	-	`sha256:9b939dd7ceeec7857c23780d8bc16e2303baa323dc03f4a59b14f1576c00add1`  
		Last Modified: Thu, 17 Dec 2026 22:34:37 GMT  
		Size: 3.9 MB (3946386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04b23b5912716437ab1d313d90c6c06d720c1402b97039531ae8774de23932c7`  
		Last Modified: Thu, 17 Dec 2026 22:34:37 GMT  
		Size: 13.4 KB (13397 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull rust@sha256:032561515e852b73703d9195de6fcbfb134a29048eaa822950c67df83c1453a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283331793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dff21e3e96042d302cc092de710bd7658aaa1428c2a9d9c58e74f82e05545579`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:15:35 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Sat, 19 Dec 2026 03:15:35 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Sat, 19 Dec 2026 03:15:35 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab89b1399d0bca59757be11de795756967783c342ed0a0cb1f11adf60665857d`  
		Last Modified: Sat, 19 Dec 2026 03:16:33 GMT  
		Size: 255.2 MB (255177678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:16a64f6ab8ca2fed4a9bcff6911476af18db6c2fa7d2ce15e78f60d103cbc660
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4175675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c416685673510e92946fd313b64fb08cbe0eb81a20a16edf1a48c7fa95752a24`

```dockerfile
```

-	Layers:
	-	`sha256:6cb9621933cabeadbf1e892656d7b2f95503bb0bf2e67369a1053342fc9c7159`  
		Last Modified: Sat, 19 Dec 2026 03:16:29 GMT  
		Size: 4.2 MB (4162253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f764326205b8adb764bd5b2e00d9948651ec2f14c41f7925217baef67863761`  
		Last Modified: Sat, 19 Dec 2026 03:16:28 GMT  
		Size: 13.4 KB (13422 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; 386

```console
$ docker pull rust@sha256:6cd57c3f9038e366168b0dfe12ba218944cb4cc8ce2eacbcd8c41f1b15875408
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.4 MB (351359436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0edcd55aade892956cf453844dd900d9bce08eca80d3a8ae4a53de1302261087`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Thu, 17 Dec 2026 22:33:48 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Thu, 17 Dec 2026 22:33:48 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Thu, 17 Dec 2026 22:33:48 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0ec48d96f4410b6d0d3b0fda4dfd89610373899b968a6d870473e336d8505b`  
		Last Modified: Thu, 17 Dec 2026 22:34:50 GMT  
		Size: 322.1 MB (322120224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:62c912e88bc4d4ade9fe44254eef2bd2bde9e36b84430b6cf9089431bb984d63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4130538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a328de01971125a13a2c88e46e8b7fbabdb6dc14133cfe796b2eb0958c6a3ed7`

```dockerfile
```

-	Layers:
	-	`sha256:713824552cef77178d35941db8cb6bb2a90aec6aca66b4601fce12c83a14f2ad`  
		Last Modified: Thu, 17 Dec 2026 22:34:45 GMT  
		Size: 4.1 MB (4117252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7499f78355a9cb9d17cc263069dc62e18fda5282fb362073bf8c70700a48d6e1`  
		Last Modified: Thu, 17 Dec 2026 22:34:44 GMT  
		Size: 13.3 KB (13286 bytes)  
		MIME: application/vnd.in-toto+json

### `rust:1-slim-bookworm` - linux; ppc64le

```console
$ docker pull rust@sha256:73fa2880bfad96db506417243cb067c9542226175e5f80999e4952f8ed127bd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **407.5 MB (407542971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:830fbdd9419f461c6eb6f91e79b2c96734eece4b020a8c55745eaeabe2b25970`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Fri, 18 Dec 2026 00:16:51 GMT
LABEL org.opencontainers.image.source=https://github.com/rust-lang/docker-rust
# Fri, 18 Dec 2026 00:16:51 GMT
ENV RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo PATH=/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin RUST_VERSION=1.100.1
# Fri, 18 Dec 2026 00:16:51 GMT
RUN set -eux;         apt-get update;     apt-get install -y --no-install-recommends         ca-certificates         gcc         libc6-dev         wget         ;         arch="$(dpkg --print-architecture)";     case "$arch" in         'amd64')             rustArch='x86_64-unknown-linux-gnu';             rustupSha256='dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13';             ;;         'armhf')             rustArch='armv7-unknown-linux-gnueabihf';             rustupSha256='b36e6cef201ba6415b5297efa92ad8eac704a9ce20a3e976ee233bb03b88018b';             ;;         'arm64')             rustArch='aarch64-unknown-linux-gnu';             rustupSha256='62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125';             ;;         'i386')             rustArch='i686-unknown-linux-gnu';             rustupSha256='09a2d27c8ff885f355a83bf66cd1a40954db00515a6951dc47fae9512a3f9f78';             ;;         'ppc64el')             rustArch='powerpc64le-unknown-linux-gnu';             rustupSha256='63d4cd9ce9ed3378f2860aa1b2a1a2dad0670af1351666c6b504cd5d60c3bd23';             ;;         *)             echo >&2 "unsupported architecture: $arch";             exit 1;             ;;     esac;         url="https://static.rust-lang.org/rustup/archive/1.29.4/${rustArch}/rustup-init";     wget --progress=dot:giga "$url";     echo "${rustupSha256} *rustup-init" | sha256sum -c -;         chmod +x rustup-init;     ./rustup-init -y --no-modify-path --profile minimal --default-toolchain $RUST_VERSION --default-host ${rustArch};     rm rustup-init;     chmod -R a+w $RUSTUP_HOME $CARGO_HOME;         apt-get remove -y --auto-remove         wget         ;     rm -rf /var/lib/apt/lists/*;         rustup --version;     cargo --version;     rustc --version; # buildkit
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3db61968e431b99857321af6763608e1bdf7cfbe6fe37b2d397b0c37125f045f`  
		Last Modified: Fri, 18 Dec 2026 00:19:50 GMT  
		Size: 375.4 MB (375449467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `rust:1-slim-bookworm` - unknown; unknown

```console
$ docker pull rust@sha256:6f4dee5a87a2244435194908df57df45d21776df828aef72cb838b1749e3e021
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4125563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98da9f16d125696b41d6b684ebfb8fc543fbcc78c97a5220a2377f0dc46b51bb`

```dockerfile
```

-	Layers:
	-	`sha256:1769a1e244304b5e6ccefa4bc73038444c47aaa6efa00fe51d35ab73b2f68712`  
		Last Modified: Fri, 18 Dec 2026 00:19:42 GMT  
		Size: 4.1 MB (4112201 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1dd67c4bd9216733d6808506078998ae9caa81087032023300a5a19bda214d21`  
		Last Modified: Fri, 18 Dec 2026 00:19:42 GMT  
		Size: 13.4 KB (13362 bytes)  
		MIME: application/vnd.in-toto+json
